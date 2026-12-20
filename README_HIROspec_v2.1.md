# HIROspec v2.0（完全統合・Firebase承認制・666色内蔵パッケージ）

株式会社HIROes（UR・公共改修／外壁改修／積算／3社連携）向け  
**1.色 〜 7.数量・出力** を単一PWAアプリで貫通するフラッグシップツール。

## v2.0 追加・強化ポイント
1. **日塗工666色マスタ標準内蔵**：アプリ起動直後から全666色（「出にくい色」警告・HEX補正済）で写真3択・役所マンセル一括変換が稼働。
2. **日塗工PDFのアプリ内直接読込**：1-1の「日塗工マスタ取込」から新しい日塗工一覧表PDFを直接選ぶだけで色番号・マンセル・RGB/HEX・出にくい色記号を自動抽出し永続保存。
3. **Firebase承認制・ユーザー別データ分離**：`firebase-config.js` にFirebase設定を入れるだけで、ID/PWログイン・新規利用申請・オーナー承認/停止/仮PWリセット・ユーザー別クラウド同期（`hirospec/userData/{userId}`）が稼働。未設定時はローカルモードで即利用可能。

## GitHub Pages 公開手順
1. GitHubリポジトリ（例：`HIROApp0617/hirospec`）へ `index.html` / `firebase-config.js` / `manifest.json` / `sw.js` / `icon-512.png` / `icon-192.png` / `apple-touch-icon.png` をアップロード。
2. `firebase-config.js` に Firebase Realtime Database の設定値を入力（初期オーナーID：`admin` / 初期PW：`hiroes2026`）。
3. iPhone Safari で公開URLを開き「共有」→「ホーム画面に追加」でアプリ化完了。
