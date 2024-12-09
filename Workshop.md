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

### サンプルコードの追加

リポジトリを Clone する。

```ps
git clone https://github.com/ks6088ts-labs/workshop-github-fundamentals.git

cd workshop-github-fundamentals
```

不要なファイルをコミットしないように、gitignore を生成する。 [43c36c7](https://github.com/ks6088ts-labs/workshop-github-fundamentals/commit/43c36c77e1ed3be79f9b6a488f8e3212b4e0b542)

```ps
dotnet new gitignore
```

[チュートリアル: マネージド コードの単体テストを作成し、実行する](https://learn.microsoft.com/ja-jp/visualstudio/test/walkthrough-creating-and-running-unit-tests-for-managed-code?view=vs-2022) を参考に簡単なサンプルコードを追加する。

[バグを修正する](https://learn.microsoft.com/ja-jp/visualstudio/test/walkthrough-creating-and-running-unit-tests-for-managed-code?view=vs-2022#correct-the-bug) 手前の状態でコミットする。

### GitHub Actions の作成

[GitHub Actions のクイックスタート](https://docs.github.com/ja/actions/writing-workflows/quickstart) を参考にワークフローを `.github/workflows/test.yml` として作成する。

GitHub Actions の実行結果が期待通り失敗していることを確認する。
GitHub Actions 追加時点でのバージョンを [v0.0.1](https://github.com/ks6088ts-labs/workshop-github-fundamentals/tree/v0.0.1) として tag を打つ。

### Issue の作成

`v0.0.1` 時点では単体テストに失敗しているため不具合がある。

[Issue の作成](https://docs.github.com/ja/issues/tracking-your-work-with-issues/using-issues/creating-an-issue) を参考に不具合チケット ([BankAccountTests の単体テストが失敗している #1](https://github.com/ks6088ts-labs/workshop-github-fundamentals/issues/1))を切る。

[リポジトリ用に Issue テンプレートを設定する](https://docs.github.com/ja/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository) ことで不具合報告のテンプレートを作成できる。

### 不具合修正

不具合修正用のブランチを作成し、修正コミットをブランチに対して追加する。

```shell
# 不具合修正用のブランチを作成
git checkout -b bugfix/issue-1_fix-unit-test

# ローカル環境で不具合修正を入れる

# インデックスに変更を追加
git add .

# コミットメッセージを添えてコミット
git commit -m "fix Debit method implementation"

# リモートにコミットを push
git push origin bugfix/issue-1_fix-unit-test
```

### プルリクエストの作成

[pull request の作成](https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) を参考にプルリクエスト([fix Debit method implementation #2](https://github.com/ks6088ts-labs/workshop-github-fundamentals/pull/2))を作成する。

GitHub Actions のテストが成功していることを確認する。 [fix Debit method implementation #5](https://github.com/ks6088ts-labs/workshop-github-fundamentals/actions/runs/12231886688)

レビュアーの承認を受けてからマージする。

Issue を閉じる(プルリクエストに `Fixes #ISSUE_NUMBER` と記載しているとプルリクエストがマージされると自動でクローズされる)

## GitHub Pages を利用する

### 設定

[GitHub Pages サイトの公開元を設定する](https://docs.github.com/ja/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) を参考に GitHub Pages の公開設定を行う。
ここでは `gh-pages` ブランチのルートからデプロイできるように以下の設定を行う。

![スクリーンショット 2024-12-09 175529](https://github.com/user-attachments/assets/ba726283-1d9c-4744-8492-9035c9f4393b)

gh-pages ブランチを作成し、リポジトリのルートに適当な HTML ファイルを作成して追加する。

GitHub の組織名が `ks6088ts-labs`, リポジトリ名が `workshop-github-fundamentals` の場合、以下の URL で Web サイトが公開される。

https://ks6088ts-labs.github.io/workshop-github-fundamentals/

## カバレッジを計測する

カバレッジ計測処理を追加する Issue ([add code coverage report #3](https://github.com/ks6088ts-labs/workshop-github-fundamentals/issues/3)) を作成する。

カバレッジ計測処理を追加するプルリクエストを作成する。 ref.[add code coverage report #4](https://github.com/ks6088ts-labs/workshop-github-fundamentals/pull/4)

カバレッジ計測結果が出力されることを確認する。 ref. [Code Coverage](https://github.com/ks6088ts-labs/workshop-github-fundamentals/pull/4#issuecomment-2527380533)