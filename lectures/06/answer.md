# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：サーバー側の `app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行足した。エージェント側の `app/mcp_servers.json` と `app/mcp_agent.py` は変えていない（`git status` で変更が `app/mcp_server.py` だけであることを確認）。
- 結果：
  - `uv run python -m app.mcp_agent --list-tools`：モデルに見えるツールが2個になり、`glossary_search_glossary` に加えて `glossary_get_lecture_summary`（引数 `lecture: integer`）が増えた（出力は `lectures/06/hw_list_tools.txt`）
  - `--trace "第2回では何を学びますか？"`：`[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、「ファインチューニングとLoRA」の要点（事前学習との違い、PEFTとLoRA、Colabでの演習）に沿って答えた。入力 1,274 tokens / 出力 228 tokens / モデル応答 2 回（出力は `lectures/06/hw_trace.txt`）
  - `uv run pytest -q`：21 passed
- 気づき・疑問：エージェントは起動のたびにサーバーへツール一覧を問い合わせるため、サーバー側に1行足すだけで、エージェント側を変えずに使えるツールを増やせた。ツール名にはサーバー名の `glossary_` が自動で付いていて、複数のサーバーを使っても名前がぶつからない仕組みになっている。一方で、サーバー側の変更がすぐエージェントに効くので、どのツールを公開するかはサーバー側でしっかり管理する必要があると感じた。
