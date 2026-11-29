# プライバシーポリシー

最終更新日: 2026年11月29日

DeVS（以下「本アプリ」）をご利用いただきありがとうございます。本プライバシーポリシーは、本アプリにおける情報の取り扱いについて説明するものです。

## 1. 収集する情報

### 1.1 ユーザーが入力する情報
- ディスカッションのテーマ（トピック）
- カスタムエージェントの設定情報（名前、専門分野、ペルソナ）
- 議論中に入力した質問、議論の前に書いた意見（入力した場合のみ）
- 議論に添えた PDF ファイル、「ネットで最新の情報を調べる」を選んだこと（Premium プラン・利用した場合のみ）

これらの情報は**端末内（ローカルストレージ）にのみ保存**されます。当社のサーバーにユーザーデータを保存することはありません。

### 1.2 AI応答の生成に使用する情報
ディスカッション機能を利用する際、入力された情報は、AI応答を生成するために以下の AI サービスのいずれか、または複数に送信されます。どのサービスに送信されるかは、ご利用のプラン、対決モード、設定で選んだ AI によって決まります。この通信は当社の Supabase Edge Function を経由して行われます。

- 送信される情報: ディスカッションのテーマ、エージェントのペルソナ設定、会話履歴、議論中に入力した質問・議論の前に書いた意見（入力した場合のみ）、資料の要点（下記 1.3 を利用した場合のみ）
- 送信先:
  - Anthropic 社（Claude API）: https://www.anthropic.com/privacy
  - OpenAI 社（OpenAI API）: https://openai.com/policies/privacy-policy
  - Google 社（Gemini API）: https://policies.google.com/privacy

送信される情報に、氏名やメールアドレスなど、ユーザーを直接特定する情報は含まれません。ただし、テーマ・質問・意見などに個人情報を書いた場合は、その内容がそのまま送信されます。個人情報は入力しないでください。

### 1.3 資料（PDF・ネット検索）に使用する情報
Premium プランでは、議論に PDF を添えたり、議論の前にネットで最新の情報を調べたりできます。いずれも利用した場合のみ、以下のとおり情報が送信されます。この通信も当社の Supabase Edge Function を経由して行われます。

- **PDF を添えた場合**: PDF ファイルの内容が、要点・題名・作成元・日付をまとめるために Google 社（Gemini API）に送信されます。PDF ファイル自体は当社のサーバーに保存せず、要点づくりが終わると破棄します
- **ネットで調べる場合**: ディスカッションのテーマが、検索のために Tavily 社（検索 API）に送信されます。検索結果は、要点にまとめるために Google 社（Gemini API）に送信されます。Tavily 社は、同社の規約に基づき、送信された検索語を保持・分析する場合があります
- まとめた要点は、上記 1.2 の AI サービスに議論の資料として送信されます。要点・題名・出典（参考にしたページの題名と URL）は、ディスカッション履歴の一部として端末内に保存されます
- 送信先:
  - Google 社（Gemini API）: https://policies.google.com/privacy
  - Tavily 社（検索 API）: https://www.tavily.com/privacy

PDF に個人情報が含まれている場合は、その内容がそのまま送信されます。個人情報を含む PDF は添えないでください。

### 1.4 広告に関する情報
本アプリは Google AdMob を使用して広告を表示します。AdMob は広告配信のために以下の情報を収集する場合があります。

- 広告識別子（IDFA / GAID）
- デバイス情報（機種、OS バージョン等）
- おおよその位置情報

本アプリでは**非パーソナライズ広告のみ**を配信しています。

- Google のプライバシーポリシー: https://policies.google.com/privacy
- Google の広告に関するポリシー: https://policies.google.com/technologies/ads

### 1.5 課金情報
本アプリのサブスクリプションおよびチケット課金は Apple（App Store）経由で処理されます。クレジットカード番号等の決済情報は Apple が直接管理しており、当社はこれを一切取得・保持しません。

サブスクリプション状態の管理および購入レシートの検証には RevenueCat を使用します。RevenueCat には、Apple が発行する匿名の購入レシートおよび当社が生成する匿名 ID（個人を特定しない）のみが送信されます。

## 2. 情報の保存場所

| 情報 | 保存場所 |
|------|----------|
| ディスカッション履歴（資料の要点・題名・出典を含む） | 端末内（AsyncStorage）。設定画面で「iCloud 同期」を有効化した場合、Apple iCloud のプライベートデータベース（CloudKit）にも保存されます |
| アプリ設定 | 端末内のみ（AsyncStorage） |
| カスタムエージェント | 端末内（AsyncStorage）。設定画面で「iCloud 同期」を有効化した場合、Apple iCloud のプライベートデータベース（CloudKit）にも保存されます |
| 利用回数 | 端末内のみ（AsyncStorage） |

当社は独自のサーバーにユーザーの個人データを保存しません。「iCloud 同期」はオプション機能であり、初期状態では無効です。同期を有効化した場合のデータの取り扱いは Apple のプライバシーポリシーに従います。

