# AGENTS.md

## プロジェクト

ViperReader は、技術記事を2000年代後半の日本語匿名掲示板風に表示する、個人用のElectron RSSリーダーです。

## 方針

- 技術的な正確性を保ち、元記事にない事実を捏造しないでください。
- 記事取得やLLM呼び出しの前に、SQLiteキャッシュを確認してください。
- ネットワークアクセス、SQLite、スクレイピング、Gemini呼び出しはMain processで扱ってください。
- Preloadでは、型付きの狭いIPC APIだけを公開してください。RendererへNode.jsを直接公開しないでください。
- 既存のElectron、TypeScript、React、CSS構成に従ってください。依頼なしに新しいUIフレームワークを追加しないでください。
- APIキー、ローカルDB、生成物、キャッシュ、パッケージ済みアプリをコミットしないでください。
- 変更は小さく保ち、既存のレトロで情報密度の高い3ペインUIに合わせてください。
- プロンプトの意味や出力形式を変更した場合は、プロンプトハッシュも更新してください。

## 検証

コードを変更した場合は、完了前に次を実行してください。

```bash
npm test
npm run typecheck
npm run build
```

`src/main/scraper/`、`src/preload/articleFetcher.cts`、Electronのバージョンを変更した場合は、次も実行してください。画面が必要なためCIでは実行されません。

```bash
npm run test:sandbox
```
