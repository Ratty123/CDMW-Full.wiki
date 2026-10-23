# MOD管理

[⌂ ホーム](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [☰ ドキュメント索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ja) · [🌐 言語](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>ドキュメント索引</summary>

- [MOD管理](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Mod のパッケージ化と出力](#mod_packaging)

</details>

<a id="mod_management"></a>

## MOD管理

開く **ユーティリティ > モッド管理** アイテムを作成するか、最初に「新しいアイテムを作成」アーカイブを読み込まずに。

- **概要** はインストール状況、不足しているアーカイブフォルダー、ショートカットを表示します。 **インストール済みMOD** はモデルプレビュー付きでCDMWのインストール一覧を表示します。 **独立アイテム** は実験的な.cditemパッケージをインストールします。
- **再パッケージ化** はMODフォルダーやZIPを対応マネージャー向けに変換し、同じページに結果を表示します。
- **MODを統合** 互換性のあるMODフォルダを別のパッケージにまとめます **ゲーム更新後の MOD を確認** 記録されたソースデータを現在のゲームと比較します
- **復旧** では再構築、再適用、新しく開始を行えます。また、元のアーカイブへの変更をオーバーレイに移す前に確認できます。
- 削除および復元には確認が必要で、既存のバックアップとロールバックワークフローを保持してください。プレビューはゲームアーカイブには書き込まれません。

<a id="mod_package_retrofit"></a>

## Retrofit/Repackage

開く **ユーティリティ > MOD管理 > 再パッケージ化** を開くと、既存のMODフォルダーやZIPを調べて対応マネージャー向けに変換できます。

- 既存のmodを開き、検出されたファイルとメタデータを確認し、目的のターゲットレイアウトを選択します。
- 再パッケージ化された結果を、出荷済みのゲームアーカイブを変更するのではなく、別の出力として書き込みます。
- インストール前に、生成されたマネージャのメタデータとフォルダ レポートを使用して結果を確認してください。

<a id="mod_packaging"></a>

## Mod のパッケージ化と出力

アプリは通常のワークフロー出力と MOD 対応パッケージ化を分離しているため、MOD マネージャーに配置する前に結果を確認できます。

- **出力ルート** はテクスチャ ワークフローの通常の DDS 結果フォルダです。
- **MOD 対応エクスポート** ワークフロー設定と完全な設定スナップショットの両方を書き込む `manifest.json` エクスポート モードが有効な場合は、オプションのマネージャー メタデータも参照してください。
- **ターゲットの Mod マネージャー**：作成元のツールが対応するプロファイルを選んでください。メッシュ、テクスチャ、新規アイテムのパッケージは、それぞれ構成と互換性の制限が異なります。生成されたフォルダー構成と記述ファイルを保持し、別の作業手順のメタデータ規則を流用しないでください。
- **テクスチャリプレイサー** 編集されたファイルとそのファイルから開始されるため、通常は 1 回限りの MOD 対応テクスチャ出力の最もクリーンなパスです。オリジナルと一致します。
- **アーカイブ ブラウザー** パッチ ワークフローは、実装されている場合はバックアップ/復元のサポートを伴う明示的な確認済みの操作です。これらは通常のブラウジングの一部ではありません。

推奨される方法: レビュー フォルダーにビルドし、比較または外部ビューアで検査し、最終的な MOD 対応バージョンをコピーまたは MOD マネージャーに指定します

### 参考文献

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant)
