# 環境設定の詳細

## 設定ファイル

AtCoderFriends の動作に関する設定は  
設定ファイル `.at_coder_friends.yml` に記述します。  
このファイルは作業ディレクトリ（またはその上位ディレクトリ）に配置します。

## デフォルト設定

デフォルトの設定は以下のようになっています。  
`.at_coder_friends.yml`で新しい設定項目の追加や、既存の設定項目の変更を行うと、  
その内容がデフォルト設定にマージされます。

[/config/default.yml](https://github.com/nejiko96/at_coder_friends/blob/master/config/default.yml)

```YAML
user: ~
password: ~
generators:
  - RubyBuiltin
  - CxxBuiltin
ext_settings:
  'awk': # Awk (mawk)
    submit_lang:
      - '4009'
      - '3506'
  ...
  'cxx': # C++ (GCC)
    submit_lang:
      - '4003'
      - '3003'
    test_cmd:
      default: '"{dir}/{base}"'
      windows: '"{dir}/{base}.exe"'
  ...
  'rb': # Ruby
    submit_lang:
      - '4049'
      - '3024'
    test_cmd:
      default: 'ruby "{dir}/{base}.rb"'
  ...
  'vb': # Visual Basic (Mono)
    submit_lang:
      - '4058'
      - '3028'
```

## 設定項目

- `user`  
  AtCoderのユーザ名  
  省略した場合、初回のログイン時に入力を求められます

- `password`  
  AtCoderのパスワード  
  省略した場合、初回のログイン時に入力を求められます

- `generators`  
  ソースジェネレータのクラス名（リスト形式）

  - 組込のジェネレータとして  
    `RubyBuiltin`, `CxxBuiltin`, `CBuiltin`, `AnyBuiltin` が利用できます

  - 上記以外のジェネレータが指定された場合は、  
    対応するプラグインがインストールされていれば利用できます

  - 例えば `RubyAlt` というジェネレータを指定した場合、  
    以下のプラグインが使われます:
    |              |                                                 |
    | ------------ | ----------------------------------------------- |
    | Gem名称      | `at_coder_friends-generator-ruby_alt`           |
    | require文    | `require 'at_coder_friends/generator/ruby_alt'` |
    | メインクラス | `AtCoderFriends::Generator::RubyAlt`            |

    [GitHubでジェネレータを検索](https://github.com/search?q=at_coder_friends-generator)

  - `AnyBuiltin_1`, `AnyBuiltin_JS`のように  
    クラス名にアンダースコアで始まるサフィックスを付加すると  
    同じジェネレータを設定を変えて複数指定することができます

- `generator_settings`
  - _(ジェネレータ名)_  
    ジェネレータ毎の設定  
    詳細は各ジェネレータのマニュアルを参照してください  
    [組込ジェネレータの設定](https://github.com/nejiko96/at_coder_friends/wiki/Built-in-generators)

- `ext_settings`  
  拡張子ごとの設定

  - _'ext'_  
    対象となる拡張子

    - `submit_lang`  
      提出言語の言語ID  
      [言語IDの一覧](https://github.com/nejiko96/at_coder_friends/wiki/Language-id-list)

    - `test_cmd`  
      テストで使用する実行コマンドの設定  
      未設定の場合、テストはAtCoderの「コードテスト」ページを使用して行われます

      - `default`  
        デフォルトの実行コマンド

      - `windows`  
        Windows専用実行コマンド(あれば設定)

      - `macosx`  
        MacOS専用実行コマンド(あれば設定)

      - `linux`  
        Linux専用実行コマンド(あれば設定)

      - `test_cmd` 文字列中の以下の変数には、  
        実行時に対象ファイルのパス情報が展開されます。

        | 変数   | 説明                                 |
        | ------ | ------------------------------------ |
        | {dir}  | ファイルの置かれているディレクトリ名 |
        | {base} | 拡張子を除いたファイル名             |

## 設定変更の例

1.  Rubyのジェネレータのみ使用
    ```YAML
    generators:
      - RubyBuiltin
    ```

1.  ジェネレータを使用しない
    ```YAML
    generators: ~
    ```

1.  C++の雛型を変更
    ```YAML
    generator_settings:
      CxxBuiltin:
        template: /path/to/template
    ```

1.  .pyをローカル環境のPythonでテスト
    ```YAML
    ext_settings:
      'py':
        test_cmd:
          default: 'python "{dir}/{base}.py"'
    ```

1.  .rb を「コードテスト」ページでテスト
    ```YAML
    ext_settings:
      'rb':
        test_cmd: ~
    ```

1.  .raku(Raku)の設定を追加
    ```YAML
    ext_settings:
      'raku':
        submit_lang: '4043' # Raku
    ```

1.  .cxxの提出言語をC++(Clang)に変更
    ```YAML
    ext_settings:
      'cxx':
        submit_lang: '4004' # C++(Clang)
    ```
