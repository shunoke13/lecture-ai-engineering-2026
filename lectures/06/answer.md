# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'}) / aws_aws___search_documentation({'search_phrase': 'What is versioning in Amazon S3', 'topics': ['general']})
- 気づき・疑問：設定ファイル（mcp_servers.json）にサーバーを書き足すだけでエージェント側のコードを変更せずにツールが増やせる点と、サーバー名＋ツール名のプレフィックスで名前衝突を防げる仕組みが合理的だと感じた。また、STEP 4 では日本語クエリで十分な結果が得られなかった後にモデルが自律的に英語クエリへ言い換えて再検索していた点や、外部サーバー追加でツール説明文が増えることで入力トークン数が大幅に増加する（約700→約11,300 tokens）点も実運用上の重要な気づきだった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

取り組んだレベル：基礎
- やったこと：サーバー側の `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を1行追加し、エージェント側のコードや `app/mcp_servers.json` は一切変更せずに、ツール一覧の確認（`--list-tools`）、質問のトレース実行（`--trace`）、および `uv run pytest -q` によるテストを実施した。
- 結果：エージェントが認識するツールが7個から8個に増え、`glossary_get_lecture_summary` が一覧に表示された。「第2回では何を学びますか？」という質問に対して `[tool call] glossary_get_lecture_summary({'lecture': 2})` が正しく呼び出され、第2回（ファインチューニングとLoRA）の要点が回答された。また、`uv run pytest -q` も `23 passed` で全件パスした。
- 気づき・疑問：エージェント側の設定や実装を一切触らなくても、MCP サーバー側でツールを公開するだけでエージェント起動時に動的にツール仕様が読み込まれる疎結合な設計の利便性を実感した。一方で、サーバーやツールを増やすほど各ツールの説明文がシステムプロンプト側に乗るため、適切なツール選択の精度維持やトークン消費量の管理を意識した設計が重要になると感じた。
