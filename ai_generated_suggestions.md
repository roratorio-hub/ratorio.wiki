# AIラトリオ

## 概要
- AIモデルを使って推奨装備を提案する機能です。
- AIモデルは利用者のブラウザキャッシュにダウンロードされるので外部サービスにデータは送信されません。
- ブラウザ上でAIモデルを動かすためマシンパワーが必要です。動作しない場合は軽量モデルを選択してください。

## ブラウザ設定

本日実装されたAIラトリオをご利用いただくためにブラウザに以下の設定をしてください。
- Chrome系（Chrome、Edge）**推奨**
  - アドレスバーに（chrome://flags/#enable-webgpu-developer-features）を入力
  - 「WebGPU Developer Features」または「WebXR/WebGPU Binding」を Enabled に変更
- Firefox系
  - デフォルトの状態で動作するはずですが動かなければ
  - アドレスバーに（about:config）を入力
  - 「dom.webgpu.enabled」が false なら true に変更

## 利用の流れ

<img src="https://github.com/user-attachments/assets/9932cc07-25e2-4f6e-b417-3c676ee5de3f" />

---

<img src="https://github.com/user-attachments/assets/baf6aaba-bc29-4360-810a-d833bb6ef96d" />

---

<img src="https://github.com/user-attachments/assets/eb58f4a0-766a-4573-9246-ac559644c40b" />
