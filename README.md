# 🎣 Fishing Trip Memory

釣行記録アプリ - 釣果、潮汐、天気を自動で記録できるPWA（Progressive Web App）

## ✨ 機能

- **釣行記録**: 開始時刻、終了時刻、位置情報を自動記録
- **釣果管理**: 釣った魚の種類、サイズ、体重、釣法を記録
- **自動データ取得**:
  - 🌦️ 天気情報（OpenWeatherMap API）
  - 🌊 潮汐情報（JHA 潮汐データベース）
  - 💧 水温（MIRC 提供）
- **潮汐画像**: 釣行時間帯の潮汐グラフを自動取得
- **オフライン対応**: Service Worker でオフライン時も利用可能
- **データ永続化**: LocalStorage + IndexedDB でデータ保護
- **PWA対応**: ホーム画面にインストール可能

## 保存と復元

- 釣行の保存は、スプレッドシートと R2 の両方への保存成功を確認します。API Worker に `TRIP_RAW_BUCKET` の設定が必要です。対応する最新版を **GAS、Worker、フロントエンドの順**にデプロイしてください。
- 釣果写真は Worker 経由で GAS に送信して Google Drive に保存します。写真のアップロード自体には釣行IDや R2 は必要ありません。
- 一覧は10件単位で取得し、最後のページは残りの件数を表示します。ページの取得や釣行詳細の確認に失敗した場合、そのページは表示しません。
- 再起動時、保存された釣行・釣行編集画面・入力途中の釣果は復元するか確認します。釣果入力は、先に対応する釣行または編集状態を復元してください。復元しなかったデータも端末内に残り、次回起動時に再度選択できます。釣果入力と選択した写真の復元には IndexedDB が必要です。ブラウザのサイトデータを削除すると復元できません。
- localStorage の釣行データを読み込めない場合は、IndexedDB 内の控えを釣行ID・更新日時・釣果件数とともに個別に確認します。保存済みの古い控えも表示されるため、内容を確認してから復元してください。
- 通信エラー時の送信待ちは IndexedDB と localStorage の両方を確認し、保存成功を確認した記録だけをそれぞれ削除します。
- 送信待ちには潮汐キャッシュも保持します。古い送信待ちが新しい保存内容を上書きしないように確認し、安全に照合できない場合は送信待ちを残してエラーを表示します。
- 送信待ちの照合には GAS の保存履歴を使用します。履歴の期限は7日間で、それ以前でも保存障害や旧形式の履歴などで照合できない場合は自動再送できません。同じ保存要求IDで内容が異なる場合も上書きしません。スプレッドシートだけに保存されている場合もあるため、サイトデータを消さずに保存先の内容を確認してください。
- 潮汐キャッシュは通常保存・編集保存の成功時に初期化します。送信待ちの場合は失敗中は保持し、再送成功後、メモリ内のキャッシュと、保存要求・更新時刻が一致する端末内の記録のキャッシュを初期化します。古い形式の送信待ちは照合に必要な情報がなく、端末内の古いキャッシュが残ることがあります。
- 釣果の潮汐は日時と釣果地点に対応するデータを使用します。地点を確認できない旧形式のキャッシュは再取得します。
- 釣行編集・終了前確認や手動釣行の日時変更を確定すると、開始日時は天気・潮汐・水温、終了日時は天気を再取得します。取得できない場合は変更前の日時とデータに戻します。手動釣行の日時変更には地点が必要です。新規入力時の最初の日時は登録操作時に取得し、終了前確認の変更はアップロード時に反映されます。
- 手動釣果は写真なしでも登録でき、日時と位置が必要です。過去釣行の編集画面から追加する釣果も日時が必須で、サイズ・重量に負数は指定できません。
- 釣果の写真を選択すると、取得できた EXIF 撮影日時を入力欄に反映します。その後に変更した日時は保存時に優先します。
- GPS自動ログの送信失敗時は端末内に保持し、再送結果を表示します。読み出しキーは `gps-tracks/釣行ID/ファイル名` のままです。Worker の `GPS_TRACKS_PREFIX` を変更している場合、キーが一致しないため自動ログは送信失敗として保持されます。
- 指定時刻の天気は過去天気 API を使用します。API の利用条件や取得可能な期間は OpenWeatherMap の契約に依存します。

