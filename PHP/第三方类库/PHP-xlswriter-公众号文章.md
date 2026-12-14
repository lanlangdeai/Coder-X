# 「PHP 好库推荐」第 2 期：xlswriter，一个扩展搞定 Excel 读写

> 还在用 PHPExcel 处理 Excel？试试这个 C 扩展，快 100 倍还省内存。
> xlswriter · 安装 · 导出报表 · 读取校验 · 恒定内存

---

## 关于「PHP 好库推荐」

实战中用顺手的 PHP 类库，每一期深挖一个。

这是「PHP 好库推荐」系列的第 2 期。上一期我们聊了轻量级数据库框架 Medoo，这一期聊聊几乎所有后端都绕不开的场景——**读写 Excel**。

做后端开发，迟早会遇到这几件事：运营要导出每日订单、财务要回读表格核对、月底要汇总一张几万行的大表。早些年面对这些需求，很多人的第一反应是引入 PHPExcel（或它的继任者 PhpSpreadsheet）。

但问题来了：**数据量一大，内存直接爆，速度还慢得让人抓狂。**

后来我接触了 `xlswriter`——一个纯 C 写的 PHP 扩展，读写的速度和内存占用，比纯 PHP 方案高出一个量级。这篇文章把我从安装到实战的完整经验整理出来。

---

## 一、它是什么，能解决什么

`xlswriter` 是 PHP 读写 Excel 工作簿（`.xlsx`）的**扩展**。注意，它不是 Composer 里的类库，而是用 C 写的 PHP 扩展，所以要像 `redis`、`swoole` 那样通过 PECL 安装、在 `php.ini` 里加载。

它到底能做什么？我用一张表说清楚：

| 用途 | 业务例子 | 核心操作 |
| --- | --- | --- |
| 导出结构化数据 | 把每日订单写成带表头的明细表 | 创建工作簿 → 写表头 → 按批追加 → 保存 |
| 做易读的报表 | 订单号保留前导零、表头加粗、调列宽、日期按年月日显示 | 区分文本/数值/日期，设置单元格格式 |
| 读取并校验外部文件 | 财务回读订单，核对必填列和实收合计 | 选工作表 → 校验表头 → 按列解析 |
| 处理超大工作簿 | 汇总月度流水，边读边累计 | 写端恒定内存模式，读端行游标 |

本文示例基于扩展 **3.0.0** 和 PHP **8.3**。有一点要先说清楚：它处理的是真正的 XLSX 工作簿，旧式二进制 `.xls` 需要先转换格式。

---

## 二、安装与验证

安装分 Linux/macOS 和 Windows 两条路，都不复杂。

### Linux / macOS：PECL 一条命令

准备好与目标 PHP 对应的 `pecl`、`phpize` 和 C 编译工具，然后：

```sh
pecl install xlswriter-3.0.0
php --ini
```

`php --ini` 会告诉你 PHP 加载的配置文件位置。如果安装器没自动启用，就在对应的 `php.ini`（或扫描目录里的 `.ini`）加一行：

```ini
extension=xlswriter.so
```

### Windows：加载匹配的 DLL

Windows 稍微绕一点，核心是**选对 DLL**：

1. 用 `php -v` 和 `php -i` 确认 PHP 的版本、架构、Thread Safety 和编译工具链。比如 PHP 8.3、NTS、VS16、x64，就要选带 `8.3-nts-vs16-x64` 的包。
2. 解压，把 `php_xlswriter.dll` 放进目标 PHP 的 `extension_dir`。
3. 用 `php --ini` 找到配置，加入 `extension=php_xlswriter.dll`。

### 确认装好了

```sh
php --ri xlswriter
```

看到 `xlswriter support => enabled` 和版本号，就说明当前 CLI 已加载。本文测试的 3.0.0 构建还会显示 `bundled libxlsx reader => enabled`，对应后面的读取示例。

> 💡 一个小坑：CLI 配置在下一次执行命令时生效；如果你是用在 Web 服务里，记得**重载对应的 PHP 进程**，并在那个环境里用 `phpversion('xlswriter')` 核对版本。只想临时验证 Windows DLL，也可以直接 `php -d "extension=C:\path\php_xlswriter.dll" --ri xlswriter`。

---

## 三、常用方法速查

下面用 `Excel` 表示 `Vtiful\Kernel\Excel`，用 `Format` 表示 `Vtiful\Kernel\Format`。这张速查表建议收藏，写代码时对着查：

