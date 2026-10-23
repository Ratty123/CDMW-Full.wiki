# Crimson Desert Mod Workbench · ドキュメント

[⌂ ホーム](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [☰ ドキュメント索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ja) · [🌐 言語](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ ダウンロード](https://github.com/Ratty123/CDMW-Full/releases) · [ソース](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## はじめに

[初回実行チェックリスト](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-ja) · [新規アイテムを作成](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja) · [メッシュ エディタ](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja)

<a id="overview"></a>

## 概要

| エリア | ツール |
| --- | --- |
| 資産 | [新規アイテムを作成](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja#new_item_studio), [アーカイブ ブラウザー](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ja#archive_browser), [モデルライブラリ](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-ja#model_library)、 [アイコンクリエーター](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-ja#icon_creator) |
| 作成 | [メッシュ エディタ](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja#mesh_editor), [配置 & アニメーション](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-ja#placement_studio)、 [テクスチャ](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ja#workflow_overview) |
| ユーティリティ | [MOD管理](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja#mod_management) （以下を含む [再パッケージ化](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja#mod_package_retrofit)), [フォーマット エクスプローラー](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-ja#format_explorer), [翻訳](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-ja#translation_studio), [研究](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-ja#research)、 [テキスト検索](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-ja#text_search) |

初回実行時は、 [初回実行チェックリスト](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-ja#first_run_checklist). コンパクトワークスペースが初回起動時のレイアウトです。保存済みのコンパクトまたはクラシックの選択が優先されます。

> [!NOTE]
> ドキュメントは記述対象のソースビルドに対応しています。公開版と開発版は異なる場合があります。操作や出力の選択肢が導入済みバージョンと違うときは、リリースノートを確認してください。

<a id="safety"></a>

## 安全モデル

多くの DDS ファイルは通常の画像ではなくデータ テクスチャであるため、このアプリは保守的です。鈍い、平坦、ノイズが多い、またはチャネルが詰まっているように見えるテクスチャには、法線、マスク、ベクトル、高さ、またはマテリアル応答データが含まれている可能性があります。

- **テクスチャポリシー** 自動ルールは、危険な技術マップを一般的な可視 PNG/アップスケール処理から遠ざけようとします。
- **プランナー プロフィール** と **プランナー パス** ファイル ファミリがわかっている場合にこれらの前提を変更するための高度なコントロールです。
- **プレビューポリシー** はファイルごとのプリフライト ビューです。大規模な実行の前に使用してください。
- **ドライラン** 小さなフォルダー フィルターは、完全な出力パスをコミットせずに計画を検証する場合に役立ちます。
- アーカイブ パッチには明示的なアクションが必要で、サポートされている場合はバックアップを使用します。抽出とプレビューは読み取り専用です。

ファイルが何であるかわからない場合は、事前にリサーチでファイルを分類または検査してください。アグレッシブなワークフロー プロファイルを割り当てます。

## ドキュメント索引

- [初回実行チェックリスト](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-ja)
- [ドキュメント索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ja)
- [アーカイブ ブラウザー](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ja)
- [新規アイテムを作成](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja)
- [メッシュ エディタ](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja)
- [テクスチャ](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ja)
- [配置 & アニメーション](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-ja)
- [モデルライブラリ](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-ja)
- [アイコンクリエーター](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-ja)
- [MOD管理](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja)
- [独立アイテム](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages-ja)
- [翻訳 / テキスト検索](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-ja)
- [フォーマット エクスプローラー / 研究](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-ja)
- [プロフィールと設定](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ja)
- [トラブルシューティングと制限事項](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ja)
- [よくある質問](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ja)
- [開発への参加](https://github.com/Ratty123/CDMW-Full/wiki/Contributing-ja)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
