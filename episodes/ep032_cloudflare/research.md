# ep032 リサーチ：クラウドフレア（Cloudflare, Inc.、米ニューヨーク証券取引所：NET）

取得日：2026-12-04（Claude、日本時間 20時台）。会社の数字は一次情報（2026-11-05 米国時間の決算発表、SEC Form 8-K Exhibit 99.1）と、2025年12月期の年次報告書（SEC Form 10-K）。NSA の呼びかけ・株価の動き・量子に強い暗号への切り替え目標・大口のお客さんの数は報道。
オーナー指示（#15、2026-12-04 19:45 JST）：「12/9は1」（T099 の★1）。公開予定 2026-12-09（水）18:00 JST。

## 会計期間
- クラウドフレアの会計年度は1〜12月（暦年と同じ）
- **2026年 第3四半期＝2026年7〜9月**（2026-09-30 締め）。1年前＝2025年7〜9月
- 見通し＝2026年10〜12月（第4四半期）と 2026年通年
- 金額は米ドル（円に直さない）

## 出典一覧
| 記号 | 資料 | URL | 取得日 |
|---|---|---|---|
| A | Cloudflare「Cloudflare Announces Third Quarter 2026 Financial Results」（2026-11-05、Form 8-K Exhibit 99.1） | https://www.sec.gov/Archives/edgar/data/0001477333/000147733326000060/q326exhibit991.htm | 2026-12-04 |
| B | Cloudflare Form 10-K（2025年12月期）の写し（StockTitan） | https://www.stocktitan.net/sec-filings/NET/10-k-cloudflare-inc-files-annual-report-4423cfc94701.html | 2026-12-04 |
| C | StockTitan「Stock Market Today, December 3, 2026: Cybersecurity Stocks Rise a Day After NSA Encryption Warning」 | https://www.stocktitan.net/articles/stock-market-today-live-december-3-2026 | 2026-12-04 |
| D | Yahoo Finance（24/7 Wall St.）「Cloudflare Soars 13% as NSA Urges Post-Quantum Shift: CEO Warns "This Is No Longer a Drill"」（2026-12-03） | https://finance.yahoo.com/markets/stocks/articles/cloudflare-soars-13-nsa-urges-153536092.html | 2026-12-04 |
| E | Startup Fortune「Cloudflare pulls its post-quantum deadline to 2027 and its stock jumps up to 17%」（2026-12-04） | https://startupfortune.com/cloudflare-pulls-its-post-quantum-deadline-to-2027-and-its-stock-jumps-up-to-17/ | 2026-12-04 |
| F | SDxCentral「Cloudflare helped OpenAI save token expenses in blowout quarter」（決算説明会の報道） | https://www.sdxcentral.com/news/cloudflare-helped-openai-save-token-expenses-in-blowout-quarter | 2026-12-04 |
| G | Cloudflare Blog「Using AI to chart a course for our post-quantum migration」（2026-09-29） | https://blog.cloudflare.com/ai-driven-cryptography-discovery/ | 2026-12-04 |

