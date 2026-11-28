+++ date = '2026-11-28T16:00:30+08:00' draft = false title = 'composer包开发调试' +++

# composer包开发调试

## 项目声明

```composer.json
{
  "name": "airmole/xxxxxx", # 项目名称，格式规范为“用户名/项目名”格式
  "description": "项目描述说明信息",
  "type": "library", # 声明项目类型为 composer 库包
  "require": {
    "php": ">=8.0" # 根据实际需要填写
  },
  "authors": [  # 作者署名信息
    {
      "name": "Airmole",
      "email": "admin@airmole.cn"
    }
  ],
  "autoload": {  # 自动装载规范
    "psr-4": {
      "Airmole\\XXXXXX\\": "src/" # XXXXXX 一般使用项目名，命名规范大小写参考类名
    }
  }
}
```

## 本地调试

开发过程中，需要在本地项目中引用调试 composer 包的执行结果，可修改**主应用**项目的`composer.json`：

```composer.json
{
    "name": "airmole/test-app",

    ...

    "repositories": {
      "dev-package": {
        "type": "path",
        "url": "relative/or/absolute/path/to/my/dev-package", # composer 包项目所在的绝对或相对路径
        "options": {
          "symlink": true # 创建一个软链接到包所在目录
        }
      }
    }
}
```

在主应用项目根目录下执行命令：

```bash
composer require airmole/xxxxxx @dev
# airmole/xxxxxx 对应为你要开发的 composer 包定义的 name
```

- [composer 版本号发布规则](https://getcomposer.org/doc/articles/versions.md)