| 阶段 | 方法 | 用法和返回值 |
| --- | --- | --- |
| 初始化 | `new Excel(['path' => $dir])` | 指定工作目录。写入时目录须已存在且可写，读取时从该目录找文件。 |
| 创建 | `fileName($file, $sheet)` / `constMemory($file, $sheet)` | 二选一作为写入起点。前者普通报表，后者按行顺序输出大表。 |
| 写入 | `header($titles)` / `data($rows)` | 表头一维数组，数据二维数组。多次 `data()` 按顺序追加。 |
| 定位 | `insertText($row, $col, $value)` / `insertDate(...)` | 按行列定位，坐标从 0 开始。D2 对应 `(1, 3)`。写日期传 Unix 时间戳。 |
| 排版 | `setColumn('A:B', 18)` / `setRow('A1', 24, $style)` | 按 Excel 地址设列宽/行高/样式。 |
| 保存 | `output()` | 完成工作簿并返回文件路径，Web 应用可据此发附件。 |
| 打开 | `openFile($file)->openSheet($sheet)` | 打开并选工作表，省略表名读首张表。 |
| 解析 | `setType($types)` | 按列声明类型：订单号 `TYPE_STRING`、金额 `TYPE_INT`、日期 `TYPE_TIMESTAMP`。 |
| 取数 | `getSheetData()` / `nextRow()` | 前者返回整表二维数组（含表头），后者每次一行、读到表尾返回 `null`。 |

---

## 四、三个可运行示例

下面用一个业务场景把功能串起来：**运营导出每日订单 → 财务核对 → 月底汇总大表**。三个代码块分别保存成文件即可运行，脚本会在系统临时目录生成带随机文件名的演示文件。

### 示例 1：运营导出每日订单

订单号和金额虽然都由数字组成，但**含义完全不同**——这一点很多人会踩坑：

- 订单号是**标识符**，必须传字符串才能保留前导零（`000101` 不能变成 `101`）；
- 实收金额用**整数「分」**，便于后续精确求和（浮点算钱是大忌）；
- 支付日写成 **Excel 日期单元格**，用户才能直接按日期排序。

```php
<?php
use Vtiful\Kernel\Excel;
use Vtiful\Kernel\Format;

date_default_timezone_set('UTC');
$name = 'orders-' . bin2hex(random_bytes(4)) . '.xlsx';
$excel = new Excel(['path' => sys_get_temp_dir()]);
$sheet = $excel->fileName($name, '订单');
$titleStyle = (new Format($sheet->getHandle()))->bold()->toResource();
$sheet->header(['订单号', '商品', '实收（分）', '支付日'])
    ->setRow('A1', 24, $titleStyle)
    ->setColumn('A:D', 18);

$sheet->data([
    ['000101', '笔记本', 2590],
    ['000102', '文件夹', 1590],
]);
$sheet->data([['000103', '铅笔', 500]]);
$paidAt = strtotime('2026-12-01 00:00:00 UTC');
for ($row = 1; $row <= 3; ++$row) {
    $sheet->insertDate($row, 3, $paidAt, 'yyyy-mm-dd');
}
echo $sheet->output(), PHP_EOL;
```

输出是文件路径。用 Excel 打开后，工作表名是「订单」，第一条订单号是 `000101`，支付日显示 `2026-12-01`。

注意 `data()` 被调用了两次——它支持**分批追加**，这是后面处理大表的关键。

### 示例 2：财务导入订单，核对表头和金额

财务拿到文件后要回读核对。这里有两个工程上的讲究：

1. **先核对表头，再按列位置解释数据**——这样模板一旦换列，就能立刻明确报错，而不是静默算出错误结果。
2. 外部来的金额列，**先读成字符串再校验整数分**，避免把空值或非法内容直接强转成 0。

```php
<?php
use Vtiful\Kernel\Excel;

date_default_timezone_set('UTC');
$path = realpath($argv[1] ?? '');
if ($path === false || !is_file($path)) {
    throw new InvalidArgumentException('请传入订单 XLSX 文件路径');
}
$reader = new Excel(['path' => dirname($path)]);
$rows = $reader->openFile(basename($path))->openSheet('订单')
    ->setType([Excel::TYPE_STRING, Excel::TYPE_STRING, Excel::TYPE_STRING, Excel::TYPE_TIMESTAMP])
    ->getSheetData();

if (array_shift($rows) !== ['订单号', '商品', '实收（分）', '支付日']) {
    throw new RuntimeException('订单模板的表头或列顺序发生变化');
}
$total = 0;
foreach ($rows as $index => $row) {
    [$orderNo, $product, $cents, $paidAt] = array_pad($row, 4, null);
    if (!is_string($orderNo) || !preg_match('/^[0-9]{6}$/D', $orderNo)
        || !is_string($cents) || !ctype_digit($cents) || !is_int($paidAt)) {
        throw new RuntimeException('第 ' . ($index + 2) . ' 行的单号、金额或日期无效');
    }
    $total += (int) $cents;
    printf("%s  %s  %s  %s 分\n", gmdate('Y-m-d', $paidAt), $orderNo, $product, $cents);
}
printf("共 %d 笔，实收合计 %d 分\n", count($rows), $total);
```

