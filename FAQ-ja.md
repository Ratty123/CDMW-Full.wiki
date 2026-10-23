# よくある質問

[⌂ ホーム](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [☰ ドキュメント索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ja) · [🌐 言語](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="faq"></a>

**DDS コンバータをインストールする必要がありますか?** いいえ。 CDMW バンドル **cd-texture-dx.exe** すべての DDS プレビューと再構築ワークフローにそれを使用します。

**すべてのテクスチャをアップスケールする必要がありますか?** いいえ。可視カラー、UI、または発光テクスチャから始めます。法線、パックされたマスク、ベクトル、高さマップ、ディスプレイスメント マップは、通常、ファミリがわかっていない限り、保持を優先する必要があります。

**テクスチャ リプレイサーをいつ使用する必要がありますか?** 1 回限りの編集済み PNG/DDS の置き換えに使用します。ルース DDS ツリーのバッチ リビルドまたはバッチ アップスケールには、テクスチャ ワークフローを使用します。

**最も安全な最初のバックエンドは何ですか?** 使用する **無効** 最初にパスと DDS 再構築の動作を証明します。次に、 **Real-ESRGAN NCNN** か、既知の適切な **chaiNNer** 小さなサブセット上のチェーン。

**出力の明るさや詳細が変化したのはなぜですか?** アップスケール モデルと補正モードでは、輝度、コントラスト、アルファ、またはディテールが変化する可能性があります。オリジナルと比較するか、別のモデルをテストするか、積極的な設定を減らすか、表示されているテクスチャのソース マッチ補正を試してください。

**アプリのパッチを直接アーカイブできますか?** サポートされているワークフローのみ。通常の参照、プレビュー、抽出は読み取り専用です。パッチ操作には明示的な確認が必要で、実装されている場合はバックアップ/復元サポートを使用します。

**設定はどこに保存されますか?** 設定ファイルとキャッシュは、実行可能ファイルまたはローカル ソース チェックアウトの横に保存されます。参照 [設定、ファイル、依存関係](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ja#profile_settings).

**検索でトピックが見つからないのはなぜですか?** 機能名、タブ名、ファイル タイプ、フィールド ラベル、または次のような症状を試してください。 `ネイティブ DDS`, `明るさ`, `普通の`, `アーカイブ`, `プロフィール`、または `mod 対応`.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/FAQ) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hant)
