# Configuration details

## Configuration file

You can specify AtCoderFriends settings  
in the configuration file `.at_coder_friends.yml`.  
Place it in your working directory (or higher).

## Default settings

The default settings are as follows.  
If you add new settings or change existing settings in `.at_coder_friends.yml`,  
Its contents are merged with the default settings.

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

## Configuration options

- `user`  
  AtCoder username  
  If omitted, you are prompted to enter it on the first login.

- `password`  
  AtCoder password  
  If omitted, you are prompted to enter it on the first login.

- `generators`  
  A list of class names for source code generators.

  - As a Built-in generator, `RubyBuiltin`, `CxxBuiltin`, `CBuiltin` and `AnyBuiltin`  
    are available.

  - Other generators can be used if the corresponding plugin has been installed.

  - For example, if `RubyAlt` is specified as generator name,  
    following plugin will be used:
    |                   |                                                 |
    | ----------------- | ----------------------------------------------- |
    | Gem Name          | `at_coder_friends-generator-ruby_alt`           |
    | Require Statement | `require 'at_coder_friends/generator/ruby_alt'` |
    | Main Class Name   | `AtCoderFriends::Generator::RubyAlt`            |

    [search generator in GitHub](https://github.com/search?q=at_coder_friends-generator)

  - Same generator with different settings can be specified   
    by adding suffix that starts with an underscore to the class name,  
    such as `AnyBuiltin_1` or `AnyBuiltin_JS`.

- `generator_settings`
  - _(generator name)_  
    Settings for each generator  
    Refer to the manual of each generator for details.  
    [Settings for built-in generators](https://github.com/nejiko96/at_coder_friends/wiki/Built-in-generators)

- `ext_settings`  
  Extension specific settings

  - _'ext'_  
    Target extension name

    - `submit_lang`  
      Language ID of submission language  
      [List of language IDs](https://github.com/nejiko96/at_coder_friends/wiki/Language-id-list)

    - `test_cmd`  
      Execution command for test  
      If not set, the test will run using AtCoder "Custom Test" page.

      - `default`  
        Default execution command

      - `windows`  
        Execution command for Windows(optional)

      - `macosx`  
        Execution command for MacOS(optional)

      - `linux`  
        Execution command for Linux(optional)

      - The following variables in `test_cmd` is substituted  
        with the path information of the target file  
        during execution.
        
        | Variable | Description                            |
        | -------- | ------------------------------------- |
        | {dir}    | the directory name of the file        |
        | {base}   | the file name excluding the extension |

## Examples of overwriting settings

1.  Use only Ruby generator
    ```YAML
    generators:
      - RubyBuiltin
    ```

1.  Do not use code generator
    ```YAML
    generators: ~
    ```

1.  change C++ code template
    ```YAML
    generator_settings:
      CxxBuiltin:
        template: /path/to/template
    ```

1.  Test .py with local Python
    ```YAML
    ext_settings:
      'py':
        test_cmd:
          default: 'python "{dir}/{base}.py"'
    ```

1.  Test .rb with "Custom Test" page
    ```YAML
    ext_settings:
      'rb':
        test_cmd: ~
    ```

1.  Add .raku(Raku) settings
    ```YAML
    ext_settings:
      'raku':
        submit_lang: '4043' # Raku
    ```

1.  Change submission language of .cxx to C++(Clang)
    ```YAML
    ext_settings:
      'cxx':
        submit_lang: '4004' # C++(Clang)
    ```
