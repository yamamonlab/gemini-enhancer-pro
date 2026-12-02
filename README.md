# Gemini Enhancer Pro

Google Geminiのウェブインターフェース (`gemini.google.com`) を拡張し、より使いやすくするためのChrome拡張機能です。

## 機能 (Features)

1.  **ツールショートカットボタン**: よく使うGem（Deep Research, Canvas等）へのショートカットをチャット入力欄に追加。
2.  **コンテンツ幅調整**: スライダーでチャット画面の幅を自由に調整可能。
3.  **Gem検索バー**: サイドバーに検索機能を追加し、カスタムGemを素早く呼び出し可能。
    *   Google Labsバナー下に見やすい検索結果セクションを表示。
    *   画面遷移で自動的に検索クエリをクリア。

詳細な仕様は [docs/features.md](./docs/features.md) をご覧ください。

## 開発 (Development)

```bash
# 依存関係のインストール
pnpm install

# 開発ビルド (Watchモード)
pnpm dev

# 本番ビルド
pnpm build
```

## インストール (Installation)

1. `pnpm build` を実行して `dist` ディレクトリを生成します。
2. Chromeで `chrome://extensions` を開きます。
3. 「デベロッパーモード」を有効にします。
4. 「パッケージ化されていない拡張機能を読み込む」をクリックし、`dist` ディレクトリを選択します。

## 変更の提案と確認

変更は `main` に直接 push せず、目的と確認内容を記した小さな Pull Request で提案してください。リポジトリに案内された検証を実行し、実行できなかった検証も PR に明記します。GitHub Actions が利用できない場合のローカルまたはコンテナでの確認は補助証拠であり、レビューや保守者によるマージ判断を置き換えません。
