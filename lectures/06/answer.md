# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']}), aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning Amazon S3 developer guide'})
- 気づき・疑問：AWSのMCPサーバに接続したときは、モデルが混み合っていますという503エラーで失敗することが多かった。AWSのMCPサーバーを使うとtool callが増えるのは、回答制度に良い影響があるのか逆にトークン消費が増えて悪いのか気になった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：
    - make_quizのツールを追加した。
    - 第99回のクイズ作成について範囲外となっていることを確認した。
    - 第2回のクイズ作成ができていることを確認した。
    - 第1, 2回のクイズ作成も同時にできることを確認した。
- 結果：
    - 複数回のクイズ作成をお願いしても、1回だけでもモデル応答回数は変わらなかった。
- 気づき・疑問：
    - 出力tokensについては、複数回のクイズ作成をお願いすると255tokens,1回ずつだと87tokensなどで、分けて聞いた方が全体としてトークンの数が少なく抑えられていた。