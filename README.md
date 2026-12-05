# journal — 头文件 only 的 C++11 同步/异步日志库

[![C++ CI](https://github.com/genius-pei/journal-test/actions/workflows/ci.yml/badge.svg)](https://github.com/genius-pei/journal-test/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![C++11](https://img.shields.io/badge/C%2B%2B-11-blue)
![header-only](https://img.shields.io/badge/header--only-yes-brightgreen)

文档站：<https://genius-pei.github.io/journal-test/> · 一个 C++11 日志库，支持同步/异步日志、多级别过滤、灵活的输出格式和可扩展的 Sink 架构。零依赖，只要 `#include` 就能用。

## 特性

- **头文件 only** — 无需编译库文件，直接 `#include` 即可使用
- **同步/异步日志** — `SyncLogger` 直接写入，`AsyncLogger` 通过生产者-消费者模型批量落盘
- **日志级别** — `DEBUG / INFO / WARN / ERROR / FATAL / OFF`
- **可扩展 Sink** — 内置 `StdoutSink`、`FileSink`、`RollBySizeSink`；支持自定义 Sink
- **自定义格式** — 通过格式字符串控制输出，如 `%d %t %c %f:%l %p %m %n`
- **线程安全** — 基于 `std::mutex` 的细粒度锁
- **全局管理器** — 通过 `LoggerManager` 按名称管理多个日志器，自动创建 root 日志器；`drop(name)` / `dropAll()` 释放登记
- **宏封装** — `LOG_DEBUG` / `LOG_INFO` / `LOG_WARN` / `LOG_ERROR` / `LOG_FATAL` 便捷宏

## 目录结构

```
├── logs/             核心库（头文件）
│   ├── level.hpp     日志级别枚举
│   ├── util.hpp      日期与文件工具
│   ├── message.hpp   日志消息结构
│   ├── format.hpp    格式化引擎
│   ├── buffer.hpp    异步缓冲区
│   ├── looper.hpp    异步循环器（生产者-消费者）
│   ├── sink.hpp      输出 Sink 实现
│   ├── logger.hpp    日志器核心（Logger / Builder / Manager）
│   └── yimingcode.h  公开 API 与宏
├── example/          使用示例
├── extend/           Sink 扩展示例（按时间滚动）
├── bench/            性能基准测试
└── tests/            回归测试
```

## 集成到你的项目

这是头文件库，没有构建产物，没有链接步骤。三种引入方式任选：

```bash
# 1. 直接复制头文件目录
cp -r logs/ /your/project/third_party/journal/

# 2. 作为 submodule
git submodule add https://github.com/genius-pei/journal-test.git third_party/journal

# 3. 下载后只取 logs/ 这一层（example、bench、tests 都不需要）
```

编译时加 include 路径和 pthread：

```bash
g++ -std=c++11 -I third_party/journal main.cc -lpthread
```

### 用 CMake 接入

仓库根目录带 `CMakeLists.txt`，导出 `journal::journal` 这个 INTERFACE target，会自己带上 include 路径和 `Threads::Threads`：

```cmake
# 方式 A：作为子目录
add_subdirectory(third_party/journal)
target_link_libraries(app PRIVATE journal::journal)

# 方式 B：装到系统后用 find_package
#   cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/usr/local && cmake --install build
find_package(journal 1.0 REQUIRED)
target_link_libraries(app PRIVATE journal::journal)
```

两种方式下头文件路径分别是 `logs/yimingcode.h`（子目录）和 `<journal/yimingcode.h>`（安装后）。需要 CMake 3.15+。

唯一的入口头文件是 `logs/journal.h`（安装后是 `<journal/journal.h>`），其余都是它的内部依赖，不需要单独 include。历史名字 `yimingcode.h` 保留为转发头文件，老代码不用改。

## 快速开始

```cpp
#include "logs/yimingcode.h"

int main() {
    // 使用 rootLogger 直接输出
    DEBUG("hello %s", "yimingcode");

    // 构建自定义日志器
    yimingcode::GlobalLoggerBuilder builder;
    builder.buildLoggerName("mylogger");
    builder.buildLoggerLevel(yimingcode::LogLevel::value::DEBUG);
    builder.buildSink<yimingcode::FileSink>("./app.log");
    builder.buildSink<yimingcode::StdoutSink>();
    builder.buildLoggerType(yimingcode::LoggerType::LOGGER_ASYNC);
    auto logger = builder.build();
    LOG_DEBUG(logger, "this is a %s log", "debug");
    LOG_INFO(logger, "hello %s", "async");
}
```

编译：`g++ -std=c++11 main.cc -lpthread`

## 构建与运行

```bash
# 示例
cd example && make && ./test

# 扩展示例（按时间滚动）
cd extend && make && ./test

# 基准测试
cd bench && make && ./test
```

## 日志格式

默认格式：`[%d{%H:%M:%S}][%t][%c][%f:%l][%p]%T%m%n`

| 占位符 | 说明 |
|--------|------|
| `%d{fmt}` | 日期时间，fmt 为 strftime 格式 |
| `%t` | 线程 ID |
| `%c` | 日志器名称 |
| `%f` | 源文件名 |
| `%l` | 源文件行号 |
| `%p` | 日志级别 |
| `%T` | 制表符 |
| `%m` | 用户消息 |
| `%n` | 换行符 |

## 性能

测试环境：Intel i5-12400（6C12T）/ g++ 13.2.0 / `-O2` / Ubuntu 24.04 / 每场景 1,000,000 条 64 字节记录

| 场景 | 生产者耗时 | 消费者排空 | 总耗时 | 吞吐量 |
|---|---|---|---|---|
| 单线程 · 同步 · FileSink | 2.63 s | — | 2.63 s | 38.0 万条/秒 |
| 单线程 · 异步 · FileSink | 0.61 s | 0.19 s | 0.80 s | 125.0 万条/秒 |
| 4 线程 · 异步 · FileSink | 0.32 s | 0.21 s | 0.53 s | 189.0 万条/秒 |

异步模式把 `write` 从调用方路径上摘掉：同步模式单条 2.63 µs，异步模式生产者侧单条约 0.61 µs，**差 4 倍以上**。4 线程时生产者侧仍有富余，瓶颈转移到后台落盘线程，所以总吞吐不是线性增长。

自己复现：`cd bench && make && ./test`。基准覆盖单线程 / 4 线程的同步与异步文件输出，报告生产者完成时间、异步消费者排空时间、总耗时和吞吐量。

上表的三个数字是在 100 万条 / 64 字节的配置下测得的；仓库内 `bench/test` 默认跑六个用例（1 万~5 万条，含 100 / 256 / 512 字节与纯同步对照），趋势一致，绝对数字随机器不同。每个用例都会核对输出行数与预期是否相等，不一致直接失败——CI 跑的就是这套。

每组测试会验证输出文件包含预期的完整记录数，并报告实际文件字节数。异步总耗时包括生产者结束后停止并等待后台线程处理已接收缓冲区，以及文件流关闭；它不代表 `fsync` 或断电后的持久性。比较结果时请在相同机器和相同负载下重复运行，并记录编译器与系统信息。

基准输出写入 `bench/bench-output/`。

## 异步错误与时间滚动

异步写入异常不会逃出工作线程。某个 Sink 失败后仍会尝试本批次的其他 Sink，
随后向标准错误报告第一个异常，并将失败批次数加一；失败数据不重试，后续批次继续消费。
可通过 `AsyncLogger::errorCount()` 查询累计失败批次数。同步日志仍将写入异常交给调用方。
停止后不再接受新数据；停止会等待已经接收的数据完成消费，但不等同于文件流 flush 或 fsync。

时间滚动以 Unix 时间戳除以窗口秒数划分窗口，天窗口是固定 86400 秒，不表示本地自然日。

## 释放日志器

`GlobalLoggerBuilder` 构建的日志器同时被 `LoggerManager` 强持有，所以只释放自己的 `Logger::ptr` 不会触发析构：异步 worker 仍在运行，文件 Sink 也还在缓冲区里。需要停止 worker、确保输出落盘，或者只是想回收日志器时，显式释放登记：

```cpp
LoggerManager::getInstance().drop("mylogger");   // 释放登记，最后一个引用销毁时析构
// LoggerManager::getInstance().dropAll();       // 释放全部登记（root 仍由管理器自身持有）
```

`drop` 在锁外销毁日志器，析构里会 flush 所有 Sink；异步日志器的析构会停止并 join worker，已经接收的缓冲区写完才返回。

回归检查：在项目根目录执行 `bash tests/run.sh`（Linux、g++、Python 3）。

## 持续集成

GitHub Actions 在推送到 main、提交 Pull Request 或手动触发时，使用 Ubuntu 24.04 编译 example 和 extend，并执行 bash tests/run.sh。回归脚本同时编译、运行上面的 README 示例；顶部徽章显示最近运行状态。