用示例 1 的文件跑，末行应该是 **共 3 笔，实收合计 4680 分**。

> ⚠️ 一个隐蔽的坑：日期列要求源文件里存的是**真实 Excel 日期**。如果只是在文本前后套上日期格式，是没法把普通文本变成日期值的。

### 示例 3：分批写月度流水，再逐行统计

这是「大表处理」的关键场景。脚本生成 1000 笔流水，每次准备 100 笔再追加，读回时只保留行数和合计。

```php
<?php
use Vtiful\Kernel\Excel;

$config = ['path' => sys_get_temp_dir()];
$name = 'monthly-' . bin2hex(random_bytes(4)) . '.xlsx';
$writer = (new Excel($config))->constMemory($name, '月流水');
$writer->header(['流水号', '实收（分）']);

for ($start = 1; $start <= 1000; $start += 100) {
    $batch = [];
    for ($id = $start; $id < $start + 100; ++$id) {
        $batch[] = [sprintf('TX%06d', $id), 250];
    }
    $writer->data($batch);
}
$path = $writer->output();

$reader = (new Excel($config))->openFile($name)->openSheet('月流水');
$reader->nextRow(); // 跳过表头
$count = 0;
$total = 0;
while (($row = $reader->nextRow()) !== null) {
    ++$count;
    $total += (int) $row[1];
}
printf("共 %d 笔，合计 %d 分\n文件：%s\n", $count, $total, $path);
```

核对结果是 **1000 笔，250000 分**。

这里其实藏着**三处独立的内存开销**，值得单独说清楚：

1. PHP 准备的一批数据 → 用**分批取数**控制；
2. 扩展构建工作簿的状态 → 用 **`constMemory()`** 控制；
3. 读取时保留的结果 → 用 **`nextRow()`** 逐行消费控制。

> ⚠️ 最大的坑在这里：如果应用先把一个月的订单**全部加载到 PHP 数组**，再切成小块，那取数阶段的峰值内存早就爆了。实际接入业务时，一定要在**数据源端分页**，或让上游按批次提供数据。别指望 xlswriter 来救一个已经撑爆的数组。

---

## 五、避坑总结

最后把我踩过的坑浓缩成几条，建议收藏：

1. **订单号当字符串、金额用整数分**，别拿浮点算钱。
2. **`data()` 分批追加**，别一次性塞一个大数组。
3. **大表写入用 `constMemory()`**，读入用 `nextRow()` 逐行消费。
4. **读外部文件先校验表头**，再按列位置解析，模板换列能立刻报错。
5. **外部金额列先读字符串再校验**，别把空值/非法值强转成 0。
6. **日期必须是真实 Excel 日期**，套格式救不了普通文本。
7. **Web 环境重载 PHP 进程**，并用 `phpversion('xlswriter')` 核对，别只看 CLI。
8. **数据源端分页**，别指望扩展来救一个已经撑爆的 PHP 数组。

---

## 写在最后

如果你只需要偶尔导出个小表格，PhpSpreadsheet 完全够用；但如果你的报表**动辄几万行、对性能和内存有要求**，那 `xlswriter` 这种 C 扩展带来的提升是立竿见影的——这也是我把「读写 Excel」这件事交给它的原因。

这是「PHP 好库推荐」第 2 期。上一期聊了 Medoo，这一期聊了 xlswriter。如果你正在用某个特别好用的 PHP 类库或扩展，或者想让我测评某一款，欢迎在评论区告诉我，说不定下一期就是它。

> 参考资料：xlswriter 官网 `xlswriter.viest.me` · GitHub `github.com/viest/php-ext-xlswriter` · 官方手册 `xlswriter-docs.viest.me`。本文代码基于扩展 3.0.0，验证环境 PHP 8.3。

---

*我是 {{作者名}}，{{一句话简介，如：一个热衷分享 PHP 开发经验的后端工程师}}。*

**既然看到这里了，如果觉得有用，随手点个赞、在看、转发三连吧。**

> THANKS FOR READING
