# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
  - STEP 1：合格（指示 b922c00126d0、3 件とも全ルール ✓。合格率・出典付与率 1.00）
  - STEP 2：不合格（3 件とも「出典 ✗」「根拠の回 ✗」。合格率・出典付与率 0.00、ゲートの終了コード 1）。段階0のテストは 28 passed で通り、「ベースラインから変わったもの: 指示」と出た
  - STEP 3：合格（指示が b922c00126d0 に戻り、「ベースラインから変わったもの: なし」。3 件とも合格）
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
  - MLflow で STEP 1 の run と「出典の指示なし」の run を Compare すると、値が違った条件は instructions_sha（b922c00126d0 → f5b3ae3f5037）と git_dirty（未コミットの変更あり）だけで、model・index_sha・embedding_model・eval_set_sha・tools_sha は同じだった。結果は citation_rate と expected_lecture_rate が 1 → 0 になった
  - 「出典の指示なし」の lec03-loop のトレースで search_materials の出力を見ると、lecture: 3・page: 12（「ループ：ツールの結果を自動的にモデルに入力する」）などを返していた。検索は根拠のページを取れていたので、原因は検索ではなく、INSTRUCTIONS から出典の指示を消したこと
- 気づき・疑問：
  - 回答の冒頭には「第1回講義資料によると…」と回が書かれていたが、「第N回・PDF p.N」の形ではないため「根拠の回」も ✗ になった。ルールは形で判定するので、意味まで見るには LLM 採点が要る
  - 品質が落ちた回答でも、トレースの状態は Success のままだった。エラーにならずに黙って壊れる例を、実際に確かめられた
  - 実行中に 503（混み合い）が出て、ゲートが 30 秒待って再実行した。STEP 1 は平均 5.8 秒・中央値 2.7 秒・最大 12.0 秒、STEP 3 は平均 6.3 秒で、ベースライン（平均 2.6 秒）より遅かった。時間は混み具合で大きく変わるので、平均だけで判断せず中央値と最大も見る必要がある。また、時間をゲートの条件にすると、同じ変更でも時間帯で通ったり止まったりしそう
  - run の model_version は「gemini-3.5-flash-lite」と、指定した名前と同じで、版付きの名前ではなかった。これでは提供元による転送に、この値から気づけないのではないか

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：
  - lectures/08/gate.yml を GitHub の画面から .github/workflows/gate.yml として lec08 に commit した
  - まず Actions の secret を登録しないまま、lec08 → main の PR（#8）でゲートを走らせた
  - 次に GEMINI_API_KEY を Actions の secret に登録し、lec08-gate-test ブランチで app/agent.py の INSTRUCTIONS から出典の指示（「根拠ごとに『第N回・PDF p.N』を付ける。…」）を消して push し、lec08 への PR（#9）を作った
  - ✗ を確かめたあと git revert で元に戻して push し、同じ PR で ✓ に変わることを確かめた。PR #9 はマージせずに閉じた
- 結果：
  - secret 未登録（PR #8）：✓（16 秒）。段階0（テスト）だけが走り、段階1は skip、「API キーが未登録のときの知らせ」の warning が出た
  - 出典の指示を消した commit（PR #9・3e7e80f）：✗（2 分 21 秒）
    - 段階0：28 passed。「ベースラインから変わったもの: 指示」
    - 段階1：lec01-5steps・lec02-lora・lec03-loop の 3 件とも「出典 ✗」「根拠の回 ✗」で不合格。合格率・出典付与率 0.00、「Error: Process completed with exit code 1.」で PR が ✗ になった
    - 途中で 503（混み合い）が 3 回出て、そのたびに 30 秒待って再実行した。1 回の質問の時間は平均 9.1 秒・中央値 5.0 秒・最大 17.6 秒（ベースライン平均 2.6 秒）
  - revert 後（6c4e9e8）：✓（All checks have passed）。PR の commit 一覧で、3e7e80f が ✗、6c4e9e8 が ✓ と並んだ
  - 演習の STEP 2〜3 と同じ結果を、PR の画面だけで確かめられた。テスト（段階0）はどちらも通り、止めたのは段階1のルール判定だった
- 気づき・疑問：
  - API キーがないと、gate.yml は段階1を飛ばして warning を出すだけで ✓ になる（PR #8）。品質を測っていないのに「All checks have passed」と表示されるので、指示・検索・モデルの変更を含む PR で段階1が走らなかったときは ✗ にしたほうが安全だと思う
  - CI のログの [条件] のコミットは b5b2c33 で、PR の commit（3e7e80f）ではなかった。pull_request のワークフローは、PR を base に取り込んだ状態の一時的なコミットで走る。つまり PR の中で .github/workflows/gate.yml・app/gate.py・data/eval/（退行ケース・ベースライン）・tests/ を書き換えれば、書き換えたゲートで走って ✓ にできてしまう
  - ゲートを、変更する側が書き換えられないようにするには、次の組み合わせが必要だと考えた
    - ブランチ保護（Ruleset）で、gate のジョブを required status check にし、✗ のままではマージできないようにする
    - .github/CODEOWNERS に /.github/・/app/gate.py・/data/eval/・/tests/ を登録し、「Require review from Code Owners」を有効にして、ゲートを変える PR には人の承認を必須にする。CODEOWNERS は base 側のブランチのものが使われるので、PR の中で書き換えて自分を承認者にすることはできない
    - 承認後に push されたら承認を無効にする（dismiss stale approvals）
  - ただし GitHub では自分の PR を自分で承認できないので、1 人の fork でこれを有効にすると何もマージできなくなる。この保護は、変更する人（や Coding Agent）とゲートを管理する人が分かれていて初めて意味を持つ
  - gate.yml の段階1のステップは --stage を付けずに app.gate を呼ぶので、段階1の中でテスト（段階0）がもう一度走っていた。また CI では「28 passed, 1 warning」で、Codespaces では出なかった warning が出た
  - 疑問：PR のたびに段階1を回すと、503 の待ちで 2 分以上かかり、PR が多い日は無料枠（1 日 500 リクエスト）とレート制限が律速になる。paths フィルタで、指示・検索・モデルの変更があったときだけ段階1を走らせる設計がよいのではないか
