# Wortschatz B1

ドイツ語の単語を毎日少しずつ覚えるための、4択クイズ形式の学習アプリです。
HTMLファイル1つで動き、サーバーもインストールも要りません。

Goethe-Zertifikat B1 のワードリストを出発点に、DTZ（Deutsch-Test für Zuwanderer）の単語を加え、
A1・A2 のワードリストでレベルを付けた約2,900語で使っています。
**ただし、このリポジトリには単語データ本体は含まれていません**（理由は「データについて」を参照）。
動作を試せるように、自作の例文付きサンプル26語が入っています。

## できること

- **4択クイズ**：ドイツ語を見て意味を選ぶ／英語・日本語を見てドイツ語を選ぶ（向きを切り替え可能）
- **訳の言語**：英語または日本語
- **間隔反復**：正解した単語は 1 → 2 → 4 → 8 → 16 → 32 日後に再出題
- **Fehlerliste（間違えた問題のリスト）**：間違えた単語・文法問題はその場では繰り返さず、リストに保存。あとで「Fehlerliste wiederholen」でまとめて復習し、正解したものからリストを外れる
- **1日の目標**（10/20/30/50/100問）と連続学習日数
- **学習スタイル**：ミックス（復習＋新出）／学習済み（Gelernte）だけ／未習得（Nicht gelernte）だけ。単語・文法・熟語モードでそれぞれ別に設定できる。「学習済み」は最後の回答が正解だったものだけを数え、割合（%）も表示。間違えたものは未習得に戻り、未習得のスタイルでは優先して出題される
- **確認テスト（Kontrolltest）**：単語の1回分が終わると、その単語の8割をランダムに出題。全問正解で次の回に進める（設定でオフにできる）
- **発音**：ブラウザの音声合成でドイツ語を読み上げ（自動再生のオン／オフ）
- **例文**：回答後にドイツ語の例文と英訳を表示し、例文も読み上げ可能
- **レベル・品詞で絞り込み**：A1 / A2 / B1 を自由に組み合わせ、名詞・動詞・その他
- **レベル別の進み具合**：A1 / A2 / B1 ごとに、まだ学習していない単語の数と、学習済み・定着した単語の割合をバーで表示
- **冠詞の色分け**：der（青）・die（赤）・das（緑）
- **文法モード**：単語データの名詞から問題を自動生成
  - der/die/das（名詞の性）。語尾から性が分かる場合はヒントを表示（-ung → die など）
  - 格に応じた冠詞（der/den/dem…、ein/einen/einem…、kein・mein も）
  - 形容詞の語尾変化（弱変化・混合変化。例：einen neu**en** Tisch）
  - 複数形（der Apfel → die Äpfel。Umlaut + -e、-en、-er、語尾なし…から選ぶ）
  - 前置詞の格：前置詞を見て格（Akkusativ / Dativ / Akkusativ oder Dativ / Genitiv）を答える問題と、
    文の中で冠詞を選ぶ問題（mit dem…、für den…、Wechselpräpositionen の wo? → Dativ / wohin? → Akkusativ、wegen / trotz + Genitiv）
  - 回答後に「なぜその形になるか」（格・性・冠詞の種類・複数形の型）と、文の英訳・日本語訳を表示。n変化名詞（den Kollegen など）にも対応
- **よく使う言い回し（Wendungen）**：`zum Beispiel`、`zum Glück`、`direkt neben`、`Bescheid sagen` など、かたまりで覚える表現203個
  - 7つのテーマ：Satzverbindungen（つなぎの言葉）、Ort & Zeit（場所・時間）、Im Gespräch（会話の決まり文句）、Alltag & Unterwegs（買い物・レストラン・道案内・体調）、Meinung（意見）、Verb + Nomen（動詞と名詞の組み合わせ）、Briefe & E-Mails（手紙・メール）
  - 3種類の問題：例文の空所に入る言い回しを選ぶ（ヒントは文の訳）、言い回しの意味を選ぶ、訳からドイツ語を選ぶ
  - 言い回しごとに間隔反復で再出題し、間違えたものは専用の Fehlerliste へ。テーマ別の進み具合と一覧（意味・例文・読み上げ付き）
  - 「Verb + Nomen」では、同じ動詞をとる表現（Platz nehmen / Rücksicht nehmen）を不正解の選択肢にしない
