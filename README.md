# 韓国語のチェックアウトをテストする

「注文を取り消す」と「取り消し操作をやめる」は、日本語でも韓国語でも区別が必要です。このリポジトリには、韓国語の買い物画面を模擬注文で確認するための4件のテストケースがあります。テスト用のカートと架空の商品を使います。

| ケース | 操作 | 確認する結果 |
| --- | --- | --- |
| K03　クーポン | 商品25,000ウォン・送料3,000ウォンのカートで、2,500ウォンのクーポンを付け外しし、最後に1回適用する | 支払額は25,500ウォン。23,000ウォンなら割引が二重に残っている |
| K10　注文取消 | 別々の模擬注文で、確認画面の「주문 취소」と「주문 유지」をそれぞれ押す | 前者だけが注文を取り消し、後者の注文は有効なまま。キーボードでも同じ結果になる |
| K19　助詞 | 支払い方法などの選択肢を「카드」「현금」「선물」に切り替える | 表示は順に「카드로 변경」「현금으로 변경」「선물로 변경」。最後の文字にパッチムがあっても、末尾がㄹなら「로」になる |
| K22　ハングル検索 | 下のJSONから、見た目が同じ2つの検索文字列を順に貼り付ける | この仕様の検索では、どちらも同じ「가방」商品のIDを返す |

### K22の再現データ

[search-fixture.json](search-fixture.json) には、完成した1文字の「가」と、字母2文字の「가」を収録しています。商品検索が正規化に対応する仕様なら、この2通りで結果のIDを比較します。画面上で同じ字に見えるだけでは判定できません。

手元で入力の違いを確認するには、次のPythonコードをリポジトリのルートで実行できます。

```python
import json
import unicodedata
from pathlib import Path

fixture = json.loads(Path("search-fixture.json").read_text(encoding="utf-8"))
first, second = fixture["queries"]
print([len(first), len(second)])  # [1, 2]
assert first != second
assert unicodedata.normalize("NFC", second) == first
```

[Four complete cases in English, Korean UI strings and usage terms](cases.md)

### 収録形式と販売元

この無料サンプルはBOOTHの販売者が公開しています。24件版は900円で、英語の確認手順、韓国語の表示例、Markdown・JSON・結果記録シートを収録しています。資料の作成にAIを使用しました。[BOOTHの無料サンプルと24件版](https://korean-qa-cards.booth.pm/items/9297776?utm_source=github&utm_medium=referral&utm_campaign=korean_checkout_qa)
