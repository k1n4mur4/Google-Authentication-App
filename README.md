# Firebase Auth Demo

Firebaseを使用したGoogle認証機能を実装したシンプルなReactアプリケーションです。

## 機能

- **Google サインイン**: Googleアカウントを使用してログインできます。
- **ユーザー情報表示**: 認証されたユーザーのプロフィール画像と表示名を表示します。
- **サインアウト**: アプリケーションから安全にログアウトできます。
- **リアルタイム状態管理**: `react-firebase-hooks` を使用して認証状態をリアクティブに管理しています。

## 使用技術

- **React**: ユーザーインターフェース構築のためのライブラリ
- **Firebase SDK**: 認証サービス (Authentication)
- **react-firebase-hooks**: FirebaseをReactで扱いやすくするためのHooksライブラリ
- **Create React App**: 開発環境の構築ツール

## 前提条件

- Node.js と npm がインストールされていること。
- Firebase プロジェクトが作成されており、**Google 認証プロバイダー**が有効になっていること。

## インストールとセットアップ

1. **リポジトリのクローン**
   ```bash
   git clone <repository-url>
   cd firebase-auth
   ```

2. **依存関係のインストール**
   ```bash
   npm install
   ```

3. **Firebaseの設定**
   ルートディレクトリに `.env` ファイルを作成し、Firebaseコンソールから取得した設定情報を以下の形式で記述してください。

   ```env
   REACT_APP_FIREBASE_API_KEY=your_api_key
   REACT_APP_FIREBASE_AUTH_DOMAIN=your_auth_domain
   REACT_APP_FIREBASE_PROJECT_ID=your_project_id
   REACT_APP_FIREBASE_STORAGE_BUCKET=your_storage_bucket
   REACT_APP_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
   REACT_APP_FIREBASE_APP_ID=your_app_id
   ```

4. **アプリケーションの起動**
   ```bash
   npm start
   ```
   ブラウザで [http://localhost:3000](http://localhost:3000) を開いて確認してください。

## 利用可能なスクリプト

プロジェクトディレクトリ内で以下のコマンドが実行可能です：

- `npm start`: 開発モードでアプリを起動します。
- `npm test`: テストランナーを起動します。
- `npm run build`: 本番環境用にアプリをビルドします。