## 3. 第三者サービス

本アプリは以下の第三者サービスを利用しています。各サービスの利用規約・プライバシーポリシーもあわせてご確認ください。

| サービス | 用途 | プライバシーポリシー |
|----------|------|----------------------|
| Anthropic Claude API | AI応答の生成 | https://www.anthropic.com/privacy |
| OpenAI API | AI応答の生成 | https://openai.com/policies/privacy-policy |
| Google Gemini API | AI応答の生成、資料（PDF・検索結果）の要点づくり | https://policies.google.com/privacy |
| Tavily | ネット検索（Premium・利用した場合のみ） | https://www.tavily.com/privacy |
| Google AdMob | 広告の表示 | https://policies.google.com/privacy |
| Supabase | API通信の中継 | https://supabase.com/privacy |
| Apple In-App Purchase | サブスクリプション・チケット課金処理 | https://www.apple.com/legal/privacy/ |
| RevenueCat | 課金状態管理・レシート検証 | https://www.revenuecat.com/privacy |
| Apple iCloud (CloudKit) | ディスカッション履歴・カスタムエージェントの他の端末との同期（任意機能・ユーザーが設定画面で有効化した場合のみ） | https://www.apple.com/legal/privacy/ |

## 4. 子どものプライバシー

本アプリは13歳未満のお子様を対象としておらず、13歳未満のお子様から意図的に個人情報を収集することはありません。

## 5. データの削除

アプリ内のデータはすべて端末内に保存されています。アプリをアンインストールすることで、すべてのデータが削除されます。

## 6. 地域別の権利

### 6.1 欧州経済領域（EEA）のユーザー — GDPR
EU一般データ保護規則（GDPR）に基づき、EEA にお住まいのユーザーには以下の権利があります。

- **アクセス権**: ご自身のデータへのアクセスを求める権利
- **訂正権**: 不正確なデータの訂正を求める権利
- **削除権**: データの削除を求める権利
- **処理の制限権**: データ処理の制限を求める権利
- **データポータビリティ権**: データを移転可能な形式で受け取る権利
- **異議申立権**: データ処理に異議を申し立てる権利

本アプリのデータは端末内にのみ保存されるため、上記の権利はアプリのアンインストールにより行使できます。広告に関するデータについては、端末の設定から広告識別子をリセットすることで対応可能です。

処理の法的根拠: 本アプリのデータ処理は、サービス提供に必要な処理（GDPR第6条1項(b)）および正当な利益（GDPR第6条1項(f)）に基づきます。

### 6.2 カリフォルニア州のユーザー — CCPA
カリフォルニア州消費者プライバシー法（CCPA）に基づき、カリフォルニア州にお住まいのユーザーには以下の権利があります。

- 収集される個人情報のカテゴリを知る権利
- 個人情報の削除を求める権利
- 個人情報の販売をオプトアウトする権利

当社はユーザーの個人情報を第三者に販売しません。権利の行使に関するお問い合わせは、下記の連絡先までご連絡ください。

## 7. プライバシーポリシーの変更

本プライバシーポリシーは、必要に応じて更新されることがあります。変更があった場合は、本ページの最終更新日を更新します。

## 8. お問い合わせ

プライバシーに関するご質問やご要望（データの削除・アクセス要求を含む）がございましたら、以下までご連絡ください。

メール: devate.vs.app@gmail.com

---

# Privacy Policy

Last Updated: November 29, 2026

Thank you for using DeVS (the "App"). This Privacy Policy explains how information is handled in the App.

## 1. Information We Collect

### 1.1 Information You Provide
- Discussion topics
- Custom agent settings (name, specialty, persona)
- Questions you enter during a discussion and the opinion you write before it (only if you enter them)
- PDF files you attach to a discussion, and your choice to search the web for recent information (Premium plan, only if you use these features)

This information is stored **only on your device (local storage)**. We do not store user data on our servers.

### 1.2 Information Used for AI Responses
When using the discussion feature, the information you enter is sent to one or more of the following AI services to generate AI responses. Which services receive it depends on your plan, the battle mode, and the AI you choose in Settings. This communication is routed through our Supabase Edge Function.

- Information sent: Discussion topic, agent persona settings, conversation history, the questions you enter during a discussion or the opinion you write before it (only if you enter them), and key points of reference material (only if you use the features in 1.3 below)
- Destinations:
  - Anthropic (Claude API): https://www.anthropic.com/privacy
  - OpenAI (OpenAI API): https://openai.com/policies/privacy-policy
  - Google (Gemini API): https://policies.google.com/privacy

The information sent does not include anything that directly identifies you, such as your name or email address. However, if you write personal information in a topic, question, or opinion, that text is sent as written. Please do not enter personal information.

### 1.3 Information Used for Reference Material (PDF and Web Search)
On the Premium plan, you can attach a PDF to a discussion or search the web for recent information before it. Only when you use these features, information is sent as described below. This communication is also routed through our Supabase Edge Function.

