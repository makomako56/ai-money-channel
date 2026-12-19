# ep047 リサーチ：オクタ（Okta, Inc.、Nasdaq: OKTA）—「画面を隠しても、指の動きの動画からAIが暗証番号を当てた」？ パスワードに頼らないログインを売る会社

取得日：2026-12-19（Claude、日本時間 12時台）。決算の数字は一次情報（オクタの決算発表＝Business Wire 配信の Finviz 転載、2026-12-01 米国時間。SEC の 8-K 添付 99.1 と同じ文書）。会社の基本情報は 10-K（2026年1月31日締め）。暗証番号の検証・株価は報道。
オーナー指示（#15、2026-12-19 11:56 JST）：「12/24は1で作成して」。12/19 朝の提案（T131）の★1。公開予定 2026-12-24（木）18:00 JST。
初めて扱う会社。

## 会計期間
- オクタの会計年度は2月〜翌年1月（FY2026＝2025年2月〜2026年1月31日）
- **FY2027 第3四半期＝2026年8月1日〜10月31日（2026年8〜10月）**（A）。1年前＝FY2026 第3四半期（2025年8〜10月）
- 金額は米ドル（円への換算はしない）

## 出典一覧
| 記号 | 資料 | 種類 | URL | 取得日 |
|---|---|---|---|---|
| A | Okta「Okta Announces Third Quarter Fiscal Year 2027 Financial Results」（2026-12-01、Business Wire 配信の Finviz 転載。SEC 8-K 添付 99.1） | 一次（決算発表） | https://finviz.com/news/428822/okta-announces-third-quarter-fiscal-year-2027-financial-results ／ https://www.sec.gov/Archives/edgar/data/0001660134/000166013426000086/okta-10312026_ex991.htm | 2026-12-19 |
| B | Okta 10-K（2026年1月31日締め） | 一次 | https://www.sec.gov/Archives/edgar/data/1660134/000166013426000020/okta-20260131.htm | 2026-12-19 |
| C | Okta「Okta announces fourth quarter and fiscal year 2026 financial results」（2026-03-04） | 一次 | https://www.okta.com/newsroom/press-releases/okta-announces-fourth-quarter-fiscal-year-2026-financial-results/ | 2026-12-19 |
| D | Okta 会社紹介ページ | 一次 | https://okta.com/company/ | 2026-12-19 |
| E | Okta 8-K（2021-03-03、Auth0 買収の発表） | 一次 | https://www.sec.gov/Archives/edgar/data/1660134/000119312521067561/d149091dex991.htm | 2026-12-19 |
| F | Okta セキュリティ「October Customer Support Security Incident - Update and Recommended Actions」（2023-11-29） | 一次 | https://sec.okta.com/october-security-incident-recommended-actions | 2026-12-19 |
| G | 9to5Mac「AI model used MacBook webcam to work out iPhone passcodes from thumb movements」（2026-12-16） | 報道 | https://9to5mac.com/2026/12/16/ai-model-used-macbook-webcam-to-work-out-iphone-passcodes-from-thumb-movements/ | 2026-12-19 |
| H | Cybernews「GPT-6.3 Astra can guess a phone's password from a video, a viral test claims」（2026-12-16） | 報道 | https://cybernews.com/ai-news/astra-guess-phone-password/ | 2026-12-19 |
| I | FIDO Alliance「Passkeys」 | 一次（業界団体） | https://fidoalliance.org/passkeys-2/ | 2026-12-19 |
| J | Schaeffer's（Finviz 転載）「Okta Stock Brushes Off Strong Q3, Bull Notes」（2026-12-02） | 報道 | https://finviz.com/news/429167/okta-stock-brushes-off-strong-q3-bull-notes | 2026-12-19 |
| K | StockStory「Okta (OKTA) Q3 CY2026 Deep Dive」（2026-12） | 報道（参考） | https://stockstory.org/us/stocks/nasdaq/okta/news/earnings-call/okta-q3-cy2026-deep-dive-large-enterprise-and-ai-product-traction-offset-by-cautious-outlook | 2026-12-19 |

