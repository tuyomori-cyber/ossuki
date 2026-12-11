# OSSUKI（オースキ）企画書 v0.2
2026-12-11 / 初期構想

## 1. 名称と理念
OSSUKI は OSS (Open Source Software) と SUKI（日本語の「好き」）の S を共有した造語。開発者・メンテナーへの敬意、感謝、支援の気持ちを表す。

Respect the creators. Support the projects.（作り手に敬意を。プロジェクトに支援を。）

発端は旧Xubuntuロゴのワッペンを帽子につけたいという個人的な希望。複数のロゴを用いたTシャツの製作に発展し、利用許諾を調査して公開することで他の愛好家と権利者双方に還元する。権利の自由化を要求したり、許可の寛容さを評価・ランキング化したりする活動ではない。

## 2. 活動範囲
当初は非営利の情報公開サイト・GitHubプロジェクト。OSSUKIブランドの衣類販売は当面対象外。個人用グッズの製作を起点に、一般許可、非営利配布、商用販売の条件も調査する。将来の販売や利益還元は別途検討し、現時点では決定しない。

初期対象はGNU、Linux名称・商標、Tux原画（権利主体を分離）。次にSlackware、Debian、Red Hat、SUSE/openSUSE、Gentoo、Arch、Fedora、Ubuntu、Mint、Xubuntu等。DEはKDE、Xfce、GNOME、LXDE、LXQt、MATE、Cinnamon、Budgie、COSMIC等。さらにLinux周辺技術、プログラミング言語、OSSツール、LLM、オープンハードウェア、知識・科学・文化・非営利団体などへ部門を拡張できる。

## 3. 調査方法
1. 公式規定、ロゴ素材、名称・文字商標、著作権・商標の権利主体を確認する。旧ロゴは別バージョンとして扱う。
2. 公開規定で不明な事項を権限のある窓口へ共通テンプレートで問い合わせる。送信文と版番号を保存する。
3. 個別許可と一般許可を分離し、用途ごとに回答を記録する。個人許可を一般許可へ拡張しない。
4. 回答原文の公開許可を確認し、許可された範囲のみ掲載する。個人連絡先は非公開。公開不可の場合は要約の公開可否も確認する。
5. 原文・翻訳・編集者の解釈を区別し、公式根拠、確認日、回答者の役割、条件、対象地域・期間を記録する。無回答は不許可ではない。矛盾や不明点は未確認とする。
6. 規定の変更を追跡し、訂正履歴を残す。第三者のPRも根拠を確認して採用する。

## 4. データ項目（草案）
プロジェクト名、部門、公式サイト、権利主体、対象種別（図形ロゴ・公式文字ロゴ・通常書体の名称）、対象名称・表記、対象ロゴと版、素材URL、著作権条件、商標条件、個人利用、非営利配布、商用販売、業者への有償委託、他ロゴとの併記、改変・単色化、旧ロゴ、帰属表示、寄付条件、個別許可の対象者・範囲、一般許可、問い合わせ日、回答日、公開可否、根拠URL、最終確認日、地域・期限、備考。

図形ロゴ、公式文字ロゴ（ワードマーク）、通常書体で記載する名称（例：Xubuntu）は別々に許諾状況を記録する。名称のみ、ロゴのみ、両者の併記についても区別し、片方の許可から他方の許可を推定しない。

各用途の状態は「申請不要」「公開条件付き」「個別申請必要」「不許可」「未確認」を基本とし、個別回答の状態（未送信・回答待ち・許可・条件付き・不可・無回答）とは独立させる。単純な○×だけで条件を省略しない。

## 5. 共通問い合わせテンプレート v0.2（英語）
Subject: Inquiry Regarding Logo and Name Usage Permissions for Custom Merchandise

Dear [Project Name] Team,

I am a technology enthusiast from Japan interested in creating custom merchandise featuring the logos and names of projects and organizations that I admire.

I am also planning to build a publicly accessible database documenting logo and name usage permissions to help others understand and respect the rights of each project.

I would appreciate your clarification on the following questions. Please distinguish between graphical logos, official wordmarks, and project names written in ordinary typefaces (plain text), where the permissions differ:

