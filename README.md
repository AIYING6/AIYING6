<div align="center">

# ING

**存储引擎 / RPC 框架 / C++20**

一个写底层基础软件的人。相信基准数据，不相信形容词。

![](https://readme-typing-svg.demolab.com/?lines=LSM-Tree%20%E5%AD%98%E5%82%A8%E5%BC%95%E6%93%8E;epoll%20Reactor%20RPC%20%E6%A1%86%E6%9E%B6;MVCC%20%C2%B7%20Bloom%20Filter%20%C2%B7%20Compaction;%E4%BB%A4%E7%89%8C%E6%A1%B6%20%C2%B7%20GOAWAY%20%C2%B7%20TSan&font=JetBrains%20Mono&color=808080&width=460&height=26&pause=1400&size=15)

[![C++20](https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white)](https://en.cppreference.com)
[![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://www.kernel.org)
[![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)](https://cmake.org)

</div>

---

## 两个项目，一个关注点

我在意的是同一件事：**软件在压力和故障下的真实表现**。写路径的每一层、连接断开后的每一个决定，都应该有测试、基准或 soak 报告背书——否则就只是"能跑"。

<table>
<tr>
<td width="50%" valign="top">

### [MiniKV](https://github.com/AIYING6/My_Mini-KV)
C++20 单机 LSM-Tree 存储引擎

```
500 张 SSTable 点查
28,437 ──▶ 1,062,333 reads/s
        （37 倍）

6 小时 soak
5,262,905,251 reads
  425,813,950 writes
            0 failures
```

- 分段 CRC WAL，断尾自动修复、CRC 错误拒绝打开
- MVCC 快照 + 正反向范围扫描
- 16 分片 LRU BlockCache，5 线程下 0.98M → 2.09M reads/s
- 可选 Zstd 块压缩：41.87 MB → 1.06 MB（高熵数据自动回退明文）
- 对比 RocksDB 同机吞吐比：fillseq 0.818 / fillrandom 0.705 / readrandom 0.439

</td>
<td width="50%" valign="top">

### [My_Mini_RPC](https://github.com/AIYING6/My_Mini-RPC)
Linux C++20 RPC 框架

```
连接半路断了
  ├─ 幂等调用 → 指数退避 ±20% 抖动重试
  └─ 非幂等   → 明确失败，绝不重发

重试风暴
  └─ gRPC 风格令牌桶 RetryThrottler

服务器过载
  └─ admission 拒新 + GOAWAY 排空旧活
```

- epoll Reactor：EventLoop / Channel / Poller，eventfd 唤醒，timerfd 定时
- 32 字节定长帧头二进制协议，增量解码，半帧保留
- 连接池 least-in-flight 选择 + 有界等待队列
- 无第三方运行时依赖，Metadata schema 从 .proto 生成
- ASan / UBSan / TSan + libFuzzer + 30 分钟故障注入 soak

</td>
</tr>
</table>

## 复现

两个项目都是零第三方运行时依赖，Linux + CMake 3.28 + Ninja + C++20 编译器即可构建：

```bash
# MiniKV
git clone https://github.com/AIYING6/My_Mini-KV && cd My_Mini-KV
bash scripts/quickstart.sh          # 或 cmake -S . -B build -G Ninja && cmake --build build

# My_Mini_RPC
git clone https://github.com/AIYING6/My_Mini-RPC && cd My_Mini-RPC
cmake -S . -B build -G Ninja && cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

所有基准数字的负载、配置、机器信息都记录在各仓库的 docs/ 下。**如果你跑出来和我不一致，以你的为准，然后开个 issue 告诉我。**

## 我在哪

在读硕士 · 计算机科学与技术 · 找 C++ 基础软件方向的实习

邮箱 `你的邮箱` · 博客 `你的博客地址`

---

<div align="center">

*"One accurate measurement is worth a thousand expert opinions."*
— Grace Hopper

</div>
