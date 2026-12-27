# ep054 リサーチ：マスターカード（Mastercard Incorporated、NYSE: MA）—「通販から『カード情報が漏れたかも』ってメールが…」AIで1回1回の支払いを見張るカードの会社

取得日：2026-12-27（Claude、日本時間 昼）。決算の数字は一次情報（2026-10-29 の決算発表＝SEC 提出の 8-K 添付資料、2025年12月期の年次報告書 10-K）。AI の見張り（Decision Intelligence）と買収は一次情報（マスターカードの発表）。
オーナー指示（#15、2026-12-27 11:35 JST）：「12/27-1/1はすべて1で作成して」。12/26 朝の提案（T141）の★1。公開予定 2026-12-31（木）18:00 JST。
番組で初めて扱う会社（Visa は ep013）。

## 会計期間
- マスターカードの会計年度は1〜12月
- **2026年第3四半期＝2026年7月1日〜9月30日（2026年7〜9月）**（A）。1年前＝2025年7〜9月
- 2025年12月期＝2025年1〜12月（B）
- 金額はドル。円に換算しない

## 出典一覧
| 記号 | 資料 | 種類 | URL | 取得日 |
|---|---|---|---|---|
| A | Mastercard「Third-Quarter 2026 Financial Results」（2026-10-29、SEC Form 8-K Exhibit 99.1） | 一次（決算） | https://www.sec.gov/Archives/edgar/data/0001141391/000114139126000122/ma09302026-exx991xearnings.htm | 2026-12-27 |
| A2 | PPC Land「Mastercard revenue gains 14% to $9.8bn as services rise 19%」（決算発表の金額の内訳） | 報道（A の数字の転記） | https://ppc.land/mastercard-revenue-gains-14-to-9-8bn-as-services-rise-19/ | 2026-12-27 |
| B | Mastercard Form 10-K（2025年12月期） | 一次（年次報告書） | https://s25.q4cdn.com/479285134/files/doc_financials/2025/q4/MA-12-31-2025-10-K-as-filed-with-standard-exhibits.pdf | 2026-12-27 |
| C | Mastercard「Mastercard supercharges consumer protection with gen AI」（2024-02-01） | 一次 | https://www.mastercard.com/us/en/news-and-trends/press/2024/february/mastercard-supercharges-consumer-protection-with-gen-ai.html | 2026-12-27 |
| D | Mastercard「Mastercard finalizes acquisition of Recorded Future」（2024-12-20） | 一次 | https://www.mastercard.com/news/press/2024/december/mastercard-finalizes-acquisition-of-recorded-future | 2026-12-27 |
| E | ITmedia NEWS「セカンドストリート通販でカード情報5万4059件漏えい」（2026-12-25、セカンドリテイリングの発表） | 報道（会社発表） | https://itmedia.co.jp/news/article/2612/25/2000004406 | 2026-12-27 |
| F | ネットショップ担当者フォーラム「2025年のクレカ不正利用の被害額は510億円で8%減、ECなど非対面取引の番号盗用被害は475億円」（2026-03-13。日本クレジット協会 3/6 公表の集計） | 報道（業界団体の集計） | https://netshop.impress.co.jp/n/2026/03/13/15747 | 2026-12-27 |
| G | BNN Bloomberg「Visa, Mastercard US$38 billion swipe fee settlement wins US judge's approval」（2026-06-10） | 報道 | https://www.bnnbloomberg.ca/business/international/2026/06/10/visa-mastercard-us38-billion-swipe-fee-settlement-wins-us-judges-approval/ | 2026-12-27 |

