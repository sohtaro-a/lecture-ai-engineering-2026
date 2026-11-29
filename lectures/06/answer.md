# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：
  ```text
  [tool call]   glossary_search_glossary({'query': '3レベル'})
  ```
- STEP 3 の [tool call]：
  ```text
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  [tool call]   glossary_search_glossary({'query': 'MCP'})
  ```
- STEP 4 の [tool call]：
  ```text
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'What is S3 Versioning'})
  ```
- 気づき・疑問：STEP 3では、公開されているMCPサーバーをCodespaces上で動かし、Webページを取得した。STEP 4では、AWS側で動いているMCPサーバーに接続し、AWSのドキュメントを検索した。サーバーの起動・接続方法が違っていても、同じエージェントからそれぞれのツールを使えることが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：[VS Code公式のMCP設定リファレンス](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)を読み、Copilot用の設定と、演習で使った `app/mcp_servers.json` を比較した。

- 結果：

  | 比較項目 | 演習の設定 | VS CodeのCopilot用設定 |
  |---|---|---|
  | 設定を読むプログラム | Codespaces上で起動した講座のPythonエージェント `app.mcp_agent` | VS Codeで使うCopilot |
  | 設定ファイル | `app/mcp_servers.json` | ワークスペース直下の `.mcp.json` またはユーザー設定の `mcp-config.json` |
  | サーバーを登録するキー | `mcpServers` | `mcpServers` |
  | 公開されているサーバーを取得して手元で起動する | `command` と `args` を指定する | `command` と `args` に加え、公式例では `type: "stdio"` を指定する |
  | 外部で稼働するサーバーに接続する | `url` を指定する | `url` に加え、公式例では `type: "http"` を指定する |

- 気づき・疑問：演習ではCodespacesを実行環境として使い、設定を読むのは講座のPythonエージェントだった。Copilotとは設定を読むプログラムもファイルも異なるが、手元で起動するサーバーにはコマンドと引数を、外部で稼働するサーバーには接続先URLを指定する点が共通していた。Copilotの公式例では、この接続方法の違いが `type` に明示されていた。