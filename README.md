<div align="center">

# ING

**LLM 推理网关 / 存储引擎 / RPC 框架 · C++20**

流水不争先，争的是滔滔不绝。

![](https://readme-typing-svg.demolab.com/?lines=LLM%20%E6%8E%A8%E7%90%86%E7%BD%91%E5%85%B3%20InferGate;LSM-Tree%20%E5%AD%98%E5%82%A8%E5%BC%95%E6%93%8E%20MiniKV;epoll%20Reactor%20RPC%20%E6%A1%86%E6%9E%B6;%E4%BB%A4%E7%89%8C%E6%A1%B6%20%C2%B7%20GOAWAY%20%C2%B7%20TSan\&font=JetBrains%20Mono\&color=808080\&width=460\&height=26\&pause=1400\&size=15)



[![C++20](https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white)](https://en.cppreference.com)
[![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://www.kernel.org)
[![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)](https://cmake.org)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)](https://github.com/features/actions)

</div>

---

<div align="center">

![](https://readme-typing-svg.demolab.com/?lines=Flowing%20water%20never%20races%20to%20be%20first%20%E2%80%94;it%20races%20to%20flow%20on%2C%20endless%20and%20unbroken.&font=Fira%20Code&weight=600&size=24&duration=3200&pause=800&color=58A6FF&vCenter=true&width=820&height=90)

</div>

## 🛠️ 技术栈

- **C++20**：RAII、移动语义、智能指针、模板、协程（`Task<T>`）、并发编程。
- **存储引擎**：LSM-Tree、WAL、MemTable、SSTable、Compaction、MVCC、Bloom Filter、BlockCache。
- **网络与 RPC**：epoll Reactor、TCP、二进制协议、连接池、超时与重试、服务端过载保护。
- **工程验证**：CMake、Ninja、ASan / UBSan / TSan、libFuzzer、故障注入、soak test、基准测试。

## 🚀 项目实践

### [InferGate — C++20 LLM 推理网关](https://github.com/AIYING6/InferGate)

OpenAI 兼容的 LLM 推理网关，基于同仓库自研的 **NebulaRPC** 运行时。核心不是反向代理，而是**把每个请求路由到已持有其最多 KV 前缀的后端**，并在后端故障、客户端取消时保持正确。

- **前缀缓存感知调度**：提示渲染为 64 字节块链（FNV-1a），按连续前缀亲和度打分；真实 llama.cpp 双后端下，冷→热网关 TTFT **757 → 175 ms**。
- **瓶颈消除实测**：后端 HTTP 通道 1 → 4，吞吐 **9.93 → 39.77 req/s**（p99 1644 → 405 ms）；Redis 移出 Reactor 线程，**47.65 → 192.25 req/s**、连接 100 → 4。
- **可靠性**：Redis 跨实例幂等（租约/重放缓存双 TTL）+ 分布式限流、SSE 流式转发、SIGTERM 优雅排空、慢客户端背压与取消传播。
- **验证**：NebulaRPC 30 分钟故障注入 soak —— **1600 万次调用、80,926 次连接击杀、0 失败**；CI 覆盖 ASan/UBSan/TSan、libFuzzer、clang-tidy。

`C++20` · `epoll Reactor` · `LLM Inference` · `前缀缓存` · `Redis` · `SSE`

### [MiniKV — C++20 LSM-Tree 存储引擎](https://github.com/AIYING6/My_Mini-KV)

单机 KV 存储引擎，打通 WAL → MemTable → SSTable → 分层 Compaction 的完整写路径，并在每层做可测量的优化。

- **写路径**：分段 CRC WAL、Arena-backed SkipList MemTable、后台 Flush、Manifest/Version 管理、分层 Compaction。
- **读性能**：L0 候选 + L1+ 范围查找，500 张 SSTable 下点查 **28,437 → 1,062,333 reads/s**。
- **稳定性**：6 小时 soak —— **52.6 亿次读 / 4.26 亿次写，0 失败**，Flush/Close/Reopen 后与参考模型精确一致。
- **与 RocksDB 同机对比**：fillseq 0.818、fillrandom 0.705、readrandom 0.439、overwrite 0.772、scan 0.292（同机吞吐比）。

`C++20` · `LSM-Tree` · `MVCC` · `Bloom Filter` · `Compaction` · `Zstd`

### [My_Mini_RPC — Linux C++20 RPC 框架](https://github.com/AIYING6/My_Mini-RPC)

基于 epoll Reactor 的 RPC 框架，重点不在"能跑通"，而在**故障和过载下不塌**：连接中断、重试风暴、慢消费者、优雅下线。

- **网络层**：`EventLoop` / `Channel` / `Poller`（epoll）、eventfd 唤醒、timerfd 定时器、`Buffer`（readv + 栈上空间）。
- **可靠性**：幂等重试（指数退避 + ±20% 抖动）、gRPC 风格令牌桶 `RetryThrottler` 防重试风暴、服务端 admission 过载保护、GOAWAY 优雅排空。
- **验证**：ASan / UBSan / TSan + libFuzzer + 30 分钟故障注入 soak。

`C++20` · `epoll` · `Reactor` · `RPC` · `连接池` · `令牌桶` · `TSan`

## 🎓 教育背景

- 硕士在读 · 计算机科学与技术

## 📫 联系我

- Email：[227223401@qq.com](mailto:227223401@qq.com)
- 博客：[AIYING6.github.io](https://github.com/AIYING6/AIYING6.github.io)
- 方向：C++ 后端 / 基础架构