保存・再送のローカル検証は、Node.js 18 以降で `node tests\save-retry.test.cjs` を実行します。外部サービスには接続しません。

画面操作の隔離検証は、Windows の Chrome と Node.js 22 以降で `node tests\user-flow.test.cjs` を実行します。別の一時ブラウザープロファイルを使用し、外部通信は遮断します。Chrome が標準の場所にない場合は、PowerShell で `$env:CHROME_PATH = 'Chromeの実行ファイルのパス'` を設定してください。

## 🚀 クイックスタート

### 1. アイコンの準備

提供されたアイコン画像をリサイズ：

```bash
python resize_icons.py icon-512.png
```

生成されるファイル：
- `icon-192.png`
- `icon-512.png`
- `icon-maskable-192.png`
- `icon-maskable-512.png`

### 2. ローカル実行

```bash
# Web サーバー起動
python -m http.server 8000

# ブラウザでアクセス
http://localhost:8000/fishing\ trip\ memory.html
```

### 3. iPhone にインストール

1. Safari で上記 URL にアクセス
2. **共有** → **ホーム画面に追加**
3. **追加** をタップ

### 4. Android にインストール

1. Chrome で上記 URL にアクセス
2. **メニュー** → **アプリをインストール**
3. **インストール** をタップ

## 📁 ファイル構成

```
fishing-trip-memory/
├── fishing trip memory.html       # メインアプリケーション
├── manifest.json                  # PWA マニフェスト
├── sw.js                          # Service Worker
├── GAS_dopost                     # Google Apps Script（バックエンド）
├── icon-192.png                   # アイコン（192x192）
├── icon-512.png                   # アイコン（512x512）
├── icon-maskable-192.png          # 適応アイコン（192x192）
├── icon-maskable-512.png          # 適応アイコン（512x512）
├── resize_icons.py                # アイコンリサイザー
├── README.md                      # このファイル
├── docs/
│   ├── SETUP.md                   # 詳細セットアップガイド
│   ├── START_HERE.md              # クイックスタート
│   ├── README_ICONS.md            # アイコンガイド
│   ├── GITHUB_PUSH.md             # GitHub プッシュガイド
│   └── QUICK_SETUP.md             # クイック実行ガイド
└── .gitignore                     # Git 除外ファイル設定
```

## 🛠️ 技術スタック

### フロントエンド
- **フレームワーク**: Vanilla JavaScript (PWA)
- **UI**: Tailwind CSS
- **ストレージ**: LocalStorage + IndexedDB
- **Service Worker**: キャッシュ管理、オフライン対応

### バックエンド
- **Google Apps Script** (GAS): サーバーサイド処理
- **Google Sheets**: データ永続化
- **Google Drive**: 画像ストレージ

### 外部API
- **OpenWeatherMap**: 天気情報
- **JHA**: 潮汐データ
- **MIRC**: 水温・潮汐画像

## 🔧 セットアップ詳細

### 必要な環境
- **ブラウザ**: iOS Safari 11.3+, Chrome (Android), Edge
- **Python**: 3.7以上（ローカル実行時）
- **git**: ソースコード管理用

### インストール手順

```bash
# 1. リポジトリをクローン
git clone https://github.com/your-username/fishing-trip-memory.git
cd fishing-trip-memory

# 2. アイコンを生成
python resize_icons.py icon-512.png

# 3. Web サーバーで実行
python -m http.server 8000
```

### Google Apps Script の設定

