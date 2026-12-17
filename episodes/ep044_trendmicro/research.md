# ep044 リサーチ：トレンドマイクロ（東証プライム 4704）

取得日：2026-12-17（Claude、日本時間 16時台）。決算の数字は一次情報（2026年12月期 第3四半期決算短信、2026-11-12 発表／同 CFO 決算説明資料）。会社の基本情報は会社サイト。攻撃のニュース・会社の情報流出は報道。
オーナー指示（#15、2026-12-17 15:31 JST）：「12/19-23までは①で作成して」（T123 の★1）。公開予定 2026-12-21（月）18:00 JST。

## 会計期間
- 会計年度は1〜12月。**2026年12月期 第3四半期（Q3）＝2026年7〜9月**、第3四半期累計＝2026年1〜9月
- 金額は円（ARR だけ米ドル）

## 出典一覧
| 記号 | 資料 | 種類 | URL | 取得日 |
|---|---|---|---|---|
| A | 2026年12月期 第3四半期決算短信〔日本基準〕(連結)（2026-11-12） | 一次 | https://finance-frontend-pc-dist.west.edge.storage-yahoo.jp/disclosure/20261112/20261110571239.pdf | 2026-12-17 |
| B | 2026年12月期 第3四半期 決算報告（CFO マヘンドラ・ネギ、2026-11-12） | 一次 | https://www.trendmicro.com/content/dam/trendmicro/global/ja/about/investor-relations/reports-presentation/2026/2026q3/Y2026Q3_CFO_J_final.pdf | 2026-12-17 |
| C | トレンドマイクロ 会社概要 | 一次 | https://www.trendmicro.com/ja_jp/about/profile.html | 2026-12-17 |
| D | トレンドマイクロ 企業理念・沿革 | 一次 | https://www.trendmicro.com/ja_jp/about/history-vision-values.html | 2026-12-17 |
| E | ロイター「US space, energy and patent agencies hit by new AI hacking wave, data shows」（2026-12-14、Virginia Business 転載） | 報道 | https://virginiabusiness.com/ai-hacking-wave-hits-nasa-energy-department-patent-office/ | 2026-12-17 |
| F | SecurityWeek「US Government Servers Hacked via NemesIIS Flaw in AI-Driven Attacks」（2026-12-14） | 報道 | https://securityweek.com/us-government-servers-hacked-via-nemesiis-flaw-in-ai-driven-attacks | 2026-12-17 |
| G | テクノエッジ「.NET Frameworkの脆弱性『NemesIIS』が国内でも被害報告…」（2026-12-11。JPCERT/CC の注意喚起の更新） | 報道 | https://www.techno-edge.net/article/2026/12/11/5982.html | 2026-12-17 |
| H | INTERNET Watch「『NemesIIS』悪用の攻撃でパートナーポータルの情報の一部が流出、トレンドマイクロが発表」（2026-12-15） | 報道 | https://internet.watch.impress.co.jp/docs/news/2165089.html | 2026-12-17 |
| I | BleepingComputer「Trend Micro discloses data breach after NemesIIS attacks」（2026-12-15） | 報道 | https://bleepingcomputer.com/news/security/trend-micro-discloses-data-breach-after-nemesiis-attacks | 2026-12-17 |

取得できなかったもの：トレンドマイクロ自身の情報流出のお知らせ（日本語サイトのお知らせ一覧に見当たらず）→ H・I の報道（会社の発表の内容）で代用。ScanNetSecurity（12/14）・カスペルスキーの発表（12/10「1,000超の組織」）は取得の許可待ちで開けず、使わない。