## 台本・画面で使う数字の照合表
| 台本・画面の表現 | 元の数字・記述 | 出典 |
|---|---|---|
| 12月25日、セカンドストリートのネット通販で漏えいの発表 | 2026-12-25 セカンドリテイリングが発表 | E |
| 漏れたかもしれないのは5万4,059件 | 54,059件 | E |
| カード番号は全部のけた、セキュリティコードも | カード番号（全桁）・名義・有効期限・セキュリティコード、メール・住所・電話番号 | E |
| 対象は6月22日〜12月21日の注文 | 2026-06-22 0:00〜2026-12-21 9:10 の注文 | E |
| 12月21日の朝、外からの不正なアクセスが見つかった | 12/21 8時ごろ不正アクセスを確認 | E |
| 支払いで入れたカード情報が記録（ログ）に半年分残っていた | 決済時に入力したカード情報がシステムのログに6か月間記録されていた | E |
| 会社「情報の管理が適切でなかった」 | 「情報管理が適切ではなかった」 | E |
| カードの作り直しの費用は会社が負担 | カード再発行費用を負担、おわびの品を準備 | E |
| 2025年の日本のカードの不正利用の被害 約510億円 | 510億5000万円（前年比8.0%減） | F |
| そのうち約93%が番号を盗んで使う被害（ネットなど対面でない買い物） | 番号盗用被害 475億4000万円、全体の93.1%。EC など非対面取引 | F |
| 日本の被害はまだ年500億円台 | 同上（510億円） | F |
| 支払いのたびに本物かどうかを点数に（Decision Intelligence）。年1,430億件 | 「banks score and safely approve 143 billion transactions a year」（台本では件数は使わない） | C |
| かかる時間は0.05秒より短い | 「less than 50 milliseconds」 | C |
| 新しい（生成）AIで見抜く力は平均20%アップ | fraud detection rates「on average by 20%」（最大300%） | C |
| 本物の支払いを止めるまちがい（誤検知）が85%以上減る | false positives「by more than 85%」（同社の分析） | C |
| 始まりは1966年 | Mastercard International Incorporated は1966年11月設立 | B |
| 220以上の国と地域 | more than 220 countries and territories | B |
| 発行されたカード 約38億枚 | 2026-09-30 時点で Mastercard・Maestro ブランドのカード 3.8 billion | A |
| 働く人 約3万9,800人 | approximately 39,800 employees（2025-12-31） | B |
| カードを発行しない。利息も受け取らない | 「We do not issue cards, extend credit, determine or receive revenue from interest rates」 | B |
| カードを作るのは銀行・カード会社（発行会社） | issuers が条件を決める | B |
| 稼ぎ方 1：使われた金額や回数に応じた手数料（決済ネットワーク） | payment network revenue：GDV・取引処理などに基づく手数料 | B |
| 稼ぎ方 2：守り・データ・支払いの処理などのサービス（付加価値サービス） | value-added services and solutions：security、data insights、processing など | B |
| 2024年12月、レコーデッド・フューチャーの買収を完了。AI で攻撃の情報を集める | 2024-12-20 完了。「AI-driven threat intelligence」 | D |
| 不正チェックの AI をもっと賢く | 「making AI models even smarter」「real-time fraud scoring」 | D |
| 10月29日に決算発表 | 2026-10-29 | A |
| 2026年7〜9月の売上 約98億ドル、14%増 | net revenue $9.8 billion（9,807百万ドル）、+14% | A |
| 最終的なもうけ（純利益）約46億ドル、18%増 | net income $4.6 billion（4,628百万ドル）、+18% | A |
| 売上の半分近くがもうけ | 4,628÷9,807≒47% | A（計算） |
| 道路の通行料（決済ネットワーク）約57億ドル、11%増 | payment network net revenue 5,749百万ドル、+11% | A（金額は A2） |
| まわりのサービス（付加価値サービス）約41億ドル、19%増 | value-added services and solutions 4,058百万ドル、+19% | A（金額は A2） |
| カードで払われた金額 約3兆ドル、7%増 | gross dollar volume $3.0 trillion、+7%（現地通貨ベース） | A |
| 2025年の1年間の売上 約328億ドル | net revenue $32.8B（+16%） | B |
| 2026年の売上は10%台前半の伸びを見込む | FY2026 net revenue growth「low teens」（据え置き） | A2 |
| アメリカでお店たちと手数料の裁判。手数料を5年間0.1ポイント下げる和解案。6月に裁判所が仮の承認（報道） | 380億ドルの和解。swipe fees を5年間0.1ポイント下げる、標準カードは8年間1.25%以下。ブルックリン連邦地裁が予備承認（2026-06-09） | G |

## 台本に入れなかったもの
- ドスパラ（約727万人）・マイナポータル（約30万人）の漏えい：カード番号の漏えいではない／公式ページを今回開けなかったため
- マイクロソフトの「攻撃者の会話」公開、クラウドフレアの「約3000%増」：今回ページを開けず照合できなかった
- 国をまたぐ利用の伸び（11%）・取引件数（9%増）：内容が増えすぎるため省略
- 日本でマスターカードの Decision Intelligence をどのカード会社が使っているか：確認できず。セカストの事件で不正を止めたとも言わない
- 不正利用の補償（届け出から何日など）：カード会社ごとの規約で違うため、具体的に言わない
