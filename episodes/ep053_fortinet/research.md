# ep053 リサーチ：フォーティネット（Fortinet、NASDAQ: FTNT）—「AIが自動でハッキング？」会社の入り口を守る機械と見守りサービスで稼ぐ会社

取得日：2026-12-27（Claude、日本時間 昼）。決算の数字は一次情報（決算発表 2026-10-28、2025年通期の決算発表 2026-02-05）。攻撃の動きはクラウドフレアの報告（12/22）を伝える報道で確認。
オーナー指示（#15、2026-12-27 11:35 JST）：「12/27-1/1はすべて1で作成して」。12/25 朝の提案（T140）の★1。公開予定 2026-12-30（水）18:00 JST。
番組で初めて扱う会社（守る側はクラウドフレア ep032・オクタ ep047 などを扱い済み）。

## 会計期間
- フォーティネットの会計年度は1〜12月（暦年）
- **2026年第3四半期＝2026年7〜9月**（A）。1年前＝2025年7〜9月
- 2025年（通期）＝2025年1〜12月（B）
- 金額は米ドル（円に直さない）

## 出典一覧
| 記号 | 資料 | 種類 | URL | 取得日 |
|---|---|---|---|---|
| A | Fortinet「Fortinet Reports Strong Third Quarter 2026 Financial Results」（2026-10-28、GlobeNewswire の転載） | 一次（決算） | https://www.generation-nt.com/communiques-presse/fortinet-reports-strong-third-quarter-2026-financial-results-2083611 | 2026-12-27 |
| B | Fortinet「Fortinet Reports Strong Fourth Quarter and Full Year 2025 Financial Results」（2026-02-05、転載） | 一次（決算） | https://mfn.se/one/a/fortinet/fortinet-reports-strong-fourth-quarter-and-full-year-2025-financial-results-70747677 | 2026-12-27 |
| C | Fortinet「Why Fortinet」（会社紹介、2026-09-30 時点の数字） | 一次 | https://www.fortinet.com/corporate/about-us/why-fortinet | 2026-12-27 |
| D | MarketBeat「Fortinet Q3 Earnings Call Highlights」（2026-10-28 の決算説明会の要約） | 報道（説明会の発言） | https://www.marketbeat.com/instant-alerts/transcript-fortinet-q3-earnings-call-highlights-2026-10-28/ | 2026-12-27 |
| E | ITmedia NEWS「Cloudflare、AIサイバー攻撃の急増を報告 インシデント対応の依頼は12月に入り3000%増」（2026-12-24。クラウドフレア公式ブログ 12/22 を紹介） | 報道 | https://www.itmedia.co.jp/news/article/2612/24/2000004362/ | 2026-12-27 |
| F | ITmedia AI＋「AI文字起こし『Notta』2日ぶり復旧 攻撃検知で一時停止 顧客データへの影響は『調査中』」（2026-12-22） | 報道 | https://www.itmedia.co.jp/aiplus/article/2612/22/2000004268/ | 2026-12-27 |
| G | Quartr「Ken Xie: from Stanford to Fortinet」 | 報道（創業の経緯） | https://quartr.com/insights/company-research/ken-xie-from-stanford-to-fortinet | 2026-12-27 |
| H | ＠IT「VPN設定の不正変更も CISA、Fortinet製品の認証バイパス脆弱性に関するガイダンスを公開」（2026-03-04） | 報道 | https://atmarkit.itmedia.co.jp/ait/articles/2603/04/news067.html | 2026-12-27 |
| I | キヤノン「FortiGate（中小企業ソリューション）」 | 一次（販売会社） | https://canon.jp/business/solution/smb/list/security/fortigate | 2026-12-27 |
| J | Cloudflare 公式ブログ（2026-12-22）※この環境から開けず、E で内容を確認 | 一次 | https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/ | （未取得） |

