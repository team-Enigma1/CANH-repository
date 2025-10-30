# Welcome to your Expo app 👋

This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   npm install
   ```

2. Start the app

   ```bash
   npx expo start
   ```

In the output, you'll find options to open the app in a

🗂️ 更新されたフォルダ構成（Cấu trúc thư mục cập nhật）
app/
├── (tabs)/                          # メインアプリのナビゲーション（新しい5つのタブ）
│   ├── _layout.tsx                 # 🆕 新しいタブナビゲーションレイアウト（5つのタブ）
│   ├── index.tsx                   # 🆕 ホーム画面（天気・ケア・クイックアクション統合）
│   ├── plants/                     # 「植物」タブ - 拡張版
│   │   ├── _layout.tsx
│   │   ├── index.tsx
│   │   ├── [id].tsx
│   │   ├── add.tsx
│   │   └── diary/                  # 🆕 成長日記機能
│   │       ├── index.tsx
│   │       ├── take-photo.tsx      # 写真撮影ページ
│   │       ├── growth-timeline.tsx # 成長タイムライン
│   │       └── [entryId].tsx       # 日記詳細ページ
│   ├── ai-assistant/               # 🆕 AIアシスタントタブ
│   │   ├── _layout.tsx
│   │   ├── index.tsx               # AIチャットメイン画面
│   │   ├── disease-detection.tsx   # カメラで病気検出
│   │   ├── growth-prediction.tsx   # 成長予測機能
│   │   └── care-recommendations.tsx # スマートケア提案
│   ├── community/                  # 🆕 コミュニティタブ（旧Discoverの代わり）
│   │   ├── _layout.tsx
│   │   ├── index.tsx               # コミュニティフィード（SNS）
│   │   ├── discover/               # 🆕 知識発見（旧Discover）
│   │   │   ├── index.tsx
│   │   │   ├── plants-library.tsx  # 植物ライブラリ
│   │   │   ├── tips.tsx            # 栽培ヒント
│   │   │   └── seasonal-advice.tsx # 季節別アドバイス
│   │   ├── social/                 # 🆕 ソーシャル機能
│   │   │   ├── feed.tsx            # 投稿一覧
│   │   │   ├── create-post.tsx     # 投稿作成ページ
│   │   │   ├── [postId].tsx        # 投稿詳細ページ
│   │   │   └── profile/[userId].tsx # ユーザープロフィール
│   │   ├── qa/                     # 🆕 Q&Aセクション
│   │   │   ├── index.tsx
│   │   │   ├── ask.tsx             # 質問作成ページ
│   │   │   └── [questionId].tsx    # 質問詳細
│   │   └── marketplace/            # 🆕 マーケットプレイス
│   │       ├── index.tsx           # 商品おすすめ
│   │       ├── [productId].tsx     # 商品詳細＋アフィリエイトリンク
│   │       ├── local-stores.tsx    # 近くの店舗検索
│   │       ├── recommendations.tsx # AIおすすめ商品
│   │       └── categories/
│   │           ├── seeds-plants.tsx # 種・苗カテゴリー
│   │           ├── tools.tsx        # 道具カテゴリー
│   │           └── fertilizers.tsx  # 肥料カテゴリー
│   └── profile/                    # プロフィールタブ - 拡張版
│       ├── _layout.tsx
│       ├── index.tsx               # メインプロフィール画面（クイックアクセス付き）
│       ├── settings.tsx            # 設定
│       ├── achievements.tsx        # 実績表示
│       ├── garden-map.tsx          # 🆕 ガーデンマップ（ゲーミフィケーション）
│       ├── statistics.tsx          # 🆕 詳細統計ページ
│       └── edit-profile.tsx        # 🆕 プロフィール編集
├── auth/                           # 認証フロー
│   ├── components/
│   │   ├── AuthForm.tsx
│   │   ├── AuthHeader.tsx
│   │   └── AuthStyles.ts
│   ├── login/
│   │   ├── index.tsx
│   │   └── LoginUI.tsx
│   └── register/
│       ├── index.tsx
│       └── RegisterUI.tsx
├── onboarding/                     # 初期設定・導入フロー（更新済み）
│   ├── components/
│   │   ├── OnboardingStep.tsx
│   │   ├── FeatureCard.tsx
│   │   └── ProgressDots.tsx
│   ├── _layout.tsx
│   ├── index.tsx                   # 3ステップのオンボーディング
│   ├── welcome.tsx
│   ├── features/                   # 🆕 新機能紹介
│   │   ├── plant-selection.tsx     # 植物選択
│   │   ├── ai-features.tsx         # 🆕 AI機能紹介
│   │   ├── community.tsx           # 🆕 コミュニティ紹介
│   │   └── growth-diary.tsx        # 🆕 成長日記紹介
│   └── completion.tsx
├── shared/                         # 共通リソース（拡張）
│   ├── components/
│   │   ├── tabs/                   # タブ関連コンポーネント
│   │   │   ├── PlantCard.tsx
│   │   │   ├── WeatherWidget.tsx
│   │   │   ├── ProgressIndicator.tsx
│   │   │   ├── PhotoDiaryCard.tsx  # 🆕 新コンポーネント
│   │   │   ├── SocialPostCard.tsx  # 🆕 新コンポーネント
│   │   │   ├── AIChatBubble.tsx    # 🆕 新コンポーネント
│   │   │   └── ProductCard.tsx     # 🆕 新コンポーネント
│   │   ├── ai/                     # 🆕 AI関連コンポーネント
│   │   │   ├── DiseaseScanner.tsx
│   │   │   ├── GrowthPredictor.tsx
│   │   │   ├── CareAdvisor.tsx
│   │   │   └── AIChatInterface.tsx
│   │   ├── social/                 # 🆕 SNS関連コンポーネント
│   │   │   ├── PostEditor.tsx
│   │   │   ├── CommentSection.tsx
│   │   │   ├── LikeButton.tsx
│   │   │   └── ShareButton.tsx
│   │   ├── marketplace/            # 🆕 マーケットプレイスコンポーネント
│   │   │   ├── ProductCard.tsx
│   │   │   ├── StoreCard.tsx
│   │   │   ├── RecommendationEngine.tsx
│   │   │   └── AffiliateLink.tsx
│   │   ├── buttons/
│   │   │   ├── PrimaryButton.tsx
│   │   │   ├── SecondaryButton.tsx
│   │   │   └── IconButton.tsx
│   │   ├── forms/
│   │   │   ├── InputField.tsx
│   │   │   └── SearchBar.tsx
│   │   ├── layout/
│   │   │   ├── Container.tsx
│   │   │   ├── Section.tsx
│   │   │   └── AuthContainer.tsx
│   │   └── feedback/
│   │       ├── LoadingSpinner.tsx
│   │       └── EmptyState.tsx
│   ├── hooks/                      # カスタムフック（拡張）
│   │   ├── usePlants.ts
│   │   ├── useWeather.ts
│   │   ├── useNotifications.ts
│   │   ├── useAIAssistant.ts       # 🆕 AI用フック
│   │   ├── useSocial.ts            # 🆕 SNS用フック
│   │   ├── useCamera.ts            # 🆕 カメラ操作フック
│   │   ├── useMarketplace.ts       # 🆕 マーケット用フック
│   │   └── useGrowthDiary.ts       # 🆕 成長日記フック
│   ├── services/                   # サービス層（拡張）
│   │   ├── tipsService.ts
│   │   ├── weatherService.ts       # 🆕 天気APIサービス
│   │   ├── aiService.ts            # 🆕 AIサービス
│   │   ├── socialService.ts        # 🆕 SNSサービス
│   │   ├── imageService.ts         # 🆕 画像処理サービス
│   │   ├── marketplaceService.ts   # 🆕 マーケットプレイスサービス
│   │   └── diaryService.ts         # 🆕 成長日記サービス
│   ├── contexts/                   # 状態管理（拡張）
│   │   ├── PlantsContext.tsx
│   │   ├── AuthContext.tsx
│   │   ├── SocialContext.tsx       # 🆕 SNSコンテキスト
│   │   ├── AIContext.tsx           # 🆕 AIコンテキスト
│   │   ├── MarketplaceContext.tsx  # 🆕 マーケットプレイスコンテキスト
│   │   └── DiaryContext.tsx        # 🆕 成長日記コンテキスト
│   ├── types/                      # 型定義（拡張）
│   │   ├── plant.ts
│   │   ├── user.ts
│   │   ├── app.ts
│   │   ├── tip.ts
│   │   ├── social.ts               # 🆕 SNS型定義
│   │   ├── ai.ts                   # 🆕 AI型定義
│   │   ├── camera.ts               # 🆕 カメラ型定義
│   │   ├── marketplace.ts          # 🆕 マーケット型定義
│   │   └── diary.ts                # 🆕 成長日記型定義
│   ├── utils/                      # 共通関数（拡張）
│   │   ├── dateUtils.ts
│   │   ├── plantUtils.ts
│   │   ├── validation.ts
│   │   ├── aiUtils.ts              # 🆕 AIユーティリティ
│   │   ├── imageUtils.ts           # 🆕 画像処理ユーティリティ
│   │   ├── socialUtils.ts          # 🆕 SNSユーティリティ
│   │   └── marketplaceUtils.ts     # 🆕 マーケットユーティリティ
│   └── constants/                  # 定数データ（拡張）
│       ├── app.ts
│       ├── plants.ts
│       ├── weather.ts
│       ├── social.ts               # 🆕 SNS定数
│       ├── ai.ts                   # 🆕 AI定数
│       ├── marketplace.ts          # 🆕 マーケット定数
│       └── achievements.ts         # 🆕 実績定数
├── _layout.tsx                     # ルートレイアウト
└── index.tsx                       # アプリエントリーポイント

🧭 プロジェクト構成概要（プロジェクトフォルダの説明）
フォルダ名	説明
app/(tabs)	アプリのメインタブナビゲーション（ホーム・AI・コミュニティ・植物・プロフィールの5タブ）
auth/	ログイン・登録などの認証フロー関連コンポーネント
onboarding/	初回起動時のチュートリアル・機能紹介（AI・コミュニティ・日記など）
shared/	すべてのタブで共有されるUIコンポーネント・hooks・utilsなど
shared/components/	ボタン、フォーム、SNS投稿、AIインターフェイスなど再利用可能なUI部品
shared/hooks/	データ取得や機能制御のためのカスタムフック（例：usePlants, useWeather, useAIAssistant）
shared/services/	API通信処理。天気、AI、SNS、画像処理、マーケットなどを担当
shared/contexts/	グローバル状態管理（認証・植物・SNS・AIなど）
shared/types/	TypeScript型定義。アプリ全体でデータ構造を統一
shared/utils/	共通の便利関数（バリデーション、日付、画像処理など）
shared/constants/	各機能で使う定数データ（AI設定、天気、マーケット情報など）
_layout.tsx	アプリ全体のレイアウト構造（ルート階層）
index.tsx	アプリのエントリーポイント（起動ファイル）
💡補足（チーム開発向け）

Backendチーム は shared/services/ を中心に API連携を設計。
→ 各サービスファイル（例：aiService.ts, weatherService.ts）を通じてReact Nativeと通信。

Frontendチーム は shared/components/ と app/(tabs)/ を主に担当。
→ 各タブ内でコンポーネントを呼び出し、ユーザーUIを構築。

共通管理 は contexts/ と hooks/。
→ 状態管理・データ共有を容易にし、AIやIoT機能にも対応可能。

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

## Get a fresh project

When you're ready, run:

```bash
npm run reset-project
```

This command will move the starter code to the **app-example** directory and create a blank **app** directory where you can start developing.

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

## Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.