## 台本・画面で使う数字の照合表
| 台本・画面の表現 | 元の数字 | 出典 |
|---|---|---|
| 1〜9月の売上 約2,239億円、約10%増 | 売上高 223,913百万円（+10.4%） | A |
| 7〜9月の売上 約753億円、9%増 | 75,317百万円（+9%） | B（スライド4） |
| 会社向け（TrendAI）の7〜9月の売上 約570億円、12%増 | TrendAI 57,017百万円（+12%） | B（スライド18） |
| 個人向け（TrendLife） | 18,237百万円（+1%）。台本では金額は言わない | B（スライド18） |
| 毎年入る契約の金額（ARR）約12.9億ドル、8%増。社内の参考の数字 | TrendAI ARR $1,292M、+8%（Non-GAAP、固定為替、社内管理目的） | B（スライド7） |
| 1年間の売上 約3,015億円の見通し | 通期予想 301,500百万円（+9.2%）、変更なし | A |
| 1〜9月の営業利益 約350億円、約21%減 | 35,023百万円（△21.2%） | A |
| 1年間の営業利益 約23%減の見通し | 通期予想 44,400百万円（△23.2%） | A |
| 7〜9月の費用 17%増 | 原価・販管費 62,085百万円（+17%） | B（スライド11） |
| クラウドの代金 約69億→約103億円 | Cloud 6,935→10,327百万円 | B（スライド11・37） |
| 円安の影響 約31億円（会社の試算） | 費用の前年比増加のうち約31億円は円安の影響との試算 | B（スライド11） |
| 前払いでもらった分 約2,188億円 | 繰延収益 2,188億円（2026年9月末） | B（スライド25〜26） |
| 日本は約3割、海外は約7割 | 1〜9月 日本 66,016百万円 ÷ 223,913百万円 ＝ 29.5% | A |
| アジアの売上 約22%増 | アジア・パシフィック地域 63,267百万円（+21.6%、1〜9月） | A |
| 1989年にできた会社、3人で創業（エバ・チェンさんたち） | 設立 1989年10月24日。1989年にスティーブ・チャン、ジェニー・チャン、エバ・チェンの3名が共同で設立 | C・D |
| エバ・チェンさんは今の社長 | 代表取締役社長（CEO）エバ・チェン | C |
| 本社は東京・新宿 | 東京都新宿区新宿4-1-6 JR新宿ミライナタワー | C |
| 社員 約6,600人 | 6,592人（2026年9月末） | B（スライド10）。C は 6,717名（2025年12月31日） |
| 12月14日 ロイターの報道、犯人は2人組、NASA・エネルギー省など約80か所 | 「the pair of hackers」、NASA・Department of Energy・Patent Office ほか「nearly 80 other」federal, state, and local agencies | E（報道） |
| AIの道具を使って次々に入り込んだ | 侵入者の AI ツールが標的の侵害を助けた経過のデータ。Infrawatch は AI の侵入ツール（Artex）で並行して侵入とみる | E・F（報道） |
| 狙われた所は300を超える可能性 | Hudson Rock・SocRadar のブログで潜在的な被害は300超 | E（報道） |
| AIで攻撃は最大100倍速いという声 | SocRadar CEO「AI is enabling attackers to operate up to 100 times faster than before」 | E（報道） |
| 入口はマイクロソフトのソフトの弱点、12月9日に発表 | .NET Framework の脆弱性 CVE-2026-142748（NemesIIS、CVSS 9.8）、12月9日に公表（米国時間 12/8） | G・F |
| 数時間で攻撃が始まった | 「In-the-wild exploitation began within hours」 | F（報道） |
| 日本でも被害の報告 | JPCERT/CC が12月11日に注意喚起を更新、国内組織から被害の報告を受けた（件数・組織名は非公表） | G（報道） |
| 12月15日、この会社も被害を発表。同じ弱点で、サーバー1台から流出 | NemesIIS を悪用した攻撃で、影響を受けた IIS サーバーの1台から情報が流出 | H・I（報道） |
| 取引先向けサイトの名前やパスワードなど | パートナーポータル：氏名・会社名・メールアドレス・ユーザー名・ログインパスワード | H・I（報道） |
| 製品や契約には影響はないと説明、パスワードはすぐ変えた | 製品・サービス・契約への影響なし、対象のパスワードはすべてリセット、不正ログインは確認されていない | H・I（報道） |
| 守る技術（見張り役・仮の盾） | 一般的な説明（怪しい動きの検知、修正前の攻撃を止める仮想パッチ）。数字なし | — |

## 使わなかったもの
- Vision One SaaS ARR（+46%・5.64億ドル）：CXOToday の記事のみで、決算説明資料（B）に記載なし
- カスペルスキーの「1,000超の組織」：一次資料を開けず
- Huntress の「3,066組織・3,395台（12/12時点）」：F・I にあるが、台本を短くするため使わない
- 株価：今回は使わない
- 配当：2026年12月期の期末は未定（A）。台本では触れない