1. [Google Apps Script](https://script.google.com) でプロジェクト作成
2. `GAS_dopost` をコピーペースト
3. 必要な設定を環境に合わせて変更
4. Web Apps としてデプロイ
5. **GAS デプロイ ID を `.env.local` に設定** ⚠️

### 環境変数の設定 ⚠️ **セキュリティ重要**

`.env.local` ファイルをアプリケーション直下に作成し、以下の項目を設定してください。

**このファイルは `.gitignore` に登録されており、Git にコミットされません。**

```env
# Google Apps Script Deployment
UPLOAD_ENDPOINT=https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/usercoderun

# Cloudflare Workers URLs (public endpoints のため、レート制限推奨)
WORKER_PROXY_URL=https://your-worker.workers.dev
TIDE_PROXY_URL=https://your-tide-worker.workers.dev
WATER_WORKER_URL=https://your-water-worker.workers.dev

# Cloudinary Configuration
CLOUDINARY_UPLOAD_PRESET=your_preset_name
CLOUDINARY_CLOUD_NAME=your_cloud_name

# RapidAPI (for weather/tide/water temp services)
RAPIDAPI_KEY=your_rapidapi_key_here
```

#### 設定項目の詳細

| 項目 | 説明 | 取得方法 |
|------|------|--------|
| `UPLOAD_ENDPOINT` | GAS Web Apps デプロイ URL | GAS 側で「デプロイ」から取得。**秘密鍵として管理** ⚠️ |
| `WORKER_PROXY_URL` | 天気 API プロキシ | Cloudflare Workers でデプロイ、Referer チェック推奨 |
| `TIDE_PROXY_URL` | 潮汐情報プロキシ | Cloudflare Workers でデプロイ |
| `WATER_WORKER_URL` | 水温 API プロキシ | Cloudflare Workers でデプロイ |
| `CLOUDINARY_UPLOAD_PRESET` | Cloudinary **署名付き** アップロード設定 | Cloudinary ダッシュボード（署名付き preset） |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary クラウド名 | Cloudinary ダッシュボードで確認 |
| `CLOUDINARY_API_KEY` | Cloudinary パブリック API キー | Cloudinary ダッシュボードで確認（署名生成用） |
| `RAPIDAPI_KEY` | RapidAPI 認証キー | RapidAPI でサインアップして取得 |

#### セキュリティのポイント

1. **`.env.local` を Git にコミットしない**
   - `.gitignore` に既に登録されています
   - ローカルのみで使用してください

2. **Worker URLs の保護（Cloudflare Workers の設定）**
   - WORKER_PROXY_URL, TIDE_PROXY_URL, WATER_WORKER_URL は **public endpoint** です
   - 誰でもリクエストを送信できるため、以下の対策を実装してください：
     - **Referer/Origin チェック**: リクエストの Origin が許可リストに含まれるか確認
     - **レート制限**: 同一 IP からの 1分間のリクエスト数を制限（例：60 回/分）
     - **リクエストヘッダ認証**（オプション）: カスタムトークンの検証
   
   **参考: Cloudflare Workers でのレート制限実装例**
   ```javascript
   const RATE_LIMIT = 60; // 1分間あたりの最大リクエスト数
   const ALLOWED_ORIGINS = ['https://yourdomain.com'];
   
   export default {
     async fetch(request) {
       const origin = request.headers.get('origin');
       if (!ALLOWED_ORIGINS.includes(origin)) {
         return new Response('Forbidden', { status: 403 });
       }
       
       const clientIp = request.headers.get('cf-connecting-ip');
       const key = `rate:${clientIp}`;
       const count = (await CACHE.get(key)) || 0;
       
       if (count >= RATE_LIMIT) {
         return new Response('Too Many Requests', { status: 429 });
       }
       
       await CACHE.set(key, count + 1, { expirationTtl: 60 });
       // ... 以降の処理
     }
   };
   ```

3. **CLOUDINARY_UPLOAD_PRESET は署名付きアップロード推奨**
   - 現在の設定: `unsigned` preset（誰でもアップロード可能 → abuse 対象）
   - 改善案: **署名付きアップロード**を使用して、署名の有効性を検証
   - セットアップ:
     1. Cloudinary ダッシュボードで署名付きアップロード設定
     2. GAS/バックエンド で署名を生成
     3. フロント側はその署名を使ってアップロード

4. **RAPIDAPI_KEY を秘密にする**
   - API キーが公開されると、他者があなたの quota を消費
   - `.env.local` に安全に保管
   - 本番環境ではバックエンド（GAS）側で管理推奨

### Cloudinary のセットアップ手順

**署名付きアップロード**への移行ガイド：

#### 1. Cloudinary ダッシュボードでの設定
- Cloudinary コンソール → Settings → Upload
  - **Unsigned uploads**: OFF に設定（デフォルト）
  - Allowed upload extensions: 許可する拡張子を指定（例：`jpg, jpeg, png, gif`）
  - Auto-tagging: 不要であればOFF

#### 2. GAS バックエンド側での署名生成

```javascript
// Google Apps Script (GAS_sample 参照)
function generateCloudinarySignature(timestamp) {
  const API_SECRET = PropertiesService.getScriptProperties().getProperty("CLOUDINARY_API_SECRET");
  const stringToSign = `timestamp=${timestamp}${API_SECRET}`;
  const signature = Utilities.computeDigest(Utilities.DigestAlgorithm.SHA_1, stringToSign);
  return Utilities.base64Encode(signature);
}

// フロントから署名リクエスト → GAS で生成 → フロントで使用
```

#### 3. フロント側での署名付きアップロード

```javascript
// .env.local に以下を設定
// CLOUDINARY_CLOUD_NAME=your_cloud_name
// CLOUDINARY_UPLOAD_PRESET=your_signed_preset_name (署名付き preset)
// CLOUDINARY_API_KEY=your_public_api_key (public key のみ)

// 署名付きアップロード関数
async function uploadToCloudinaryWithSignature(file) {
  const timestamp = Math.floor(Date.now() / 1000);
  
  // GAS から署名を取得
  const signatureRes = await fetch(CONFIG.API.UPLOAD_ENDPOINT, {
    method: 'POST',
    payload: JSON.stringify({ action: 'getCloudinarySignature', timestamp })
  });
  const { signature } = await signatureRes.json();
  
  // Cloudinary へ署名付きでアップロード
  const formData = new FormData();
  formData.append('file', file);
  formData.append('upload_preset', CONFIG.API.CLOUDINARY_UPLOAD_PRESET);
  formData.append('timestamp', timestamp);
  formData.append('signature', signature);
  formData.append('api_key', CONFIG.API.CLOUDINARY_API_KEY);
  
  const uploadUrl = `https://api.cloudinary.com/v1_1/${CONFIG.API.CLOUDINARY_CLOUD_NAME}/image/upload`;
  const res = await fetch(uploadUrl, { method: 'POST', body: formData });
  return await res.json();
}
```

#### 4. 環境変数への追加項目
`.env.local` に以下を追加：
```env
# Cloudinary 署名付きアップロード用
CLOUDINARY_API_KEY=your_public_api_key
CLOUDINARY_API_SECRET=your_api_secret (GAS のみ)
```

**セキュリティ上の注意:**
- ⚠️ `CLOUDINARY_API_SECRET` は **フロント側に露出してはいけません**（GAS のみで使用）
- 署名生成はバックエンド（GAS）で必ず実施

### Cloudflare Workers のセットアップ手順

`WORKER_PROXY_URL`, `TIDE_PROXY_URL`, `WATER_WORKER_URL` を使用する場合、各 Workers に以下を実装してください：

#### 1. Referer/Origin チェック
```javascript
// Cloudflare Worker の最初に追加
const ALLOWED_ORIGINS = ['https://yourdomain.com'];