## 台本で使う数字・事実（照合表）
| 台本の表現 | 元の数字・記述 | 出典 |
|---|---|---|
| 12月2日、アメリカの安全を守る役所（NSA）が「新しい暗号への切り替えを、すぐに急いで」と呼びかけ | NSA advised National Security System owners, operators, and vendors to "immediately accelerate the transition to post-quantum cryptography (PQC)" | C |
| きっかけは、AIを作る会社が見つけた「今の暗号の一部に関わる発見」。中身は公表されていない | frontier model companies had disclosed discoveries affecting some cryptographic systems in use, but it did not describe them | C |
| 役所は同じ日に「すぐに広く危険になるわけではない」とも説明 | joint statement from CISA, the NSA, and ONCD: recent AI advances "do not present an immediate and widespread threat" | C・E |
| 量子コンピューターでも破られにくい新しい暗号（耐量子暗号） | post-quantum cryptography。今の鍵の交換は量子コンピューター（Shor のアルゴリズム）で破られるおそれ、「今盗んで後で解読」の心配 | G |
| 12月3日、クラウドフレアの株価は 約13%上昇 | closed the regular session on December 3, 2026 up 13.23% | C（D も 13%） |
| 社長「もう訓練ではない」 | Matthew Prince: "this is no longer a drill." | D |
| 人が使う通信の 約73% はすでに新しい暗号で守られている | Cloudflare says 73% of human-generated connections to its network already use post-quantum encryption | E（会社の説明の報道） |
| 2022年から、すべてのサイトで新しい暗号を標準でオン | enabled by default for every website and API since 2022 | D |
| すべての切り替えを 2029年→2027年末に前倒し | end-2027 target … ahead of the 2029 target it set earlier | E（2029年の目標は G） |
| 2009年にアメリカで生まれた会社。本社はサンフランシスコ | "incorporated in the state of Delaware in July 2009"、principal executive offices in San Francisco | B |
| 世界の 330以上の都市にサーバー（125以上の国） | "our network spans more than 330 cities in over 125 countries worldwide" | B |
| お金を払うお客さん 約33万2千（2025年末） | "approximately 332,000 paying customers across more than 190 countries" | B |
| 社員 約5千人 | 5,156 full-time employees（2025-12-31） | B |
| 料金：無料プラン／月額のプラン（Pro・Business）／大きな会社は個別契約（Enterprise） | Free tier、Pay-as-you-go（Pro / Business、monthly or annually）、Enterprise（contracted） | B |
| 2026年7〜9月の売上 約7.8億ドル、1年前より39%増 | Revenue $782.5M、up 39% from $562.0M | A |
| 約4年で一番速い伸び（社長） | "delivering our fastest revenue growth in nearly four years" | A |
| 年10万ドル超を払う大口のお客さん 約5,000、25%増 | Paying customers over $100K/year up 25% to 5,000 | F |
| 3か月で新しいお客さん 15万8千 | 158,000 signed up during the quarter | F（報道）※台本では使わない |
| オープンAIに「ページが変わった時だけ教える」しくみで手伝った | Prince: Cloudflare helped OpenAI … crawl only changed pages, "Cloudflare could actually give them hints when a page had changed." | F |
| 1年間の売上見通し 約29.6億ドル | FY 2026 total revenue $2,963.0 to $2,964.0 million | A |
| 10〜12月の売上見通し 8.45億〜8.46億ドル | Q4 2026 $845.0 to $846.0 million | A |
| 本業はまだ赤字：営業損失 約6,800万ドル（1年前 約3,800万ドル） | GAAP loss from operations $(67.9)M（Q3 2025 $(37.5)M） | A |
| 調整後の本業のもうけは 約1.4億ドルの黒字 | Non-GAAP income from operations $137.1M（17.5%） | A ※台本では「手元に残るお金」を使う |
| 手元に残るお金（フリーキャッシュフロー）約8,200万ドル | Free cash flow $82.1M（1年前 $75.0M） | A |
| もうけの率（粗利益率）74.0%→71.2% に下がった | GAAP gross margin 71.2%（Q3 2025: 74.0%） | A |

## 使わなかった情報
- 共同声明に名を連ねた会社の一覧（アマゾン・アンソロピック等。提案時の Fortune 記事）：今回の取得で記事を開けず、確認できないため使わない。台本は「役所の呼びかけ」と「クラウドフレアの株価」だけにする
- 一時 17%・15.7% の上昇（E・D の見出しや表示）：終値の 13.23%（C）にそろえ「約13%」
- 大口のお客さんの数（約5,000・25%増）は報道（F）のみ。画面の出典に「報道」と書く
- 量子コンピューターがいつ実用になるか：諸説あるため触れない

## 構成メモ
- 困りごと：スマホ決済・ネットバンキングの「鍵」、AIに破られたりしない？（ひなた）。ニュースを見て不安
- なぜ起きる？：ネットの通信は「鍵（暗号）」で守っている。AIの発見と、将来の量子コンピューターで、今の鍵の一部が心配に。役所は「すぐに広く危険ではない」
- 解決する技術：量子でも破られにくい新しい鍵（耐量子暗号）に取り替える
- その会社：クラウドフレア＝サイトと私たちの間に立つ「門番＋近道」。330都市。暗号の取り替えも代わりにやる
- 稼ぎ方：無料プラン→月額プラン→大企業は年契約。無料で広げて、大きい会社から稼ぐ
- 数字・弱点（赤字が広がった・もうけの率の低下・株価がニュースで大きく動く）・まとめ・次回予告
