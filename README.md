# PC Monitor（PCモニタリング装置）

Windows PC の CPU・メモリ・GPU・ネットワーク・ストレージ情報を USB 経由で表示する PC Monitor の購入者向けマニュアルです。

## PC 用ソフトのダウンロード

最新版の **PcMonitor.exe** は [Releases（ダウンロード）](https://github.com/downtheline0141/PC-monitoring-system/releases/latest) から取得してください。

## はじめかた

1. 本体をデータ通信対応の USB Type-C ケーブルで Windows PC に接続します。
2. Releases から取得した PcMonitor.exe を起動します。
3. ソフトが本体を自動検出し、システムトレイに常駐します。

対応 OS：Windows 10 / 11（64 bit）。CPU 温度の表示には PawnIO ドライバーと管理者権限が必要です。温度が不要であれば追加ドライバーなしで使用できます。

## よくあるトラブル

- **本体が Waiting for PC のまま**：充電専用ではない USB ケーブルを使い、ほかのシリアル通信ソフトを閉じてください。
- **CPU 温度が N/A**：PawnIO をインストールし、トレイメニューから「管理者権限で再起動」を選んでください。環境によってはセンサー取得に対応しない場合があります。
- **GPU が N/A**：GPU やセンサーが未対応の環境では表示されません。

## 設定・ログ

トレイアイコンをダブルクリックすると設定を開けます。設定は LocalAppData の PcMonitor/settings.json に保存され、診断ログは exe と同じフォルダーの pc-monitor.log に出力されます。

## ライセンス

PC 用ソフトは LibreHardwareMonitorLib（MPL 2.0）などのオープンソースソフトウェアを利用しています。各ライブラリの権利はそれぞれの作者・著作権者に帰属します。