## 台本・画面で使う数字の照合表
| 台本・画面の表現 | 元の数字・記述 | 出典 |
|---|---|---|
| 12月16日、Xで広まった検証の報道 | 9to5Mac・Cybernews ともに 2026-12-16 掲載。投稿は X の @Intelligence_ai | G・H |
| 画面を隠して暗証番号を打つ動画（MacBook のカメラで撮影） | screen "completely obscured", filmed with a MacBook webcam | G |
| 親指の動きから | judged from thumb movements | G |
| 5本中4本で、10回以内に正解 | "4 out of 5 videos" "within its first 10 tries" | G・H |
| 独自に確かめられていない／5本は少なすぎる | "Cybernews wasn't able to independently verify these claims"、専門家は 1,000回以上の試験が必要と | H |
| スマホ本体が手元にないと使えない／顔や指で開けることが多い／何度も間違えると待たされる | 9to5Mac が挙げた3つの壁（Face ID・Touch ID、物理的な入手、試行回数の制限と待ち時間） | G |
| パスキー：パスワードの代わり。スマホのロック解除と同じ（指・顔・PIN）で使う。のぞき見・偽サイトに強い。サイトに秘密を渡さない | "Passkeys are a password replacement technology" "unlocked by the user the same way they unlock their device" "resistant to phishing … no shared secrets" | I |
| 2009年創業、創業者 トッド・マッキノンら | In 2009, co-founders Todd McKinnon and Frederic Kerrest | D |
| 本社はサンフランシスコ | 100 First Street, San Francisco | B・D |
| 社員 約6,400人 | 6,366人（2026年1月31日） | B |
| お客さんは2万社以上 | more than 20,000 customers（2026年1月31日） | B |
| 年間契約10万ドル超のお客さん 約5,100社 | 5,100 | B（台本では使わない） |
| 7,000以上のアプリとつながる | over 7,000 integrations | B |
| アメリカの大企業トップ100社の3分の2が使う | Two-thirds of the Fortune 100 | D |
| 最大のライバルはマイクロソフト。セットで売られる危なさ | principal competitor is Microsoft／bundling products | B |
| 売上の約98%が利用料（サブスク） | 利用料 8.19億ドル ÷ 売上 8.34億ドル ≒ 98.2%（計算） | A |
| 2021年に Auth0 を約65億ドル（株で）で買収。アプリのログインを作る会社 | approximately $6.5 billion, Okta Class A common stock | E |
| 2026年8〜10月の売上 約8.3億ドル、1年前より12%増 | Revenue $834M, up 12% | A |
| 利益（純利益）約1.2億ドル | GAAP net income $121M | A |
| これから受け取る契約の残り 約50億ドル、17%増 | RPO $5.019B, up 17% | A |
| 手元に残ったお金（フリーキャッシュフロー）約2.3億ドル | Free cash flow $225M | A（台本では「約2.3億ドル」） |
| 次の3か月の売上 約8.37〜8.41億ドルの見通し | Q4 FY27 $837M–$841M（10〜11%増） | A |
| 1年間（2025年2月〜2026年1月）の売上 約29億ドル、12%増 | FY2026 revenue $2.919B, up 12% | C |
| CEO「ITのあらゆる層がエージェント（AI）になっていく」 | "Every layer of the IT stack is becoming agentic…" | A |
| AIエージェント向けの製品のお客さんが倍に（数は非公表）／売上になる時期ははっきりしない | AI agent customer base doubled; timeline for material revenue uncertain | K（報道。台本は「会社の説明として報道」） |
| 決算の翌日、株は約6%下がって始まる見込みと報道（次の3か月の利益の見通しが予想に届かず） | down 5.8% at $194.26 ahead of the bell; Q4 EPS guidance 97–99 cents vs $1.03 | J |
| 10月12日に4年ぶりの高値（235ドル） | Oct. 12 four-year highs of $235 | J |
| 2023年、オクタのお客さん対応（サポート）の仕組みに不正アクセス。サポートの利用者全員の名前とメールアドレスが盗まれた（パスワードは含まない） | report listing names and email addresses of all customer support system users; no credentials | F |
| オクタ自身が、管理者にはのぞき見・偽サイトに強いログイン（FIDO2 など）をすすめた | encourages phishing-resistant authenticators such as FastPass, FIDO2 WebAuthn | F |

## 扱わないこと・注意
- 暗証番号を当てる方法の詳しい説明はしない（悪用防止）。検証は「話題になった・未確認」と言う
- 売買をすすめない。株価は報道として扱う
- OpenAI は非上場のため主役にしない
- 「会社の人は、だれがどこに入れるかを管理できる」は一般的な説明（ID管理のしくみ）。数字は使わない
- 「1年間の売上 約29億ドル（2025年2月〜2026年1月）」は C（FY2026 revenue $2.919B）