- **読み物（Lesen）**：1日1本、3分ほどで読める短い文章（A1〜B1、約150〜200語）
  - 日本から来たユキがライプツィヒで暮らす1年間を描いた全30話。日付で毎日切り替わり、30日で一巡
  - 段落ごとに英訳・日本語訳を表示（「Aus」で訳を隠して先に読める）。段落ごとの読み上げ
  - 単語リストにある語は下線付きで、タップすると意味・レベル・複数形を表示（活用形もある程度認識）
  - 「Wörter aus dem Text üben」で、その文章に出てきた単語（未学習・難しい語を優先）を4択で練習
  - 読み終えたら「Gelesen ✓」で既読になり、連続学習日数にも数える
- **画面表示はドイツ語**：説明文もドイツ語にして、小さなところからドイツ語に慣れる
- 学習記録はブラウザ（localStorage）に保存。端末ごとに別管理

## 使い方

```bash
python scripts/build.py
```

`dist/wortschatz.html` ができるので、ブラウザで開きます。
`data/words.json` があればそれを、なければ `data/sample-words.json` を使います。

キーボード操作：`1`–`4` で回答、`Enter` で次へ、`S` で単語の発音、`B` で例文の発音。

## データについて

アプリ本体（`app/template.html`）とスクリプトはこのリポジトリで公開していますが、
単語リスト・例文のデータは公開していません。

- 元になったワードリスト（Goethe-Institut / ÖSD などが発行する PDF）には、
  発行元の許可なくネットワーク上で公開・保存することを禁じる表示があります。
- 実際に使っているデータには、ワードリストの例文がそのまま多数含まれています。

自分用のデータを作る場合は、ワードリストの PDF を各自で入手し、
`scripts/` のスクリプトで見出し語と例文を取り出してください（下記）。
訳や例文の英訳は自動では作られないため、別途用意する必要があります。

### データ形式

`data/words.json` は次の8項目の配列のリストです。

```json
["der Apfel", "apple", "りんご", "n", "Ich esse jeden Morgen einen Apfel.", "I eat an apple every morning.", "A1", "Äpfel", "毎朝りんごを1個食べます。"]
```

| 位置 | 内容 |
|---|---|
| 0 | ドイツ語（名詞は冠詞付き） |
| 1 | 英語の意味 |
| 2 | 日本語の意味 |
| 3 | 品詞：`n` 名詞 / `v` 動詞 / `o` その他 |
| 4 | 例文（ドイツ語） |
| 5 | 例文の英訳 |
| 6 | レベル：`A1` / `A2` / `B1` |
| 7 | 複数形（冠詞なし。例：`Äpfel`）。ない場合は `""`（省略可） |
| 8 | 例文の日本語訳（省略可。ない場合は日本語モードでも英訳を表示） |

訳の言語を「Japanisch」にすると、選択肢・例文の訳・文法問題のヒントと訳・結果画面がすべて日本語に、「Englisch」ではすべて英語になります。

学習記録は行の位置（番号）で管理しているので、単語を追加するときは末尾に足してください。

## スクリプト

`pdftotext`（poppler または xpdf）と Python 3 が必要です。

| スクリプト | 役割 |
|---|---|
| `scripts/extract_wordlist.py` | 2段組のワードリスト PDF から見出し語と最初の例文を取り出す |
| `scripts/assign_levels.py` | A1・A2 のワードリストと照合して各単語にレベルを付ける |
| `scripts/add_plurals.py` | ワードリストの複数形の記号（`¨-e`、`-en` など）から複数形を作る |
| `scripts/build.py` | データをテンプレートに埋め込んで `dist/wortschatz.html` を作る |

```bash
python scripts/extract_wordlist.py B1_Wortliste.pdf 16 102 b1_entries.json
pdftotext -enc UTF-8 -layout A1_Wortliste.pdf a1.txt
pdftotext -enc UTF-8 -layout A2_Wortliste.pdf a2.txt
python scripts/assign_levels.py data/words.json a1.txt a2.txt
python scripts/build.py
```

自動抽出は完全ではありません（2段組の崩れで例文が混ざる・途切れるなど）。
B1 リストでは約1割の例文を手作業で直しました。

## 作成記録

どのように作ったかは [docs/development-log.md](docs/development-log.md) にまとめています。
アプリと訳・例文の英訳の作成には、AI アシスタント（Claude）を使いました。

## ライセンス

プログラム（`app/`・`scripts/`）は MIT ライセンスです。[LICENSE](LICENSE) を参照してください。
`data/sample-words.json` の例文と、`app/template.html` に入っている読み物30話と言い回し203個の例文（独・英・日）は自作です（AI アシスタントと作成）。
