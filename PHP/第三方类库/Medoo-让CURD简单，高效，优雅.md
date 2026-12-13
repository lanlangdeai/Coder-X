# PHP | Medoo：100KB 的数据库框架，让 CRUD 更优雅

本文使用 Medoo 2.6.1 的原生 `Medoo\Medoo` API 和 MySQL。第 1 至 10 节按方法查阅，最后一节用一笔用户转账把这些操作串起来。示例使用空的 MySQL 演示库。[中文官网](https://medoo.in/zh-Hans/api/new) · [官方版本](https://github.com/catfan/Medoo/releases/tag/v2.6.1)

## 1. 安装、连接与表前缀

需要 PHP 7.3 或更高版本，并启用 PDO 和 `pdo_mysql`。下面的命令固定到本手册核对的版本。[安装与连接配置](https://medoo.in/zh-Hans/api/new)

```shell
composer require catfan/medoo:2.6.1
```

```php
require __DIR__ . '/vendor/autoload.php';

use Medoo\Medoo;

$config = [
    'type' => 'mysql',
    'host' => getenv('DB_HOST') ?: '127.0.0.1',
    'port' => (int) (getenv('DB_PORT') ?: 3306),
    'database' => getenv('DB_NAME') ?: 'medoo_examples',
    'username' => getenv('DB_USER'),
    'password' => getenv('DB_PASSWORD'),
    'charset' => 'utf8mb4',
    'prefix' => 'demo_',
    'error' => PDO::ERRMODE_EXCEPTION,
    'logging' => true,
];
$db = new Medoo($config);
```

本文所有 `'items'` 都会映射到物理表 `demo_items`。读写分离由应用选择实例。若读库使用独立账号或库名，可同时覆盖对应配置。当前代码在只提供主库时复用已有连接。[连接配置](https://medoo.in/zh-Hans/api/new)

```php
$readerHost = getenv('DB_READER_HOST');
$reader = $readerHost
    ? new Medoo(array_replace($config, ['host' => $readerHost]))
    : $db;
```

## 2. 建表、单行新增、批量新增与自增 ID

`create()` 接受字段定义。`'@id'` 是 2.6.1 支持的自增主键简写，在 MySQL 下生成 `BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY`。下例的 FULLTEXT 索引供后面的 MATCH 示例使用。[建表](https://medoo.in/zh-Hans/api/create)

```php
$db->create('categories', [
    '@id',
    'label' => 'VARCHAR(80) NOT NULL',
    'active' => 'TINYINT NOT NULL',
]);
$db->create('items', [
    '@id',
    'category_id' => 'BIGINT NOT NULL',
    'label' => 'VARCHAR(100) NOT NULL',
    'price' => 'DECIMAL(10,2) NOT NULL',
    'qty' => 'INT NOT NULL',
    'active' => 'TINYINT NOT NULL',
    'metadata' => 'JSON NULL',
    'FULLTEXT KEY ft_label (<label>)',
]);
```

单行传关联数组，多行传字段相同的行数组列表。`[JSON]` 写入时编码 PHP 数组，读取时可按同一后缀解码。成功插入后，在**同一连接**立即调用 `id()` 取得字符串 ID。批量插入只返回一个语句对象，不产生逐行 ID 列表。[新增](https://medoo.in/zh-Hans/api/insert) · [自增 ID](https://medoo.in/zh-Hans/api/id)

```php
$db->insert('categories', ['label' => 'Office', 'active' => 1]);
$categoryId = $db->id();

$insert = $db->insert('items', [
    'category_id' => $categoryId, 'label' => 'Notebook',
    'price' => '12.50', 'qty' => 3, 'active' => 1,
    'metadata[JSON]' => ['color' => 'blue'],
]);
$itemId = $db->id();
$insertedRows = $insert->rowCount();

$db->insert('items', [
    ['category_id' => $categoryId, 'label' => 'Pencil', 'price' => '2.00', 'qty' => 8, 'active' => 1],
    ['category_id' => $categoryId, 'label' => 'Folder', 'price' => '5.00', 'qty' => 0, 'active' => 0],
]);
```

## 3. 查询列表、单值、单行、存在性和随机记录

字段参数决定结果形状。`'label'` 取值，`['label']` 保留字段名。查一条时可通过 ORDER 指定优先顺序。普通列表、按主键索引的列表和逐行回调适用于不同的取数方式。[select](https://medoo.in/zh-Hans/api/select) · [get](https://medoo.in/zh-Hans/api/get) · [has](https://medoo.in/zh-Hans/api/has) · [rand](https://medoo.in/zh-Hans/api/rand)

```php
$all = $db->select('items', '*');
$labels = $db->select('items', 'label', ['ORDER' => 'id']);
$rows = $db->select('items', ['id[Int]', 'label', 'metadata[JSON]'], ['active' => 1]);
$indexed = $db->select('items', ['id' => ['label', 'qty[Int]']]);
$categoryIds = $db->select('items', '@category_id'); // DISTINCT

$label = $db->get('items', 'label', ['id' => $itemId]);       // 'Notebook'
$row = $db->get('items', ['label'], ['id' => $itemId]);       // ['label' => 'Notebook']
$missing = $db->get('items', '*', ['id' => -1]);             // null
$exists = $db->has('items', ['id' => $itemId]);              // true
$sample = $db->rand('items', 'id', ['active' => 1, 'LIMIT' => 2]);

$seen = 0;
$db->select('items', ['id', 'label'], function (array $row) use (&$seen) {
    ++$seen;
});
```

同一连接可操作多张表。动态选表时，将外部选项映射到已知逻辑表名，再把表名作为第一个参数传入。原生 API 的读路由也在调用对象上体现。[查询语法](https://medoo.in/zh-Hans/api/select)

```php
$tables = ['item' => 'items', 'category' => 'categories'];
$entity = 'item';
$names = $reader->select($tables[$entity], 'label');
```

## 4. WHERE、排序与分页

| 写法 | SQL 含义 |
| --- | --- |
| `['active' => 1, 'qty[>]' => 0]` | 同级条件默认 AND，比较还支持 `[>=]`、`[<]`、`[<=]`。 |
| `['id' => [1, 2]]`、`['id[!]' => [1, 2]]` | IN、NOT IN。标量配 `[!]` 表示不等。 |
| `['metadata' => null]`、`['metadata[!]' => null]` | IS NULL、IS NOT NULL。 |
| `['price[<>]' => [2, 15]]`、`['price[><]' => [2, 15]]` | BETWEEN、NOT BETWEEN，边界包含在范围内。 |
| `['label[~]' => 'book']`、`['label[!~]' => 'book']` | LIKE、NOT LIKE；普通词自动补两端通配符。显式前缀匹配可写 `'Note%'`。 |
| `['label[REGEXP]' => '^Note']`、`['label[!REGEXP]' => '^Note']` | 正则匹配与排除。 |
| `['qty[>]active']` | 比较两个列的值；这个条件是数组中的字符串元素。 |
| `'ORDER' => ['price' => 'DESC', 'id' => 'ASC']` | 多字段排序。用唯一列作最后一个排序键，可使分页顺序稳定。 |
| `'LIMIT' => 10` 或 `'LIMIT' => [20, 10]` | 取前 10 条，或跳过 20 条再取 10 条。 |

组合条件时，带注释的 `AND #...` 键可以在一个 PHP 数组里保存多个 AND 分支。总数与列表共用筛选条件，只给列表添加排序和分页。[WHERE 语法](https://medoo.in/zh-Hans/api/where)

```php
$filter = [
    'OR' => [
        'AND #stock' => ['active' => 1, 'qty[>]' => 0],
        'AND #sample' => ['active' => 0, 'price[<>]' => [1, 5]],
    ],
];
$page = 1;
$pageSize = 2;
$total = $db->count('items', $filter);
$list = $db->select('items', ['id[Int]', 'label'], $filter + [
    'ORDER' => ['price' => 'DESC', 'id' => 'ASC'],
    'LIMIT' => [($page - 1) * $pageSize, $pageSize],
]);
$matches = $db->select('items', 'label', [
    'MATCH' => ['columns' => ['label'], 'keyword' => 'Notebook', 'mode' => 'natural'],
]);
```

## 5. JOIN、别名、分组与聚合

联表参数顺序为 **主表、关联关系、字段、条件**。`[>]` 表示 LEFT JOIN，`[><]` 表示 INNER JOIN，`[<]` 表示 RIGHT JOIN。关联映射左侧是来源列，右侧是目标表列。多个列映射组成复合关联。下例将目标表的启用条件放在 ON 中，左联时仍保留没有匹配分类的条目。结果中 `category` 是列别名。[联表与字段别名](https://medoo.in/zh-Hans/api/select)

```php
$join = [
    '[>]categories(c)' => [
        'category_id' => 'id',
        'AND' => ['c.active' => 1],
    ],
];
$fields = ['items.id[Int]', 'items.label', 'c.label(category)'];
$joined = $db->select('items', $join, $fields, ['ORDER' => 'items.id']);
$one = $db->get('items', $join, $fields, ['items.id' => $itemId]);
$hasMatch = $db->has('items', ['[><]categories' => ['category_id' => 'id']], [
    'categories.active' => 1,
]);
$joinedCount = $db->count('items', $join, 'items.id', ['items.active' => 1]);
```

简单聚合直接调用方法。联表计数统计的是关联后的行。若要统计唯一条目，使用 `COUNT(DISTINCT ...)`。在 2.6.1 的实现里，无匹配行时 SQL 的 SUM 等可能得到 NULL，再被转换成空字符串；需要明确零值时可在表达式内写 `COALESCE`。[count](https://medoo.in/zh-Hans/api/count) · [sum](https://medoo.in/zh-Hans/api/sum) · [avg](https://medoo.in/zh-Hans/api/avg) · [min](https://medoo.in/zh-Hans/api/min) · [max](https://medoo.in/zh-Hans/api/max)

```php
$active = ['active' => 1];
$count = $db->count('items', $active);
$stock = $db->sum('items', 'qty', $active);
$average = $db->avg('items', 'price', $active);
$minimum = $db->min('items', 'price', $active);
$maximum = $db->max('items', 'price', $active);

$summary = $db->select('items', [
    'category_id[Int]',
    'item_count[Int]' => Medoo::raw('COUNT(DISTINCT <id>)'),
    'stock_value' => Medoo::raw('COALESCE(SUM(<price> * <qty>), 0)'),
    'enabled_count[Int]' => Medoo::raw('SUM(IF(<active> = 1, 1, 0))'),
    'labels' => Medoo::raw('GROUP_CONCAT(<label> ORDER BY <id>)'),
], [
    'GROUP' => 'category_id',
    'HAVING' => Medoo::raw('COUNT(*) >= :minimum', [':minimum' => 2]),
    'ORDER' => ['category_id' => 'ASC'],
]);
```

## 6. 更新、算术更新、字符串替换与删除

`update()` 的第二个参数是更新数据，第三个是条件。算术键 `[+]`、`[-]`、`[*]`、`[/]` 直接在 SQL 中对已有值运算。写入语句的 `rowCount()` 可以为 0，例如没有匹配记录。软删除同样通过带 WHERE 的更新表达。[更新](https://medoo.in/zh-Hans/api/update) · [替换](https://medoo.in/zh-Hans/api/replace) · [删除](https://medoo.in/zh-Hans/api/delete)

```php
$changed = $db->update('items', [
    'qty[+]' => 2,
    'metadata[JSON]' => ['color' => 'green'],
], ['id' => $itemId])->rowCount();

$db->update('items', ['qty[-]' => 1], ['id' => $itemId, 'qty[>=]' => 1]);
$db->replace('items', ['label' => ['Notebook' => 'Notepad']], ['id' => $itemId]);
$db->update('items', ['active' => 0], ['label' => 'Folder']);
$deleted = $db->delete('items', ['label' => 'Folder', 'active' => 0])->rowCount();
```

## 7. Raw 表达式、参数化 SQL 与 PDO

`Medoo::raw()` 产生可嵌入的表达式。用在整段条件时需包含 `WHERE`。尖括号标记由 Medoo 引用表或列并按上下文处理前缀。动态值用命名占位符传入。`query($sql, $map)` 返回 PDO 语句，随后选择 `fetch()`、`fetchAll()` 或 `fetchColumn()`。[Raw](https://medoo.in/zh-Hans/api/raw) · [query](https://medoo.in/zh-Hans/api/query)

```php
$enough = $db->select('items', 'id', Medoo::raw(
    'WHERE <qty> > <active> + :extra',
    [':extra' => 1]
));

$sql = 'SELECT <id>, <label> FROM <items> WHERE <price> >= :price ORDER BY <id>';
$statement = $db->query($sql, [':price' => '2.00']);
$result = $statement->fetchAll(PDO::FETCH_ASSOC);
```

`$db->pdo` 可取现有 PDO 对象，`new Medoo(['type' => 'mysql', 'pdo' => $pdo, ...])` 可复用已连接的 PDO。直接写 PDO SQL 时，`tableQuote()` 可生成含前缀的表标识符。`quote()` 生成字符串字面量，带外部值的查询优先使用绑定参数。连接信息可通过 `info()` 读取。[PDO](https://medoo.in/zh-Hans/api/pdo) · [quote](https://medoo.in/zh-Hans/api/quote) · [info](https://medoo.in/zh-Hans/api/info)

```php
$pdo = $db->pdo;
$table = $db->tableQuote('items');
$stmt = $pdo->prepare("SELECT COUNT(*) FROM $table WHERE active = ?");
$stmt->execute([1]);
$activeCount = (int) $stmt->fetchColumn();

$quoted = $db->quote("editor's note");
$driver = $db->info()['driver'];
$sameConnection = new Medoo(['type' => 'mysql', 'pdo' => $pdo, 'prefix' => 'demo_']);
```

## 8. 事务、提交、回滚与返回 ID

`action()` 把当前 Medoo 实例传给回调。同一事务中的所有 SQL 都通过该连接执行。回调返回严格的 `false` 时回滚，正常结束则提交；捕获到 `Exception` 时回滚并重新抛出。示例在扣减成功后才插入记录，先在回调里读取 ID，再在 `action()` 正常结束后使用它。[事务](https://medoo.in/zh-Hans/api/action) · [2.6.1 事务实现](https://github.com/catfan/Medoo/blob/v2.6.1/src/Medoo.php#L2545)

```php
$newId = null;
$db->action(function (Medoo $tx) use ($itemId, $categoryId, &$newId) {
    $changed = $tx->update('items', ['qty[-]' => 1], [
        'id' => $itemId, 'qty[>=]' => 1,
    ])->rowCount();
    if ($changed !== 1) {
        return false;
    }

    $tx->insert('items', [
        'category_id' => $categoryId, 'label' => 'Sample',
        'price' => '0.00', 'qty' => 1, 'active' => 1,
    ]);
    $newId = $tx->id();
    return true;
});

// 显式放弃本次更新，原数量保持不变。
$db->action(function (Medoo $tx) use ($itemId) {
    $tx->update('items', ['qty[+]' => 100], ['id' => $itemId]);
    return false;
});
```

## 9. SQL 预览、执行日志与错误处理

`debug()` 打印下一条 SQL 并跳过执行。`beginDebug()` 与 `debugLog()` 配对收集一组预览。真实执行后用 `last()` 取最近 SQL，用 `log()` 取 SQL 和耗时。配置 `logging => true` 时保留历史，默认仅保留最近一条。[debug](https://medoo.in/zh-Hans/api/debug) · [last](https://medoo.in/zh-Hans/api/last) · [log](https://medoo.in/zh-Hans/api/log)

```php
$db->debug()->select('items', 'label', ['id' => $itemId]);

$db->beginDebug();
$db->update('items', ['qty[+]' => 100], ['id' => $itemId]);
$db->delete('items', ['id' => $itemId]);
$previews = $db->debugLog();

$db->get('items', 'label', ['id' => $itemId]);
$lastSql = $db->last();
foreach ($db->log() as [$sqlText, $elapsed]) {
    // $elapsed 的形式为 '0.000123s'
}
```

异常模式下捕获 `PDOException` 并读取异常信息。若选择静默模式，应在当前语句后立即检查 `$db->errorInfo` 和 `$db->error`，后续调用会重置它们。静默模式下某些查询失败也可能表现为 `[]`、`false` 或 0，仅凭结果为空无法判断是否执行成功。[错误处理](https://medoo.in/zh-Hans/api/error) · [执行实现](https://github.com/catfan/Medoo/blob/v2.6.1/src/Medoo.php#L676)

```php
try {
    $db->query('SELECT * FROM <missing_demo_table>');
} catch (PDOException $e) {
    $sqlState = $e->errorInfo[0] ?? $e->getCode();
}

$quiet = new Medoo(array_replace($config, ['error' => PDO::ERRMODE_SILENT]));
$failed = $quiet->query('SELECT * FROM <missing_demo_table>');
$errorInfo = $quiet->errorInfo; // [SQLSTATE, 驱动错误码, 驱动错误消息]
$errorMessage = $quiet->error;
```

## 10. 清理演示表

`drop()` 删除指定的整张表。下面两行用于清理本文在空演示库里创建的表，运行到此处后可从第 2 节重新开始。[drop](https://medoo.in/zh-Hans/api/drop)

```php
$db->drop('items');
$db->drop('categories');
```

## 11. 综合 Demo · 用户转账与流水对账

小林有 100.00 元，小周有 20.00 元。小林先向小周转账 35.00 元，再尝试转账 80.00 元，最后重发第一笔请求。观察三次请求后两人的余额、成功流水数和资金总额。

**运行方式**　在空 MySQL 演示库中设置 `DB_USER`、`DB_PASSWORD`、`DB_NAME`。新建 `demo.php`，首行写 `<?php`，复制第 1 节的两段连接代码，再依次添加下面四段 PHP，执行 `php demo.php`。单库演示留空 `DB_READER_HOST`。金额统一用整数「分」存储和计算，100 元写作 `10000`。

### ① 开户，记录期初余额

账户表保存当前余额，流水表保存付款方、收款方、金额和唯一单号。流水按单号所属月份分表，同一单号重试时始终写入同一张表。两张表均使用 InnoDB，使扣款、入账和流水可以一起提交或回滚。

```php
$month = '202612';
$ledger = 'transfers_' . $month;
$db->create('accounts', [
    '@id',
    'code' => 'VARCHAR(16) NOT NULL UNIQUE',
    'name' => 'VARCHAR(40) NOT NULL',
    'balance_cents' => 'BIGINT UNSIGNED NOT NULL',
    'active' => 'TINYINT NOT NULL',
    'profile' => 'JSON NULL',
], ['ENGINE' => 'InnoDB']);
$db->create($ledger, [
    '@id',
    'ref' => 'VARCHAR(32) NOT NULL UNIQUE',
    'sender_id' => 'BIGINT NOT NULL',
    'receiver_id' => 'BIGINT NOT NULL',
    'amount_cents' => 'BIGINT UNSIGNED NOT NULL',
], ['ENGINE' => 'InnoDB']);

$db->insert('accounts', [
    'code' => 'LIN', 'name' => '小林', 'balance_cents' => 10000, 'active' => 1,
    'profile[JSON]' => ['currency' => 'CNY'],
]);
$lin = (int) $db->id();
$db->insert('accounts', [
    ['code' => 'ZHOU', 'name' => '小周（测试）', 'balance_cents' => 2000, 'active' => 1],
    ['code' => 'TEST', 'name' => '空测试账户', 'balance_cents' => 0, 'active' => 0],
]);
$db->replace('accounts', ['name' => ['（测试）' => '']], ['code' => 'ZHOU']);
if (!$db->has('accounts', ['code' => 'ZHOU', 'active' => 1])) {
    throw new RuntimeException('收款账户未启用');
}
$zhou = (int) $db->get('accounts', 'id', ['code' => 'ZHOU']);
$sender = $db->get('accounts', ['name', 'profile[JSON]'], ['id' => $lin]);
$openingTotal = (int) $db->sum('accounts', 'balance_cents');
printf("付款人 %s，币种 %s，期初总额 %d 分\n",
    $sender['name'], $sender['profile']['currency'], $openingTotal);
```

### ② 一笔转账对应一个事务

先以唯一单号写流水，防止重试进入扣款步骤。随后用一条带 `balance_cents[>=]` 条件的 UPDATE 扣款，再给启用的收款账户加款。任一步没有匹配到一行，回调就返回 `false`。这样，即使收款账户在扣款之后才发现不可用，付款方余额也会恢复。

```php
$transfer = function (Medoo $conn, string $ref, int $from, int $to, int $cents) use ($month, $ledger) {
    if ($from === $to || $cents <= 0 || strpos($ref, $month . '-') !== 0) {
        throw new InvalidArgumentException('请检查双方账户、金额和单号月份');
    }

    $confirmedId = null;
    $conn->action(function (Medoo $tx) use ($ledger, $ref, $from, $to, $cents, &$confirmedId) {
        $entry = $tx->insert($ledger, [
            'ref' => $ref, 'sender_id' => $from, 'receiver_id' => $to, 'amount_cents' => $cents,
        ]);
        if ($entry === null) { // 静默模式下可在回滚后读取错误属性
            return false;
        }
        $id = $tx->id();
        $debit = $tx->update('accounts', ['balance_cents[-]' => $cents], [
            'id' => $from, 'active' => 1, 'balance_cents[>=]' => $cents,
        ]);
        if ($debit === null || $debit->rowCount() !== 1) {
            return false;
        }
        $credit = $tx->update('accounts', ['balance_cents[+]' => $cents], [
            'id' => $to, 'active' => 1,
        ]);
        if ($credit === null || $credit->rowCount() !== 1) {
            return false;
        }
        $confirmedId = $id;
    });
    return $confirmedId;
};

$ref = $month . '-001';
$first = $transfer($db, $ref, $lin, $zhou, 3500);
$second = $transfer($db, $month . '-002', $lin, $zhou, 8000);
printf("35 元转账%s，80 元转账%s\n", $first !== null ? '成功' : '失败', $second === null ? '已回滚' : '成功');

// 重发第一笔请求。用静默模式演示如何读取 MySQL 返回的重复键错误。
$quiet = new Medoo(array_replace($config, ['error' => PDO::ERRMODE_SILENT]));
$retry = $transfer($quiet, $ref, $lin, $zhou, 3500);
if ($retry === null && (int) ($quiet->errorInfo[1] ?? 0) === 1062) {
    printf("单号已存在：SQLSTATE %s，%s\n", $quiet->errorInfo[0], $quiet->error);
}
```

### ③ 查转账明细，用账户余额和流水交叉核对

同一张账户表联两次，分别用别名取出付款人和收款人。筛选条件同时传给 `count()` 和 `select()`，列表再加排序和分页。个人对账使用带参数的 SQL 计算「期初余额 + 收入 − 支出」，与主库账户表的即时余额比较。这里还检查总额是否守恒，以便区分单边入账和双方都记错的情况。

```php
$join = [
    '[><]accounts(payer)' => ['sender_id' => 'id'],
    '[><]accounts(payee)' => ['receiver_id' => 'id'],
];
$where = ['OR' => [$ledger . '.sender_id' => $lin, $ledger . '.receiver_id' => $lin]];
$count = $reader->count($ledger, $join, $ledger . '.id', $where);
$page = $reader->select($ledger, $join, [
    $ledger . '.ref', 'payer.name(sender)', 'payee.name(receiver)', $ledger . '.amount_cents[Int]',
], $where + ['ORDER' => [$ledger . '.id' => 'DESC'], 'LIMIT' => [0, 10]]);
foreach ($page as $row) {
    printf("%s：%s → %s，%d 分\n", $row['ref'], $row['sender'], $row['receiver'], $row['amount_cents']);
}

$sql = "SELECT COALESCE(SUM(CASE WHEN <receiver_id> = :received THEN <amount_cents>
                          WHEN <sender_id> = :sent THEN -CAST(<amount_cents> AS SIGNED)
                          ELSE 0 END), 0) FROM <$ledger>";
foreach ([$lin => 10000, $zhou => 2000] as $id => $opening) {
    $net = (int) $db->query($sql, [':received' => $id, ':sent' => $id])->fetchColumn();
    $account = $db->get('accounts', ['name', 'balance_cents[Int]'], ['id' => $id]);
    if ($opening + $net !== $account['balance_cents']) {
        throw new RuntimeException($account['name'] . '的余额与流水不符');
    }
    printf("%s：期初 %d 分，净变动 %+d 分，期末 %d 分\n",
        $account['name'], $opening, $net, $account['balance_cents']);
}
if ((int) $db->sum('accounts', 'balance_cents') !== $openingTotal) {
    throw new RuntimeException('转账前后账户余额总和发生变化');
}

$bySender = $reader->select($ledger, [
    'sender_id[Int]', 'sent_cents[Int]' => Medoo::raw('SUM(<amount_cents>)'),
], ['sender_id' => $lin, 'GROUP' => 'sender_id', 'HAVING' => ['sent_cents[>]' => 0]]);
$low = $reader->min($ledger, 'amount_cents');
$high = $reader->max($ledger, 'amount_cents');
$average = $reader->avg($ledger, 'amount_cents');
$sample = $reader->rand($ledger, 'ref', ['LIMIT' => 1]);
printf("成功 %d 笔，小林转出 %d 分，最低 %s 分，最高 %s 分，平均 %s 分，抽查单号 %s\n",
    $count, $bySender[0]['sent_cents'], $low, $high, $average, $sample[0]);
```

### ④ 查看清理语句和执行日志

用 `debug()` 预览将要删除的空测试账户，再执行同一条件的 `delete()`，通过 `rowCount()`、`last()` 和 `log()` 查看影响行数、SQL 和耗时。最后两行清理本次演示创建的表。

```php
$unused = ['code' => 'TEST', 'active' => 0, 'balance_cents' => 0];
$db->debug()->delete('accounts', $unused);
echo PHP_EOL;
$removed = $db->delete('accounts', $unused)->rowCount();
$lastSql = $db->last();
$history = $db->log();
printf("清理空测试账户 %d 个，SQL：%s，耗时 %s\n", $removed, $lastSql, end($history)[1]);
$db->drop($ledger);
$db->drop('accounts');
```

| 运行节点 | 小林余额 | 小周余额 | 成功流水 |
| --- | ---: | ---: | ---: |
| 开户完成 | 100.00 元 | 20.00 元 | 0 笔 |
| 转账 35.00 元成功 | 65.00 元 | 55.00 元 | 1 笔 |
| 再转 80.00 元，余额不足 | 65.00 元 | 55.00 元 | 1 笔 |
| 重发第一笔，单号重复 | 65.00 元 | 55.00 元 | 1 笔 |

最终主库对账应显示小林净转出 3500 分、小周净转入 3500 分，账户总额仍为 12000 分。