1. Personal use: May I use your logo and/or project name on custom T-shirts, hats, and embroidered patches for my own personal use?
2. General permission: Is this permission available to anyone under the same conditions, or is individual approval required?
3. Commercial use: Is the production and sale of merchandise featuring your logo and/or project name permitted? If so, under what conditions?
4. Third-party manufacturing: May I commission a professional printing or embroidery company to manufacture these items?
5. Combination with other logos and names: May your logo or name be displayed alongside the logos or names of other projects and organizations?
6. Plain-text names and wordmarks: May I print your project name in an ordinary typeface, without using the official logo or wordmark? May I also use the name together with your logo? Are there any separate restrictions on spelling, capitalization, typography, or trademark notices?
7. Historical logos: Do the same permissions apply to previous versions of your official logo?
8. Usage conditions: Are there any additional requirements concerning colors, proportions, attribution, or other aspects of logo or name usage?
9. Publication of correspondence: May I publish this inquiry and your response, in whole or in part, in the publicly accessible database? Personal contact information will not be published.

The purpose of this database is to document existing permissions accurately, respect the rights of each organization, and help enthusiasts express their support responsibly.

If this inquiry is discussed on a mailing list or public forum, I would appreciate receiving a direct email notification or a link to the discussion.

Thank you for your time and assistance.

Best regards,
[Your Name]

運用補足：非営利配布、対象地域、期間、旧ロゴの具体的URLなどは必要に応じて追加質問する。公開規定で明確な項目は再質問を省略し、実際に送った文面を保存する。

## 6. 公開・実装方針（案）
GitHubでMarkdownとYAML/JSONを管理し、必要に応じてGitHub Pagesで日英の一覧を公開。最初はREADMEと調査記録だけでもよい。サイトへのロゴ・名称掲載はグッズ利用と別の許可として扱い、未確認の場合は公式素材へのリンクのみ。個別メールの非公開情報は公開リポジトリやその履歴に入れない。公式グッズ・寄付先の案内も検討する。

構成案：README.md、docs/philosophy.md、docs/methodology.md、docs/trademark-research.md、templates/inquiry-v0.2.en.md、data/<category>/<project>/permissions.yaml、公開可能なinquiry.md・response.md、website/。

## 7. グッズ・アート構想
表面に各プロジェクトのロゴを初版公開順に並べ、背面にTux。ディストロ編、DE編、言語編、LLM編などのシリーズ、派生系譜図、帽子・交換式ワッペン。年代は発足と初版公開を区別する。旧XubuntuのCircle of Friends中央にネズミがいるロゴは特に希望する素材。

将来は許諾確認済みロゴを用いた巨大モザイクアート（Tux等）や、各ロゴから調査情報へ移動できるWeb作品。形状・色・余白・併記・縮小・Web公開の条件を守る。公開可能なデザインギャラリーや販売利益の還元は将来案であり未決定。

## 8. OSSUKI名称の予備調査
ユーザー提示のJ-PlatPat検索ではOSSUKI完全一致なし。称呼オースキで2件。
- 第6175007号：株式会社オオスキ／現場市場、2019-08-30登録、第35類。広告、経営助言、市場調査、商品の販売情報、ウェブ経由の事業情報、オンライン市場、被服等の小売・卸売など広い指定役務。類似群35A01、35A02、35B01、35K02等。OSSUKIの非営利ロゴ許諾情報サイトとは目的が異なるが、事業情報・販売促進関連役務との類似性は未判断。将来の販売・広告は再調査対象。
- 第6723019号：AUSQI、2023-08-02登録、第9類。液晶パネル・保護シート、バッテリー・充電装置等。類似群07E01、11A01、11A03、11B01、11C01、24A01。予定する情報サイトとは指定商品の内容が異なる。
- 米国出願97921952（OSSUKI、第28類）：過去の会話で民間DB上失効との情報あり。公式原簿未確認。
- 同名のYouTube/Twitchアカウント、Amazonの玩具商品が検索で検出された（ユーザー調査）。同名のOSS許諾情報サイトの存在は未確定。
  - https://www.youtube.com/channel/UC5eqPhwQ4CUbIlN8jNrrAbQ
  - https://www.amazon.ae/Ossuki-Squeeze-Panda-Decompression-Kneading/dp/B0C6DV8GM3
  - https://m.twitch.tv/ossuki/videos?filter=clips&lang=ko

名称はOSSUKI（オースキ）を採用する方向。上記は予備調査であり、法的安全性の保証ではない。商標原簿・海外・類似称呼の網羅確認は未完了。活動拡張時に再調査する。

## 9. MVPと次の行動
Webサイトの完成ではなく、GNU/Linux基盤の最初の調査を公式規定の確認から公開まで一巡させることをMVPとする。GNU、Linux名称、Tuxを別々に調査し、不明点のみ問い合わせる。続いてXubuntu旧ロゴを含む主要ディストロへ展開する。現時点で問い合わせ送信・許可取得・サイト公開は未実施。

## 10. 改訂履歴
- v0.2：名称の通常書体による印刷、公式文字ロゴ、図形ロゴを区別して調査する方針を追加。問い合わせテンプレートを更新。