export default {
  async fetch(request, env, ctx) {
    const origin = request.headers.get('origin');
    if (!origin || !ALLOWED_ORIGINS.includes(origin)) {
      return new Response('Forbidden', { status: 403 });
    }
    // 以降の処理...
  }
};
```

#### 2. レート制限（Durable Objects またはメモリキャッシュを使用）
```javascript
// 同一 IP からのリクエスト数を制限
const RATE_LIMIT_PER_MINUTE = 60;
const rateLimitStore = new Map(); // 本来は Durable Objects を使用推奨

export default {
  async fetch(request) {
    const clientIp = request.headers.get('cf-connecting-ip');
    const now = Date.now();
    const key = clientIp;
    
    const data = rateLimitStore.get(key) || { count: 0, resetTime: now + 60000 };
    
    if (now > data.resetTime) {
      data.count = 0;
      data.resetTime = now + 60000;
    }
    
    data.count++;
    if (data.count > RATE_LIMIT_PER_MINUTE) {
      return new Response('Too Many Requests', { status: 429 });
    }
    
    rateLimitStore.set(key, data);
    // 以降の処理...
  }
};
```

詳細は [Cloudflare Workers Documentation](https://developers.cloudflare.com/workers/) を参照してください。

## 📱 PWA 機能


### インストール
- ✅ iPhone: Safari → 共有 → ホーム画面に追加
- ✅ Android: Chrome → メニュー → アプリをインストール

### オフライン対応
- キャッシュ: Service Worker がアセット（HTML, CSS, JS）をキャッシュ
- データ: IndexedDB がドラフトデータを保存
- 同期: 接続復帰時に自動的にサーバーと同期

### ストレージ
- **LocalStorage**: 同期的なドラフト保存
- **IndexedDB**: 非同期バックアップ、より大容量

## 🎨 UI デザイン

### カラースキーム
- **背景**: Slate 950 (#0f172a)
- **釣行**: Amber
- **釣果**: Sky
- **アクセント**: Cyan

### レイアウト
1. **ホーム画面**: 釣行開始、手動で釣行記録を追加
2. **記録画面**: 釣行データ、天気、潮汐の入力
3. **確認画面**: 過去の釣行履歴

## 📊 データフロー

```
┌─────────────────────────────────────────────┐
│         Fishing Trip Memory App             │
├─────────────────────────────────────────────┤
│  LocalStorage ←→ IndexedDB (オフライン)     │
│         ↓ (ネットワーク時)                  │
│  GAS エンドポイント (Node.js / Node.ts)     │
│         ↓                                    │
│  Google Sheets (データベース)                │
│  Google Drive (画像ストレージ)               │
└─────────────────────────────────────────────┘

