+++
date = '2026-11-28T17:14:49+08:00'
draft = false
title = 'phpoffice读取Excel数据转数组最简代码'
+++

安装使用`5.9.0`及以上版本

```sh
composer require phpoffice/phpspreadsheet:5.9.0
```


```php
<?php

$data = \PhpOffice\PhpSpreadsheet\IOFactory::load('data.xlsx')
    ->getActiveSheet()
    ->toArray();
```

想用第一行当表头转成关联数组：

```php
$head = array_shift($data);
$data = array_map(fn($r) => array_combine($head, $r), $data);
```


**几个会踩到的点**

- 返回的是从 `0` 开始的数字索引二维数组，空单元格为 `null`；默认会计算公式并按单元格格式输出，所以日期会变成可读字符串、数字可能带千分位。想拿原始值、不算公式：`->toArray(null, false, false)`。
- `IOFactory::load()` 会自动识别 xlsx 等格式，`getActiveSheet()` 只取第一个 sheet；多 sheet 用 `getSheet(1)` 或 `getSheetByName('xxx')`。这套 API 在 5.x 官方文档里仍是标准读法。
- `toArray()` 等于把整张表在 PHP 里再复制一份，内存开销明显。可以先 `$reader = IOFactory::createReader('Xlsx'); $reader->setReadDataOnly(true);`，再 `$reader->load(...)->getActiveSheet()->toArray()`；超大文件改走 `getRowIterator()`。
- 5.9.0 已移除 PHP 8.1 支持，运行环境需要 **PHP 8.2+**。
