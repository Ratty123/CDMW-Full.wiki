# プロフィールと設定

[⌂ ホーム](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [☰ ドキュメント索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ja) · [🌐 言語](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>ドキュメント索引</summary>

- [プロフィールと設定](#profile_settings)
- [ウィンドウとレイアウト](#window_layout)

</details>

<a id="profile_settings"></a>

## プロフィールと設定

**プロファイル > プロファイルのエクスポート** パッケージプレフィックスの付いたルース ツリーを書き込みます。現在のプロファイルには、パス、ワークフロー ルール/プロファイル、MOD パッケージのメタデータ、現在のアーカイブ ブラウザ コントロール、外観、言語、起動時の復元、パフォーマンス、アーカイブ キャッシュ/インデックス作成設定、3D プレビュー グラフィックス コントロール、テクスチャ リプレイサ オプション、テクスチャ エディタのブラシ/ツール設定、安全性プロンプト、および保存されたウィンドウ ジオメトリが含まれます。

- アプリ プロファイルは、タブごとに個別のプロファイルではなく、アプリ全体の 1 つのスナップショットです。これには、その 1 つのプロファイル ファイル内にツールごとの設定と分離されたウィンドウ レイアウトが含まれます。
- **プロファイルのインポート** 最初にワークフロー設定を復元し、次に保存されたアプリ設定をライブ設定、テクスチャ リプレーサ、テクスチャ エディタに再ロードします
- インポートは、構成フィールドも設定スナップショットも含まないファイルを拒否し、ファイルを受け入れてセットアップをデフォルトにリセットします。設定スナップショットが空のプロファイルは、保存された設定をクリアせずにそのまま残します。
- プロファイルには、開いているアーカイブ、アクティブなドキュメント、またはタブごとのプロジェクト セッションは保存されません。
- **診断をエクスポート** には、同じプロファイル ペイロードに加えて、ログ、キャッシュの概要、チェーン分析、クラッシュ コンテキスト（利用可能な場合）、すぐに貼り付けられる問題の概要、README、ライセンス、およびサードパーティの通知が含まれます。レポートは、エクスポートして共有するまでローカルのままです。

設定の左側のリストには 5 つのページがあります: **セットアップ**, **一般**, **パス**, **パフォーマンス**、 **外観**.

- **設定 / セットアップ** ワークスペースの初期化、外部ツールの検出、アセット作成ヘルパーの状態を管理します。
- **設定 / 一般** アーカイブの自動読み込み、キャッシュ設定、最後に使用したタブの復元、クリーンアップ確認、診断コンテキスト、アーカイブ ブラウザの詳細ログ、プロファイルの直接インポートとエクスポートをまとめて管理します。起動時のアーカイブ フィルターは未指定の状態です。
- **設定 / パス** ワークフローのルート、アーカイブの場所、ゲームまたはパッケージのルート、抽出先のルートを管理します。
- **設定 / パフォーマンス** ワークロード プリセット、アーカイブ リストのバッチ処理/ネイティブ ヘルパーの使用、オプションの DDS 関連ファイルのインデックス作成、プレビュー キャッシュ、およびプレビュー パッケージのキャッシュを制御します。
- **設定 / 外観** レイアウト、共有テーマ、ペイン サイズの記憶、組み込みの 14 言語とインポートしたカスタム言語ファイル、フォント、密度、ログとプレビューの色、3D グラフィックスの既定値を制御します。 **プレビュー設定...** 既存の完全なプレビュー設定ウィンドウを開き、同じライブ コントロールと保存済みの値を再利用します。

言語エクスポートは、英語のキーと翻訳された値を含む JSON ファイルを書き込みます。キーを変更せず、値のみを編集してから、設定 / 外観からファイルをインポートしてください。

<a id="window_layout"></a>

## ウィンドウとレイアウト

設定 > 外観 > レイアウトでコンパクトまたはクラシックを選択し、再起動してください。

既定はコンパクトです。保存済みのレイアウト設定は維持されます。

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hant)