外部API連携
├─ OpenWeatherMap (天気)
├─ JHA (潮汐データ)
└─ MIRC (水温、潮汐画像)
```

## 🐛 トラブルシューティング

### アイコンが表示されない
1. アイコンファイルが正しく配置されているか確認
2. manifest.json で相対パス `./` を使用しているか確認
3. ブラウザキャッシュをクリア

詳細は `docs/README_ICONS.md` を参照。

### Service Worker が登録されない
1. HTTPS または localhost で実行しているか確認
2. manifest.json が正しく読み込まれているか確認（DevTools → Application）
3. Service Worker エラーをコンソールで確認

### オフラインで動作しない
1. Service Worker が登録されているか確認
2. IndexedDB にデータがあるか確認
3. 初回起動時は接続状態で実行

## 📚 ドキュメント

| ドキュメント | 説明 |
|------------|------|
| `docs/START_HERE.md` | 最速セットアップ（3ステップ） |
| `docs/SETUP.md` | 詳細セットアップガイド |
| `docs/README_ICONS.md` | アイコン仕様と生成方法 |
| `docs/QUICK_SETUP.md` | クイック実行ガイド |
| `docs/GITHUB_PUSH.md` | GitHub プッシュガイド |

## 🤝 開発・貢献

### ローカル開発

```bash
# リポジトリをクローン
git clone https://github.com/your-username/fishing-trip-memory.git
cd fishing-trip-memory

# Web サーバー起動
python -m http.server 8000

# http://localhost:8000 でアクセス
```

### コードスタイル
- Vanilla JavaScript（フレームワークなし）
- Tailwind CSS for UI
- コメント: 日本語

### 修正ルール
- コードの修正は必要箇所のみ
- 修正箇所以外の変更を禁止（コメント等含む）
- 修正指示は元のコードを正確に引用

## 📄 ライセンス

MIT License - 詳細は LICENSE ファイルを参照

## 👤 作成者

Created with ❤️ for fishing enthusiasts

## 🙏 謝辞

- [Tailwind CSS](https://tailwindcss.com/) - UI フレームワーク
- [Google Apps Script](https://script.google.com) - バックエンド
- [OpenWeatherMap](https://openweathermap.org/) - 天気API
- [JHA](https://www.jha.or.jp/) - 潮汐データ

---

**最終更新**: 2025年11月14日

**対応環境**:
- iOS 11.3+
- Android 5.0+
- デスクトップブラウザ (Chrome, Safari, Edge)

💡 **質問・バグ報告**: Issues タブからお願いします
