# CodeIgniter 3.1.13 PHP8.5対応版

このリポジトリはCodeIgniter3の公式リポジトリから取得した`3.1.13`タグのソースにPHP8.5対応のコアを投入したものです。PHP8系で最初に問題となる変数の動的割り当てを解消する変更を入れています。

オリジナルのREADMEは[こちら](./readme.rst)]。

## リポジトリの構築手順

まず、公式のリポジトリをforkします。この際に`develop only`のチェックが入ったままだとタグが取り込めないので外しておいてください。

以下の手順でreleaseブランチの`3.1.13`タグを起点に`php8-compatible`ブランチを作成します。今後はこのブランチ上で改修を進めます。

```bash
git clone https://github.com/(your-account)/CodeIgniter.git
cd CodeIgniter

git switch -c php8-compatible 3.1.13
```

別途作成してあったPHP8.5対応のコアを`system`に上書きします。そして先ほど作成したブランチにコミットします。

```bash
git add system/
git commit -m "Add PHP 8.x compatibility fixes"
git push -u origin php8-compatible
```

## 利用方法

このPHP8.5対応のCodeIgniter3を利用する場合、`composer.json`を以下のように設定して`composer`を使って導入します。

```json
{
    "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/(your-account)/CodeIgniter.git"
        }
    ],
    "require": {
        "codeigniter/framework": "dev-php8-compatible"
    }
}
```

そしてコマンドラインから以下のようにcomposerを実行します。

### 初回の環境構築

```bash
composer install
```

### 全パッケージの更新

```bash
composer update
```

### 独自コアのみの更新

```bash
composer update codeigniter/framework
```

### 本番環境への導入

```bash
composer install --no-dev
```
