# トラブルシューティングと制限事項

[⌂ ホーム](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [☰ ドキュメント索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ja) · [🌐 言語](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="troubleshooting"></a>

- **ネイティブ DDS ヘルパーが欠落しています**: 明示的なネイティブ バックエンドによる DDS プレビューとリビルドの停止エラー。次のことを確認してください。 `cd-texture-dx.exe` アプリの横にパッケージ化されました。
- **NCNN モデルがありません**: 直接 NCNN には有効な実行可能ファイルとマッチングが必要です。 `.param` / `.bin` モデル。
- **一致する PNG 出力はありません**: 選択したバックエンドが使用可能な PNG 出力を生成しない場合、DDS 再構築では変換するものが何もありません。
- **間違った ChaiNNer パス**: ハードコードされたチェーン パスにより、チェーンが間違ったディレクトリから読み書きされる可能性があります。
- **明るさやディテールのドリフト**: 出力を慎重に比較し、別のモデルをテストするか、直接 NCNN 事後修正を変更する。
- **アーカイブ プレビューの制限**: 通常とは異なる DDS レイアウトや非常に大規模なアーカイブ スキャンは、依然としてベストエフォートのケースです。
- **技術的テクスチャ**: 法線、マスク、パック チャネル、ベクトル、およびその他の精度に敏感なマップについては、保持優先の処理がより安全なデフォルトです。

## Report a Problem

Report a Problem はサイドバーの サポートしてください の下と ヘルプ にあります。導入済みバージョン、正確な操作、再現手順、期待した結果と実際の結果、関連するゲームや管理ツールの設定を記載してください。送信前に診断用の下書きとスクリーンショットを作成して確認します。報告は別の非公開受信箱に届くため、証拠へのリンクも非公開で扱ってください。

### 参考文献

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hant)
