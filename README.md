# 3D Model Viewer

3DモデルとAzabudai Hillsの建物を表示できるWebアプリケーションです。

## 機能

- **3Dモデル表示**: 複数のGLBファイル（車のモデル）を選択して表示
- **環境表示**: 3DWorldアセット（GLB + PLYファイル）の表示/非表示
- **建物表示**: Azabudai Hillsの表示/非表示
- **調整機能**:
  - カメラ距離
  - 明るさ（0.1〜10）
  - 環境スケール・高さ
  - Azabudai Hillsのスケール・位置（X/Y/Z）

## 操作方法

- マウス左ドラッグ: 回転
- マウス右ドラッグ: パン
- スクロール: ズーム

## ファイル構成

```
/
├── viewer.html     # メインファイル
├── assets/
│   └── Trial/
│       ├── *.glb   # 3Dモデルファイル
│       ├── RodinCX-5/
│       └── 3DWorld/
└── README.md
```

## Web公開方法

### GitHub Pages
1. GitHubにリポジトリを作成
2. すべてのファイルをアップロード
3. Settings → Pages → Source を "Deploy from a branch" に設定
4. Branch を "main" の "/ (root)" に設定

### Netlify
1. [Netlify](https://www.netlify.com/)にアクセス
2. プロジェクトフォルダをドラッグ&ドロップ
3. 自動的にURLが生成されます

### Vercel
1. [Vercel](https://vercel.com/)でアカウント作成
2. "New Project" → フォルダをアップロード
3. デプロイ完了

## 注意事項

- GLBファイルのサイズが大きい場合、読み込みに時間がかかることがあります
- モバイルデバイスでは一部の機能が制限される場合があります