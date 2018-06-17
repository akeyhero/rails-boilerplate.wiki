# やっつけチュートリアル 第一章: Rails new

まず、 GitHub で shuffle_lunch リポジトリを作りました: https://github.com/new

このとき、 LICENSE を MIT として生成しました。 (GitHub ではそのコードを他人が流用していいかどうかを LICENSE として明確に宣言しておくことを推奨しているので、それに倣います。 MIT ライセンスは、著作権表示さえすれば自由に改造・再頒布してもいいという、かなり緩いライセンスです。)

リポジトリの clone 用 URL を取得し、 `git clone` 〜 `bundle init` を実行しました。

```bash
$ git clone https://github.com/akeyhero/shuffle_lunch.git
$ cd shuffle_lunch
$ bundle init
```

`Gemfile` から `gem 'rails'` のコメントを解除し、

```bash
$ bundle install --path=vendor/bundle --without=production --jobs=4
$ bundle exec rails new . --database=postgresql --skip-coffee --skip-turbolinks --skip-bundle --skip-test-unit
```

を実行しました。

生成された `Gemfile` を開き、テスト用に RSpec 、 View 開発用に Slim、 Webpacker の gem を加えて、インストールしました。 (※ Webpacker はこの時点では必要ありませんが、一応入れています。)
また、見た目を整えるために、 Sementic UI を導入しました。

```diff
 group :development, :test do
   # Call 'byebug' anywhere in the code to stop execution and get a debugger console
   gem 'byebug', platforms: [:mri, :mingw, :x64_mingw]
+  gem 'rspec-rails'
 end
```

```diff
 # Bundle edge Rails instead: gem 'rails', github: 'rails/rails'
 gem 'rails', '~> 5.2.0'
 # Use postgresql as the database for Active Record
 gem 'pg', '>= 0.18', '< 2.0'
 # Use Puma as the app server
 gem 'puma', '~> 3.11'
+# Use Slim for the template engine
+gem 'slim-rails'
 # Use SCSS for stylesheets
 gem 'sass-rails', '~> 5.0'
 # Use Uglifier as compressor for JavaScript assets
 gem 'uglifier', '>= 1.3.0'
+# Transpile app-like JavaScript. Read more: https://github.com/rails/webpacker
+gem 'webpacker'
```

```diff
 # Reduces boot times through caching; required in config/boot.rb
 gem 'bootsnap', '>= 1.1.0', require: false

+# CSS Framework
+gem 'semantic-ui-sass'
```

```bash
$ bundle install
```

```bash
$ bundle exec rails generate rspec:install
```

生成された `.rspec` ファイルに以下の設定を加え、テストの出力を見やすくしました。

```diff
 --require spec_helper
+--color
+--format documentation
```

Webpacker, Vue.js を導入する場合、ここで以下の作業も必要です。

```bash
$ bundle exec rails webpacker:install
$ bundle exec rails webpacker:install:vue
```

`vendor` ディレクトリ以下は Git に登録したくない (`vendor` 以下は OS によって異なる内容になるので、チーム開発していると動かなくなる) ので、 `.gitignore` に追記しておきます。

```diff
-# Ignore bundler config.
+# Ignore bundler files.
+/vendor
 /.bundle
```

CSS の代わりに Sass 使うように設定しておきます。また、Rails の初期設定では helper の読み込みに関する挙動が[バグレベル](http://d.hatena.ne.jp/komiyak/20130818/1376843076)なので、これを抑制しておきます。 `config/application.rb` に以下の内容を追記します。

```diff
     # Settings in config/environments/* take precedence over those specified here.
     # Application configuration can go into files in config/initializers
     # -- all .rb files in that directory are automatically loaded after loading
     # the framework and any gems in your application.
+
+    config.sass.preferred_syntax = :sass
+
+    config.action_controller.include_all_helpers = false
   end
 end
```

Vagrant 環境の場合、以下の設定を `config/environments/development.rb` に追加します。

```diff
   config.file_watcher = ActiveSupport::EventedFileUpdateChecker
+
+  # For Vagrant environments
+  config.web_console.whitelisted_ips = '10.0.2.0/24'
 end
```

ここまでの作業を Git にコミットし、 GitHub にプッシュしました。

```bash
$ git add .
$ git commit -m 'Rails new'
$ git push
```

[このコミットを見る](https://github.com/akeyhero/shuffle_lunch/commit/589b695491e73d4cad7b9bbf61ddaea86f58d098)