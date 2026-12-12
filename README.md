# threejs-export-scene-to-glb-ts

## REQUIREMENTS

- [Node.js](https://nodejs.org)

## セットアップ

```shell
npm install
npm run dev          # 開発サーバ(http://localhost:5173)
npm run build        # 本番ビルド(dist/ に出力)
npm run preview      # ビルド結果をローカルで確認
```

## テスト

```shell
npm test             # 単体テスト(Vitest)
npm run test:e2e     # E2E テスト(Playwright。インストール済みの Google Chrome を使う)
```

## 使用方法

`npm run dev` で起動した開発サーバをブラウザで開く。

## GitHub Pagesで公開

main に push すると、GitHub Actions がテストを実行し、通れば自動で公開する。

https://nagata-minoru.github.io/threejs-export-scene-to-glb-ts/
