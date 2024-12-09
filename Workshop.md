# ワークショップ

## 環境の準備

### .NET 開発環境の構築

[Windows パッケージ マネージャー (WinGet) を使用してインストールする](https://learn.microsoft.com/ja-jp/dotnet/core/install/windows#install-with-windows-package-manager-winget) を参考に以下のコマンドを PowerShell で実行する。

```ps
winget install Microsoft.DotNet.SDK.9
winget install Microsoft.DotNet.DesktopRuntime.9
winget install Microsoft.DotNet.AspNetCore.9
```

### GitHub リポジトリの作成

[新しいリポジトリの作成](https://docs.github.com/ja/repositories/creating-and-managing-repositories/creating-a-new-repository) を参考に GitHub 上にリポジトリを作成する。
なお、GitHub CLI では以下のコマンドでリポジトリを作成できる。

```ps
gh repo create ks6088ts-labs/workshop-github-fundamentals --public
```

### Visual Studio Code 環境の構築

- [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) をインストール

## 開発

リポジトリを Clone する。

```ps
git clone https://github.com/ks6088ts-labs/workshop-github-fundamentals.git

cd workshop-github-fundamentals
```

テンプレートとなるコードを生成する。

```ps
# create gitignore file
dotnet new gitignore

# create console app
dotnet new console

# run console app
dotnet run
# > Hello, World!
```

[dotnet テストと xUnit を使用した .NET での単体テスト C#](https://learn.microsoft.com/ja-jp/dotnet/core/testing/unit-testing-with-dotnet-test) を参考に簡単なサンプルコードを追加する
