# Built-in generators

## Settings for built-in generators

### RubyBuiltin
| Setting  | Description    | Default |
| -------- | -------------- | ------- |
| file_ext | File extension | rb      |
| template<br>(formerly default_template) | Code template file path | [@/ruby_builtin.rb.erb](https://github.com/nejiko96/at_coder_friends/blob/master/templates/ruby_builtin.rb.erb) |
| fragments | Code fragments file path | [@/ruby_builtin_fragments.yml](https://github.com/nejiko96/at_coder_friends/blob/master/templates/ruby_builtin_fragments.yml) |

### CxxBuiltin
| Setting  | Description    | Default |
| -------- | -------------- | ------- |
| file_ext | File extension | cxx     |
| template<br>(formerly default_template) | Code template file path | [@/cxx_builtin.cxx.erb](https://github.com/nejiko96/at_coder_friends/blob/master/templates/cxx_builtin.cxx.erb) |
| fragments | Code fragments file path | [@/c_builtin_fragments.yml](https://github.com/nejiko96/at_coder_friends/blob/master/templates/c_builtin_fragments.yml) |

### CBuiltin
| Setting  | Description    | Default |
| -------- | -------------- | ------- |
| file_ext | File extension | c       |
| template | Code template file path | [@/c_builtin.c.erb](https://github.com/nejiko96/at_coder_friends/blob/master/templates/c_builtin.c.erb) |
| fragments | Code fragments file path | [@/c_builtin_fragments.yml](https://github.com/nejiko96/at_coder_friends/blob/master/templates/c_builtin_fragments.yml) |

### AnyBuiltin
| Setting  | Description    | Default |
| -------- | -------------- | ------- |
| file_ext | File extension | md      |
| template | Code template file path | [@/any_builtin.md.erb](https://github.com/nejiko96/at_coder_friends/blob/master/templates/any_builtin.md.erb) |
| fragments | Code fragments file path | [@/any_builtin_fragments.yml](https://github.com/nejiko96/at_coder_friends/blob/master/templates/any_builtin_fragments.yml) |

## Built-in templates for AnyBuiltin

|   |   |
| - | - |
| C# template | [@/csharp_sample.cs.erb](https://github.com/nejiko96/at_coder_friends/blob/master/templates/csharp_sample.cs.erb) |
| C# fragments | [@/csharp_sample_fragments.yml](https://github.com/nejiko96/at_coder_friends/blob/master/templates/csharp_sample_fragments.yml) |
| Java template | [@/java_sample.java.erb](https://github.com/nejiko96/at_coder_friends/blob/master/templates/java_sample.java.erb) |
| Java fragments | [@/java_sample_fragments.yml](https://github.com/nejiko96/at_coder_friends/blob/master/templates/java_sample_fragments.yml) |

## Examples of AnyBuiltin settings

1.  Configure for C# generator
    ```YAML
    generators:
      - AnyBuiltin_CSharp
    AnyBuiltin_CSharp:
      file_ext: cs
      template: '@/csharp_sample.cs.erb'
      fragments: '@/csharp_sample_fragments.yml'
    ```

1.  Configure for Java generator
    ```YAML
    generators:
      - AnyBuiltin_Java
    generator_settings:
      AnyBuiltin_Java:
        file_ext: java
        template: '@/java_sample.java.erb'
        fragments: '@/java_sample_fragments.yml'
    ```
