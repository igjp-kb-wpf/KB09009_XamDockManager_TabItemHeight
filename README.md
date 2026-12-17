# XamDockManager – TabGroupPaneのタブの高さを変更する方法

XamDockManager の TabGroupPane に並ぶタブ (`PaneTabItem`) の高さを変更するサンプルです。

詳しい解説は、KB 記事「[XamDockManager – TabGroupPaneのタブの高さを変更する方法](https://kb.jp.infragistics.com/?p=9009)」を参照してください。

`PaneTabItem` の高さは XamDockManager のプロパティからは設定できないため、`XamDockManager.Resources` に `PaneTabItem` を対象にした `Style` を追加し、Setter で `Height` を設定しています。

## ポイント

- [MainWindow.xaml](KB9009_SampleApp1/MainWindow.xaml): `XamDockManager.Resources` の `PaneTabItem` 用 `Style` で、`Height` を 60 に設定しています。

## 実行方法

Visual Studio でソリューション `KB9009_SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは net6.0-windows で、NuGet パッケージ `Infragistics.WPF.DockManager` 22.1.71 を使います。パッケージの復元には、Infragistics の NuGet フィードが必要です。
作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