- **When you attach a PDF**: The contents of the PDF are sent to Google (Gemini API) to summarize its key points and identify its title, author, and date. We do not store the PDF file on our servers; it is discarded once the summary is made
- **When you search the web**: The discussion topic is sent to Tavily (search API) as a search query. The search results are sent to Google (Gemini API) to summarize them. Tavily may retain and analyze the queries it receives under its own terms
- The summarized key points are sent to the AI services in 1.2 above as material for the discussion. The key points, title, and sources (titles and URLs of the pages referred to) are stored on your device as part of the discussion history
- Destinations:
  - Google (Gemini API): https://policies.google.com/privacy
  - Tavily (search API): https://www.tavily.com/privacy

If a PDF contains personal information, its contents are sent as they are. Please do not attach PDFs that contain personal information.

### 1.4 Advertising Information
The App uses Google AdMob to display advertisements. AdMob may collect the following information for ad delivery:

- Advertising identifiers (IDFA / GAID)
- Device information (model, OS version, etc.)
- Approximate location

The App serves **non-personalized ads only**.

- Google Privacy Policy: https://policies.google.com/privacy
- Google Ads Policy: https://policies.google.com/technologies/ads

### 1.5 Billing Information
Subscriptions and ticket purchases in the App are processed through Apple (App Store). Payment information such as credit card numbers is managed directly by Apple. We do not collect or retain any of this information.

We use RevenueCat to manage subscription status and verify purchase receipts. Only Apple-issued anonymous purchase receipts and an anonymous ID generated by us (which does not identify individual users) are sent to RevenueCat.

## 2. Where Information Is Stored

| Information | Storage Location |
|-------------|-----------------|
| Discussion history (including key points, titles, and sources of reference material) | Device (AsyncStorage). Also stored in Apple iCloud's private database (CloudKit) if "iCloud Sync" is enabled in Settings |
| App settings | Device only (AsyncStorage) |
| Custom agents | Device (AsyncStorage). Also stored in Apple iCloud's private database (CloudKit) if "iCloud Sync" is enabled in Settings |
| Usage counts | Device only (AsyncStorage) |

We do not store personal user data on our own servers. "iCloud Sync" is an optional feature and is disabled by default. When you enable iCloud Sync, the handling of synced data is governed by Apple's Privacy Policy.

## 3. Third-Party Services

The App uses the following third-party services. Please review their respective privacy policies.

| Service | Purpose | Privacy Policy |
|---------|---------|---------------|
| Anthropic Claude API | AI response generation | https://www.anthropic.com/privacy |
| OpenAI API | AI response generation | https://openai.com/policies/privacy-policy |
| Google Gemini API | AI response generation, summarizing reference material (PDFs and search results) | https://policies.google.com/privacy |
| Tavily | Web search (Premium, only when used) | https://www.tavily.com/privacy |
| Google AdMob | Ad delivery | https://policies.google.com/privacy |
| Supabase | API communication relay | https://supabase.com/privacy |
| Apple In-App Purchase | Subscription and ticket purchase processing | https://www.apple.com/legal/privacy/ |
| RevenueCat | Subscription status management and receipt validation | https://www.revenuecat.com/privacy |
| Apple iCloud (CloudKit) | Cross-device sync of discussion history and custom agents (optional feature — only when the user enables it in Settings) | https://www.apple.com/legal/privacy/ |

## 4. Children's Privacy

The App is not intended for children under 13 years of age, and we do not knowingly collect personal information from children under 13.

## 5. Data Deletion

All app data is stored on your device. Uninstalling the App will delete all data.

## 6. Regional Rights

### 6.1 Users in the European Economic Area (EEA) — GDPR
Under the General Data Protection Regulation (GDPR), users residing in the EEA have the following rights:

- **Right of access**: Request access to your data
- **Right to rectification**: Request correction of inaccurate data
- **Right to erasure**: Request deletion of your data
- **Right to restriction**: Request restriction of data processing
- **Right to data portability**: Receive your data in a transferable format
- **Right to object**: Object to data processing

Since the App stores data only on your device, these rights can be exercised by uninstalling the App. For advertising-related data, you can reset your advertising identifier in your device settings.

Legal basis for processing: Data processing in the App is based on the necessity for service provision (GDPR Article 6(1)(b)) and legitimate interests (GDPR Article 6(1)(f)).

### 6.2 California Users — CCPA
Under the California Consumer Privacy Act (CCPA), California residents have the following rights:

- The right to know what categories of personal information are collected
- The right to request deletion of personal information
- The right to opt out of the sale of personal information

We do not sell users' personal information to third parties. For inquiries regarding the exercise of these rights, please contact us using the information below.

## 7. Changes to This Policy

This Privacy Policy may be updated as needed. Any changes will be reflected by updating the "Last Updated" date on this page.

## 8. Contact Us

If you have any questions or concerns about privacy (including data deletion or access requests), please contact us at:

Email: devate.vs.app@gmail.com
