# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
search_materials
glossary_search_glossary
- STEP 2 の [tool call]：
glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview docs.aws.amazon.com'})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：
make_quiz を app/mcp_server.py で公開し、lecture が1〜6以外のとき
  「入力値・正しい範囲・指定方法」を含むメッセージを返すようにした。
- 結果：
第3回の質問では正常にクイズ生成。第99回の質問では [tool return] に自作メッセージが載り（第99回の講義や用語集が存在しないため、クイズを作成することができません。この講座（AIE2026）の有効な回（または用語）を指定していただければ、対応する確認問題（クイズ）を作成いたします。どの回の問題をご希望でしょうか？）、モデルは範囲をユーザーに説明した。pytest全件通過。
- 気づき・疑問：
エラーメッセージは tool return としてモデルのコンテキストに入り、モデルはそれを読んで次の行動を決める。書式と範囲を明示すると修正・説明ができた。