## 台本・画面で使う数字・事実の照合表
| 台本・画面の表現 | 元の数字・記述 | 出典 |
|---|---|---|
| 文字起こしアプリ Notta が「外部からの攻撃を検知」して12月20日に停止 | 12/20 に停止、「外部からの攻撃を検知した」 | F |
| 12月22日の朝に復旧。お客さんのデータへの影響は調査中 | 12/22 5:24 に復旧、顧客データへの影響は調査中 | F |
| 保存済みの録音・文字起こしは見られる | 以前に保存した録音・文字起こしは閲覧可能 | F |
| 原因は、まだ発表されていない | 原因・影響・再発防止策は後日説明 | F |
| （Notta の件と AI の攻撃・フォーティネットは結びつけない） | — | — |
| 12月22日、クラウドフレアが報告 | 12/22（現地時間）公式ブログ | E |
| AI エージェントに偵察から侵入まで自動でやらせる道具 | 偵察や侵入などを AI エージェントに自動で実行させる「攻撃用フレームワーク」 | E |
| 12月1日から、事故対応の依頼が3000%増（約31倍） | REACT への対応依頼が 12/1 以降で 3000% 増 | E（3000%増＝31倍は計算） |
| 狙われたのは、開発用・テスト用のサイト | 開発用・テスト用サイト。本番ほど管理が厳しくない | E |
| 読み取り専用の鍵1本から、約10時間で28GB超が盗まれた | 読み取り専用アクセストークン1つから約10時間で 28GB 以上 | E |
| 対策：公開サイトの点検、本人確認、アクセス回数の制限 | 同上 | E |
| フォーティネットは2000年創業 | founded in 2000 | C・G |
| 創業者はケン・ジーさんと弟のマイケル・ジーさん | co-founded with his brother Michael Xie | G |
| 2009年にナスダックに上場 | IPO 2009, Nasdaq | G |
| 本社はアメリカ・カリフォルニア州サニーベール | 決算発表の発信地 Sunnyvale, Calif. | B |
| 主力の機械はフォーティゲート（会社のネットの入り口の門番＝ファイアウォール） | FortiGate | C・I |
| 機械の出荷 1,800万台超（2026年9月末時点） | 18M+ units shipped | C |
| お客さん 100万超 | More than 1,000,000 customers / 1M+ lifetime customers | A・C |
| 自前の専用チップ（SPU）を作る、唯一のセキュリティ会社としている | the only security vendor to develop and build custom SPUs | C |
| 日本でもキヤノンなどが中小企業に売っている | キヤノンシステムアンドサポートが FortiGate を提供 | I |
| 2025年（1〜12月）の売上 約68億ドル、14%増 | 6,799.6百万ドル、+14% | B |
| 2025年の機械（製品）の売上 約22億ドル、サービス 約46億ドル（サービスが約3分の2） | 製品 2,218.4、サービス 4,581.2百万ドル（4,581.2÷6,799.6≒67%） | B |
| これから売上になる「前受けのお金」約79億ドル（2026年9月末） | 繰延収益 短期 3,961.0＋長期 3,973.4＝7,934.4百万ドル | A |
| AI を使う社員の通信をチェックするサービスを、この3か月で始めた | FortiGuard Inline AI Security Service を同四半期に導入 | D |
| 2026年7〜9月の売上 約20.8億ドル、20%増 | 2,078.4百万ドル（前年 1,724.9）、+20% | A |
| 機械の売上 約7.65億ドル、37%増 | 765.0百万ドル（前年 559.3）、+37% | A |
| サービスの売上 約13.1億ドル、13%増 | 1,313.4百万ドル（前年 1,165.6）、+13% | A・D |
| 請求額（お客さんに請求したお金）約23.4億ドル、29%増 | Billings 2,336.3百万ドル、+29% | A |
| 本業のもうけ率 約34%（売上100ドルで34ドル） | GAAP 営業利益率 33.9% | A |
| 純利益 約6.36億ドル | GAAP 純利益 635.5百万ドル | A |
| 1年間（2026年）の売上予想 81.25億〜82.15億ドル（約20%増）に引き上げ | 8.125〜8.215B、20%増に引き上げ | A |
| 100万ドル超の大口契約が51%増 | Deals over $1 million: up 51% | D |
| 2026年1月、クラウドの本人確認の弱点が悪用された | CVE-2026-24858（FortiCloud SSO の認証バイパス）、1/27 に CISA が KEV に追加 | H |
| 被害例：ファイアウォールの設定を勝手に変えられた、勝手にアカウントを作られた | 同上 | H |
| フォーティネットは1月26日に機能を一時止め、27日に直して再開 | 同上 | H |
| アメリカ政府の担当機関（CISA）が、すぐ更新するよう呼びかけ | 同上 | H |
| クラウドフレアも AI で攻撃を見つける守りを試験中（ライバルも AI に力） | Autonomous WAF をクローズドβ | E |
| ライバル：パロアルトネットワークス、クラウドストライク、クラウドフレアなど | 一般的な説明（番組で扱った会社） | — |

## 台本に入れなかったもの
- ファイアウォールの世界シェア（%）：一次情報で確かめられず
- Notta が攻撃された原因・AI との関係：未発表のため、つなげない
- 円での金額：為替で変わるため使わない
