---
title: journal
description: header-only C++11 sync/async logging library
---

# journal

头文件 only 的 C++11 同步 / 异步日志库：双缓冲异步落盘、按大小与时间滚动、可扩展 Sink，零依赖。

- [仓库](https://github.com/genius-pei/journal-test) · [README](https://github.com/genius-pei/journal-test#readme) · [规格说明](https://github.com/genius-pei/journal-test/blob/main/spec.md) · [Release v1.0.1](https://github.com/genius-pei/journal-test/releases/tag/v1.0.1)

## 三分钟接入

```bash
git submodule add https://github.com/genius-pei/journal-test.git third_party/journal
g++ -std=c++11 -I third_party/journal main.cc -lpthread
```

```cpp
#include "logs/yimingcode.h"

int main() {
    DEBUG("hello %s", "world");

    yimingcode::GlobalLoggerBuilder builder;
    builder.buildLoggerName("app");
    builder.buildLoggerLevel(yimingcode::LogLevel::value::DEBUG);
    builder.buildSink<yimingcode::FileSink>("./app.log");
    builder.buildLoggerType(yimingcode::LoggerType::LOGGER_ASYNC);
    auto logger = builder.build();
    LOG_INFO(logger, "async %s", "ok");
}
```

用 CMake 的话，仓库根目录带 `CMakeLists.txt`，导出 `journal::journal` 这个 INTERFACE target：

```cmake
add_subdirectory(third_party/journal)
target_link_libraries(app PRIVATE journal::journal)
```

## 性能

i5-12400 / g++ 13.2 / `-O2` / Ubuntu 24.04，每场景 100 万条 64 字节记录：

| 场景 | 总耗时 | 吞吐量 |
|---|---|---|
| 单线程 · 同步 | 2.63 s | 38.0 万条/秒 |
| 单线程 · 异步 | 0.80 s | 125.0 万条/秒 |
| 4 线程 · 异步 | 0.53 s | 189.0 万条/秒 |

异步把 `write` 从调用方路径上摘掉：同步单条 2.63 µs，异步生产者侧 0.61 µs。基准每轮都会核对输出行数与预期是否相等，不一致直接失败；CI 跑的就是这套。

## 它会保证什么、不保证什么

- 停止时排空已接收的缓冲区，但**不等同于 fsync**，断电可能丢数据
- 时间滚动按 Unix 时间戳除以窗口秒数划分，天窗口是固定 86400 秒，不是本地自然日
- `GlobalLoggerBuilder` 构建的日志器被 `LoggerManager` 强持有，要停止 worker 或确保落盘得先 `drop(name)`

这三条都写在 README 里，没藏着。

## 许可

MIT。
