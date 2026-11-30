---
layout: post
title: "OpenTelemetry 调用链原理深度剖析 —— 从埋点到 Span 树构造与上下文传播"
author: "Inela"
---

线上出了一个诡异的 bug：用户 A 的订单支付成功了，但库存没扣。你打开日志系统，发现 gateway、order、payment、inventory 四个服务的日志散落在四个地方，每一条都只是自己视角的片段，没有一条能告诉你"这一次请求到底经历了什么"。你多么希望有一根线，能把同一个请求在四个服务里的轨迹串起来——这根线，就是分布式调用链（Distributed Tracing）。

OpenTelemetry（以下简称 OTel）是这条线的事实标准。本文以 Java 为例，先讲怎么用（手动埋点 + Spring Boot 3 自动埋点），再逐层拆开它的底层实现：调用链树是怎么构造出来的、Context 和 Baggage 是如何跨进程传递的、进程内 HTTP 进出又是怎么被埋上的点。

---

## 一、为什么需要分布式调用链

### 1.1 单体时代到微服务时代

单体应用里，一次请求从头到尾都在一个进程内。出了 bug，看一行堆栈、翻一段日志，基本能定位。微服务化之后，一次下单可能要经过：

```
用户 ──▶ gateway ──▶ order ──▶ payment ──▶ inventory
                        │
                        └──▶ 用户中心（查会员等级）
```

一次请求跨了 4~5 个服务、若干个中间件。任何一个环节慢、报错、或数据不一致，你面对的都是"四个服务四份日志"，没有全局视角。

### 1.2 传统手段的局限

| 手段 | 能回答的问题 | 回答不了的问题 |
|------|-------------|---------------|
| 单服务日志 | 我这个服务里发生了什么 | 这次请求在别的服务里怎么了 |
| 指标监控（Metrics） | QPS 多少、P99 多慢 | 具体是**哪一次**请求慢、慢在**哪个方法** |
| 全链路压测日志 | 压测时段整体情况 | 生产环境某个特定用户的某次请求 |

分布式调用链要回答的正是那个补上的空位：**给一次跨服务的请求，画出它完整的、带时间轴的、可逐层下钻的执行路径**。

### 1.3 三个核心概念（先建立直觉）

第一次接触 OTel 会被一堆名词砸晕，其实核心只有三个：

- **Trace（一条链）**：一次分布式请求的完整轨迹，用全局唯一的 `traceId` 标识。
- **Span（链上的一个节点）**：一次具体操作（一次 HTTP 调用、一次 DB 查询、一段业务逻辑），用全局唯一的 `spanId` 标识，并记录自己的父 Span（`parentSpanId`）。
- **SpanContext（节点的"身份证"）**：Span 的不可变身份信息（traceId、spanId、采样标志等），是跨进程传递的最小单元。

后文会逐字节拆解它们。先记住一句话：**一条 Trace 本质上就是"带着同一个 traceId 的一串 Span，靠 parentSpanId 串成的一棵树"**。

---

## 二、OpenTelemetry 是什么

### 2.1 从 Google Dapper 到 OTel

调用链的思想并非新事物。2010 年 Google 发表论文《Dapper, a Large-Scale Distributed Systems Tracing Infrastructure》，首次系统性地描述了"分布式追踪"的架构：埋点 → 采样 → 聚合 → 存储 → 展示。此后社区涌现出多个实现：

```
2010  Google Dapper 论文（思想源头）
        ↓
2012  Zipkin（Twitter 开源）
        ↓
2015  OpenTracing（标准化 API，只定义接口不定义实现）
2017  OpenCensus（Google 主导，API + 实现 + 采集器一体）
        ↓
2019  OpenTracing + OpenCensus 合并 ──▶ OpenTelemetry（CNCF 孵化，现在已毕业）
```

OTel 不是又一个"追踪系统"，而是一套**可观测性标准**：它定义了 API、SDK、采集协议（OTLP）和数据模型，让"埋点"这件事与后端存储（Jaeger / Zipkin / Grafana Tempo / 商业 APM）彻底解耦。

### 2.2 OTel 的体系全景

```
┌──────────────────────────────────────────────────────────────┐
│                        你的 Java 应用                          │
│                                                              │
│   ┌────────────┐    ┌────────────┐    ┌───────────────────┐  │
│   │    API     │    │    SDK     │    │  自动埋点(javaagent)│  │
│   │  Tracer    │───▶│ SpanProcessor│──▶│  ByteBuddy 字节码   │  │
│   │  Context   │    │ Exporter    │    │  增强             │  │
│   └────────────┘    └─────┬──────┘    └───────────────────┘  │
└───────────────────────────┼───────────────────────────────────┘
                            │ OTLP (gRPC 4317 / HTTP 4318)
                            ▼
                  ┌─────────────────────┐
                  │  OTel Collector      │  ← 接收、处理、转发（可省略）
                  └──────────┬──────────┘
                             ▼
              ┌──────────────┼───────────────┐
              ▼              ▼               ▼
          Jaeger          Zipkin         Grafana Tempo
```

几个关键角色，后文会反复出现：

- **`TracerProvider`**：Tracer 的工厂，持有配置（采样器、SpanProcessor、Resource）。
- **`Tracer`**：埋点入口，`spanBuilder()` 创建 Span。
- **`Span`**：一次操作的记录。
- **`SpanProcessor`**：Span 生命周期的钩子（onStart / onEnd）。
- **`SpanExporter`**：把 Span 发出去（OTLP / Zipkin / 控制台打印）。
- **`Context`**：进程内"当前 Span / Baggage"的隐式载体。
- **`Propagator`**：跨进程注入（Inject）/ 提取（Extract）上下文。

### 2.3 三大信号，本文只谈 Trace

OTel 覆盖三类数据（三大信号）：**Trace（调用链）、Metrics（指标）、Logs（日志）**，三者可相互关联（比如把 traceId 打进日志）。本文聚焦 Trace——它是理解另外两者的基础。

---

## 三、快速上手：Java 怎么用

先不纠结原理，跑起来最重要。这一节从"裸 API 手动埋点"到"Spring Boot 3 自动埋点"，由简到繁。

### 3.1 手动埋点：裸 OTel SDK

引入依赖（以 Maven 为例，OTel 2.x）：

```xml
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-api</artifactId>
    <version>1.41.0</version>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-sdk</artifactId>
    <version>1.41.0</version>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
    <version>1.41.0</version>
</dependency>
```

一个完整的埋点示例：

```java
import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.api.common.AttributeKey;
import io.opentelemetry.api.common.Attributes;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.api.trace.propagation.W3CTraceContextPropagator;
import io.opentelemetry.context.propagation.ContextPropagators;
import io.opentelemetry.context.propagation.TextMapPropagator;
import io.opentelemetry.sdk.OpenTelemetrySdk;
import io.opentelemetry.sdk.resources.Resource;
import io.opentelemetry.sdk.trace.SdkTracerProvider;
import io.opentelemetry.sdk.trace.export.BatchSpanProcessor;
import io.opentelemetry.exporter.otlp.trace.OtlpGrpcSpanExporter;

public class ManualTracingDemo {

    public static void main(String[] args) {
        // 1. Exporter：把 Span 通过 OTLP/gRPC 发给 Collector
        OtlpGrpcSpanExporter exporter = OtlpGrpcSpanExporter.builder()
                .setEndpoint("http://localhost:4317")
                .build();

        // 2. SdkTracerProvider：持有采样器、Processor、服务名
        SdkTracerProvider tracerProvider = SdkTracerProvider.builder()
                .addSpanProcessor(BatchSpanProcessor.builder(exporter).build())
                .setResource(Resource.getDefault().merge(
                        Resource.create(Attributes.of(
                                AttributeKey.stringKey("service.name"), "demo-service"))))
                .build();

        // 3. 组装 OpenTelemetry 实例，注册 Propagator（跨进程传播要用）
        OpenTelemetry openTelemetry = OpenTelemetrySdk.builder()
                .setTracerProvider(tracerProvider)
                .setPropagators(ContextPropagators.create(
                        TextMapPropagator.composite(
                                W3CTraceContextPropagator.getInstance())))
                .build();

        // 4. 拿到 Tracer
        Tracer tracer = openTelemetry.getTracer("demo-instrumentation", "1.0.0");

        // 5. 开一个 Span
        Span span = tracer.spanBuilder("doWork").startSpan();
        try (var scope = span.makeCurrent()) {      // 把 span 设为"当前"，绑定当前线程
            span.setAttribute("user.id", "10086");
            span.addEvent("开始处理订单");

            doChildWork(tracer);                    // 内部再开子 Span，自动成为 doWork 的子
        } finally {
            span.end();                             // 结束 Span
        }
    }

    private static void doChildWork(Tracer tracer) {
        Span child = tracer.spanBuilder("queryInventory").startSpan();
        try (var scope = child.makeCurrent()) {
            child.setAttribute("db.statement", "SELECT stock FROM inventory WHERE id=?");
            // ... 查询数据库
        } finally {
            child.end();
        }
    }
}
```

几个关键点，先记住它们的名字（原理都在后文）：

- `span.makeCurrent()`：把当前 Span 放进 `Context` 并绑定到当前线程，返回一个 `Scope`，用 try-with-resources 保证自动归还。
- `setAttribute` / `addEvent`：给 Span 挂业务数据。
- `BatchSpanProcessor`：Span 不是立刻发出去的，而是攒一批、异步批量导出。

### 3.2 自动埋点：Spring Boot 3 + RestTemplate

Spring Boot 3 里最常见的接入方式是 **Micrometer Tracing + OTel 桥接**。Spring 用自己统一的 `Observation` 抽象来做可观测性，再通过 `micrometer-tracing-bridge-otel` 把底层实现接到 OTel 上。

依赖：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<!-- Micrometer Tracing 抽象 + OTel 桥 -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<!-- OTLP 导出器 -->
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

配置（`application.yml`）：

```yaml
management:
  tracing:
    sampling:
      probability: 1.0          # 全量采样，生产环境按需调低
  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces   # OTLP/HTTP
```

写一个 Controller，里面用 `RestTemplate` 调用下游：

```java
import io.micrometer.tracing.Tracer;
import io.micrometer.tracing.Span;
import org.springframework.boot.web.client.RestTemplateBuilder;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.client.RestTemplate;

@RestController
public class OrderController {

    private final Tracer tracer;                 // Micrometer 的 Tracer（底层桥接到 OTel）
    private final RestTemplate restTemplate;

    public OrderController(Tracer tracer, RestTemplateBuilder builder) {
        this.tracer = tracer;
        this.restTemplate = builder.build();     // 自动带上观察拦截器
    }

    @GetMapping("/api/order/{id}")
    public String getOrder(@PathVariable String id) {
        Span span = tracer.currentSpan();        // 拿到当前请求的 SERVER Span
        if (span != null) {
            span.tag("order.id", id);            // 打业务标签
        }
        // 这个 RestTemplate 调用会自动生成一个 CLIENT Span
        return restTemplate.getForObject("http://payment-service/pay/" + id, String.class);
    }
}
```

就这么点代码，你就能在 Jaeger / Tempo 里看到这样的调用链：

```
GET /api/order/{id}   (SERVER, order-service)
  └── POST /pay/{id}  (CLIENT, order-service 发出)
        └── POST /pay/{id}  (SERVER, payment-service)
```

**为什么 `RestTemplate` 会自动埋点？** 因为用 `RestTemplateBuilder` 构建时会自动注入一个 `ObservationClientHttpRequestInterceptor` 拦截器；进站请求则被 MVC 的 `ServerHttpObservationFilter` 拦截。这一整条链的底层原理，正是第六章要拆开的内容。

> 注意区分两个 `Tracer`：`io.micrometer.tracing.Tracer` 是 Spring 的抽象，`io.opentelemetry.api.trace.Tracer` 是 OTel 的 API。Spring Boot 3 里你直接注入的是前者，它内部委托给后者。本文后面讲原理时用的是 OTel 原生 API，因为它们是一一对应的。

### 3.3 另一种自动埋点：javaagent 零代码

如果你连配置类都不想写，可以用 OTel 官方 Java Agent，在启动命令加一行，即可对大量流行框架（Servlet、Spring MVC、RestTemplate、HttpClient、JDBC、Redis、Kafka……）自动埋点：

```bash
java -javaagent:opentelemetry-javaagent.jar \
     -Dotel.service.name=order-service \
     -Dotel.traces.exporter=otlp \
     -Dotel.exporter.otlp.endpoint=http://localhost:4317 \
     -jar app.jar
```

它的底层是 **ByteBuddy 字节码增强**：在类加载时修改字节码，往关键方法里织入埋点逻辑。第六章会展开。

---

## 四、Span 与调用链树是如何构造的

这是最核心的一节。上一节你"用"出了调用链，这一节回答"它到底是怎么来的"。

### 4.1 Span 的数据结构拆解

一个 Span 落盘后（以 OTLP 数据模型为例）大致长这样：

```json
{
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "spanId": "00f067aa0ba902b7",
  "parentSpanId": "4bf92f3577b34da6",     // 父 Span，根 Span 没有这个字段
  "name": "POST /pay/{id}",
  "kind": "CLIENT",
  "startTimeUnixNano": 1700000000000000000,
  "endTimeUnixNano": 1700000000000123000,
  "status": { "code": "OK" },
  "attributes": { "http.method": "POST", "http.status_code": 200 },
  "events": [ { "name": "开始扣款", "timeUnixNano": 1700000000000045000 } ]
}
```

逐字段解读：

| 字段 | 含义 | 备注 |
|------|------|------|
| `traceId` | 属于哪条链 | 128 bit，全局唯一 |
| `spanId` | 我是谁 | 64 bit，全局唯一 |
| `parentSpanId` | 我爹是谁 | 靠它建立父子关系，串成树 |
| `name` | 这次操作叫什么 | 通常规范化为低基数，如 `GET /api/order/{id}` |
| `kind` | 这次操作的角色 | SERVER/CLIENT/INTERNAL/PRODUCER/CONSUMER |
| `start/endTimeUnixNano` | 时间戳 | 纳秒精度，用来算耗时、画甘特图 |
| `status` | 结果状态 | UNSET / OK / ERROR |
| `attributes` | 键值对标签 | 用于检索过滤，**不建议放高基数**（如 userId 全量值） |
| `events` | 带时间点的事件 | 一次性的日志点，如"开始扣款" |

### 4.2 父子关系：parentSpanId 是关键

Span 之间**没有对象引用**，父子关系完全靠 `parentSpanId` 这个字段。

- 根 Span（比如网关收到的第一个请求）没有 `parentSpanId`。
- 子 Span 的 `parentSpanId` 等于父 Span 的 `spanId`。

于是，只要把所有 `spanId`/`parentSpanId` 收集起来，就能拼出树：

```
                      traceId = 4bf9...4736（一条链）
                              │
              ┌───────────────┴───────────────┐
              │  Span A  SERVER  GET /api/order│  spanId=A   parentSpanId=∅
              └───────────────┬───────────────┘
                    ┌─────────┼─────────────┐
                    │         │             │
          ┌─────────┴───┐ ┌───┴─────────┐ ┌─┴──────────────┐
          │ Span B       │ │ Span C      │ │ Span D         │
          │ INTERNAL     │ │ CLIENT      │ │ INTERNAL       │
          │ 校验token     │ │ POST /pay   │ │ 查库存缓存      │
          │ spanId=B     │ │ spanId=C    │ │ spanId=D       │
          │ parent=A     │ │ parent=A    │ │ parent=A       │
          └─────────────┘ └──────┬──────┘ └────────────────┘
                                 │
                        ┌────────┴────────┐
                        │ Span E  SERVER   │  spanId=E  parent=C
                        │ POST /pay       │  （payment-service 上报）
                        └─────────────────┘
```

### 4.3 树是"事后拼出来"的，不是"实时连着的"

理解这一点至关重要：**没有任何一个服务持有整棵树**。

每个服务只负责记录发生在自己进程里的那些 Span，然后各自导出。order-service 导出 Span A/B/C/D，payment-service 导出 Span E。它们之间唯一的纽带是：

1. 同一个 `traceId`；
2. `parentSpanId` 指向关系（E 的 parent 是 C）。

后端（Collector → Jaeger/Tempo）收到所有服务的 Span 后，按 `traceId` 分组，再用 `spanId`/`parentSpanId` 重建父子关系，最终渲染出整棵树。

这就是为什么 `traceId` 和 `spanId` 必须**全局唯一**（用随机数或按时间+随机生成），也解释了为什么**上下文跨进程传递**（第五节）是整个机制的地基——没有它，payment-service 根本不知道"我该把 E 挂到 C 下面"。

### 4.4 SpanKind：一次操作的"身份"

`kind` 决定了这个 Span 在树里的语义角色，也决定了埋点框架该用什么策略：

| Kind | 含义 | 典型场景 |
|------|------|---------|
| `SERVER` | 我作为服务端接收请求 | 收到 HTTP 请求、收到 RPC 请求 |
| `CLIENT` | 我作为客户端发起请求 | 调下游 HTTP、发 RPC |
| `INTERNAL` | 纯内部操作 | 一段业务方法、一次本地计算 |
| `PRODUCER` | 我发送消息 | 往 Kafka 发一条消息 |
| `CONSUMER` | 我消费消息 | 从 Kafka 收一条消息 |

注意 SERVER 和 CLIENT 总是成对出现、跨进程呼应：order 里的 `CLIENT POST /pay` 和 payment 里的 `SERVER POST /pay` 是**同一次调用在两端的不同视角**，它们一父一子，正是靠跨进程传播串起来的。

### 4.5 Span 的生命周期：Processor 与 Exporter

`span.end()` 之后发生了什么？Span 不会自己飞出去，而是走一条处理链：

```
span.end()
    │
    ▼
SpanProcessor.onEnd(span)     ← 每个 Processor 都会被回调
    │
    ▼
BatchSpanProcessor            ← 攒批、异步、去重、限流
    │  （默认 5s 一个调度周期 / 队列上限 2048 / 批次 512）
    ▼
SpanExporter.export(batch)    ← OTLP / Zipkin / Logging
```

- **`SimpleSpanProcessor`**：`end()` 后同步立刻导出，适合测试，生产会拖慢业务线程。
- **`BatchSpanProcessor`**（默认）：把 Span 放进一个阻塞队列，后台线程定期批量导出。**埋点对业务几乎零侵入**，代价是进程崩溃时可能丢失最后一个批次的 Span（可配 `forceFlush` 兜底）。

`SpanProcessor` 还有一个 `onStart` 回调（默认不需要），后面讲"何时决定采样"会用到。

### 4.6 采样 Sampling：为什么不是每条都记

全量记录所有 Span 的存储成本极高。OTel 用采样控制记录比例：

- **`alwaysOn`**：全采（调试用）。
- **`alwaysOff`**：全不采（关掉追踪）。
- **`traceIdRatioBased`**：按比例随机采（比如 10%）。
- **`parentBased`**（默认）：**如果父 Span 被采样，则子 Span 一定被采样；如果父 Span 没被采样，则按配置的根采样策略决定**。

采样决策发生在根 Span 创建时（`SpanProcessor.onStart` / `Sampler.shouldSample`），决策结果写进 `SpanContext` 的 `traceFlags`（一个 bit，见 5.2），并**随上下文传播到下游**。这样整条链的采样决策是一致的——不会出现"上游采样了、下游没采，树断了半截"的情况。

---

## 五、Context 与 Baggage：上下文如何传递

这一节回答整个机制的地基问题：**一个进程里创建的 Span，它的 traceId 是怎么跑到下一个进程里去的？**

### 5.1 三个易混淆的东西：Span / SpanContext / Context

先厘清三个名字，很多人在这里栽跟头：

| 概念 | 是什么 | 类比 |
|------|--------|------|
| **Span** | 一次操作的完整记录（名字、时间戳、attributes、events……） | 一张完整的"行程单" |
| **SpanContext** | Span 的**不可变身份信息**（traceId/spanId/traceFlags/traceState） | 行程单的"单号" |
| **Context**（OTel 的） | 进程内**"当前 Span / 当前 Baggage"的隐式容器** | 一个随线程走的"便签本" |

关键区别：**跨进程传递的是 `SpanContext`（很小，几十字节），而不是整个 `Span`**。下游拿到的只是一张"单号"，再用这个单号新建属于自己的 Span。

而 `Context` 是进程内的机制，它解决"当前这段代码应该属于哪个 Span"的问题。你可以把它理解成加强版的 ThreadLocal：

```java
Span span = tracer.spanBuilder("doWork").startSpan();
try (Scope scope = span.makeCurrent()) {
    // 在这个作用域里，Context.current() 里挂着 span
    Span current = Span.current();       // == span
    Context ctx = Context.current();     // 里面包含 span 的 SpanContext + Baggage
}
// 离开作用域，Scope 关闭，Context 恢复为进入前的值
```

`Context` 是不可变的：任何"写入"都返回一个新的 Context，`makeCurrent()` 只是把新 Context 压入当前线程的 ContextStorage（默认是 ThreadLocal 实现）。

### 5.2 SpanContext 逐字节拆解

```
SpanContext
├── traceId     16 字节 = 128 bit   → 32 个十六进制字符
├── spanId       8 字节 = 64 bit    → 16 个十六进制字符
├── traceFlags   1 字节 = 8 bit     → bit0 = sampled（是否采样）
├── traceState   可选，厂商扩展键值对（最多 32 项、总长 ≤ 512 字符）
└── isRemote     布尔：这个上下文是本地产生的还是从别处提取来的
```

`traceId` 用 128 bit 而非更短，是为了避免海量 Span 下 id 冲突；`spanId` 用 64 bit 同理。**id 的生成不依赖中心协调**，每个服务本地随机生成即可保证全局唯一。

### 5.3 跨进程传播标准：W3C Trace Context

SpanContext 要跨进程，必须序列化成文本放进传输载体（HTTP 头、消息属性）。业界统一用的是 **W3C Trace Context** 标准，核心是一个 HTTP 头：

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  │                                  │                │
             │  │                                  │                └─ trace-flags（2 hex = 1 字节）
             │  │                                  │                   bit0=1 → 采样
             │  │                                  └─ parent-id / span-id（16 hex = 8 字节）
             │  └─ trace-id（32 hex = 16 字节）
             └─ version（固定 00）
```

逐段拆解：

- **version**：当前固定 `00`。
- **trace-id**：32 个十六进制字符，等于 16 字节。注意 W3C 规定 trace-id **不能全为 0**。
- **parent-id**：16 个十六进制字符，等于 8 字节。这里叫 parent-id，是因为对于"接收方"来说，这个 id 是它的父 Span 的 id。
- **trace-flags**：2 个十六进制字符，1 个字节。bit0（最低位）= sampled，`01` 表示"这条链被采样了，请继续记录"。

对应还有一个可选头 `tracestate`，供多个厂商在同一个 traceparent 上追加自己的状态（形如 `vendor1=opaqueValue,vendor2=opaqueValue`），普通业务基本用不到。

### 5.4 Baggage：业务级上下文的透传

`traceparent` 只能带"身份信息"，但业务上常常需要跨服务透传**自己的数据**——比如当前登录的 userId、租户 ID、灰度标识。这就是 **Baggage** 的用途。

Baggage 是 W3C 的另一个标准，序列化在 HTTP 头上：

```
baggage: userId=10086,tenantId=t-001,gray=canary
```

- 值需要 URL 编码（含特殊字符时）；
- 可以带元数据：`userId=10086;type=string`；
- 规范建议总大小控制在 **8KB** 以内（不同实现有不同限制）。

Baggage 与 Span attribute 的区别：

| | Baggage | Span attribute |
|---|---|---|
| 是否跨进程传播 | **是**，随请求头透传 | 否，只在本进程的 Span 上 |
| 生命周期 | 跟随整条链，每个下游都能读写 | 跟随单个 Span |
| 典型用途 | userId、租户、灰度开关、trace 级别的业务开关 | 检索、过滤、展示用的标签 |

Java API 用法：

```java
import io.opentelemetry.api.baggage.Baggage;

// 写入 Baggage（不可变，storeInContext 返回新 Context）
Baggage baggage = Baggage.builder()
        .put("userId", "10086")
        .put("tenantId", "t-001")
        .build();
try (Scope scope = baggage.makeCurrent()) {
    // 在这个作用域里，Baggage.current() 能读到上面两个键
}

// 读取 Baggage
String userId = Baggage.current().getEntryValue("userId");
```

**Baggage 的两个大坑**：

1. **性能与成本**：Baggage 会随每一次下游调用序列化进请求头，越大越慢；别把大对象塞进去。
2. **安全**：Baggage 会明文透传到所有下游，**千万不要放密码、token、身份证号等敏感信息**。

### 5.5 传播机制：Inject 与 Extract

跨进程传播由 `Propagator` 完成，它只有两个核心动作：

- **Extract（提取）**：从请求头解析出 `traceparent`，重建 `SpanContext`，放进一个新的 `Context`。
- **Inject（注入）**：从当前 `Context` 里取出 `SpanContext`（和 Baggage），序列化成 `traceparent`（和 `baggage`）写进请求头。

```
[发送方]                                    [接收方]
Context.current()                          HttpServletRequest
  └─ SpanContext(traceId,spanId,...)          │
        │                                     ▼
        │  Inject                     Extract（解析 traceparent）
        ▼                                     │
  traceparent / baggage 请求头 ──── 网络 ────▶ 重建 SpanContext
                                              │
                                              ▼
                                     Context.current()（含父 SpanContext）
```

两个动作的代码形态（第六章会给出完整可运行版本）：

```java
// Inject：context → 请求头
propagator.inject(Context.current(), httpHeaders, setter);

// Extract：请求头 → context
Context extracted = propagator.extract(Context.current(), request, getter);
```

`ContextPropagators` 通常是 `W3CTraceContextPropagator`（管 traceparent）和 `W3CBaggagePropagator`（管 baggage）的**组合（composite）**，一次 inject/extract 同时处理两类头。

---

## 六、进程内 HTTP 进出如何埋点

理论铺垫完毕，这一节把它们串起来，回答最初的问题：**一个 HTTP 请求进来、一个 HTTP 请求出去，埋点具体发生在哪、做了什么。**

### 6.1 自动埋点的引擎：javaagent + ByteBuddy

自动埋点（无论是 javaagent 还是 Spring Boot 的依赖式自动配置）本质上都是在**关键类的方法前后插入埋点代码**。javaagent 走字节码增强，在类加载时用 ByteBuddy 改写字节码，把"创建 Span、注入/提取头"的逻辑织进目标方法：

```
类加载时
   │
   ▼
ByteBuddy 匹配目标类/方法（如 HttpServlet.service、RestTemplate.doExecute）
   │
   ▼
改写字节码：方法入口织入"Extract + 创建 SERVER Span + makeCurrent"
            方法出口织入"设置 status + end Span"
```

Spring Boot 3 走的是另一条更"Java"的路：它不用改字节码，而是**靠框架本身就有的扩展点**（Servlet Filter、`ClientHttpRequestInterceptor`）注册拦截器。下面分别看进出两个方向。

### 6.2 入站埋点：HTTP 请求进来时

以 Spring MVC 为例，入站请求经过的关键路径是：

```
HTTP 请求
   │
   ▼
ServerHttpObservationFilter（拦截所有进入 DispatcherServlet 的请求）
   │
   ├─ 1. Extract：从请求头解析 traceparent/baggage
   ├─ 2. 创建 SERVER Span（父 = 解析出的 SpanContext；无则视为根）
   ├─ 3. span.makeCurrent() 绑定当前线程
   │
   ▼
Controller 业务代码（此时 Span.current() 就是上面的 SERVER Span）
   │
   ▼
Filter 结束：设置 http.status_code、status，span.end()
```

用纯 OTel API 手动实现一遍这个 Filter，是理解它的最佳方式：

```java
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.SpanKind;
import io.opentelemetry.api.trace.StatusCode;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.context.Context;
import io.opentelemetry.context.Scope;
import io.opentelemetry.context.propagation.TextMapGetter;
import io.opentelemetry.context.propagation.TextMapPropagator;

import javax.servlet.*;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.Collections;

public class TracingFilter implements Filter {

    private final Tracer tracer;
    private final TextMapPropagator propagator;

    // 从 HttpServletRequest 读请求头
    private static final TextMapGetter<HttpServletRequest> GETTER =
            new TextMapGetter<>() {
                @Override
                public Iterable<String> keys(HttpServletRequest carrier) {
                    return Collections.list(carrier.getHeaderNames());
                }
                @Override
                public String get(HttpServletRequest carrier, String key) {
                    return carrier.getHeader(key);
                }
            };

    public TracingFilter(Tracer tracer, TextMapPropagator propagator) {
        this.tracer = tracer;
        this.propagator = propagator;
    }

    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest request = (HttpServletRequest) req;
        HttpServletResponse response = (HttpServletResponse) res;

        // 1. Extract：请求头 → 父 Context
        Context parentCtx = propagator.extract(Context.current(), request, GETTER);

        // 2. 创建 SERVER Span，挂在解析出的父 Context 下
        Span span = tracer.spanBuilder(request.getMethod() + " " + request.getRequestURI())
                .setSpanKind(SpanKind.SERVER)
                .setParent(parentCtx)
                .startSpan();

        // 3. 绑定当前线程
        try (Scope scope = span.makeCurrent()) {
            span.setAttribute("http.method", request.getMethod());
            span.setAttribute("http.url", request.getRequestURI());
            try {
                chain.doFilter(req, res);                    // 业务处理
                span.setAttribute("http.status_code", response.getStatus());
            } catch (Exception e) {
                span.recordException(e);
                span.setStatus(StatusCode.ERROR);
                throw e;
            }
        } finally {
            span.end();
        }
    }
}
```

要点：

- **`setParent(parentCtx)`**：如果请求头里有 `traceparent`，parentCtx 就含上游的 SpanContext，新 Span 自动成为它的子，整条链就连起来了；如果没有（比如这是网关的入口请求），parentCtx 是空 Context，新 Span 就是**根 Span**。
- 业务代码里任何 `tracer.spanBuilder(...)` 新建的 Span，默认父就是当前 Span，自然挂到树里。
- 根 Span 的 `spanId` 会作为 `parent-id` 写进后续下游调用的 `traceparent` 头——**"我这个 Span 是别人的爹"这件事，是在发起下游调用时发生的**，见 6.3。

### 6.3 出站埋点：HTTP 请求发出去时

出站方向正好是入站的镜像。`RestTemplate` 提供了 `ClientHttpRequestInterceptor` 扩展点，Spring Boot 3 里 `RestTemplateBuilder` 自动注入的 `ObservationClientHttpRequestInterceptor` 就做这些事。手动实现一遍：

```java
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.SpanKind;
import io.opentelemetry.api.trace.StatusCode;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.context.Context;
import io.opentelemetry.context.Scope;
import io.opentelemetry.context.propagation.TextMapPropagator;
import org.springframework.http.HttpRequest;
import org.springframework.http.client.ClientHttpRequestExecution;
import org.springframework.http.client.ClientHttpRequestInterceptor;
import org.springframework.http.client.ClientHttpResponse;
import org.springframework.util.MultiValueMap;

import java.io.IOException;

public class TracingClientHttpRequestInterceptor implements ClientHttpRequestInterceptor {

    private final Tracer tracer;
    private final TextMapPropagator propagator;

    public TracingClientHttpRequestInterceptor(Tracer tracer, TextMapPropagator propagator) {
        this.tracer = tracer;
        this.propagator = propagator;
    }

    @Override
    public ClientHttpResponse intercept(HttpRequest request, byte[] body,
                                        ClientHttpRequestExecution execution) throws IOException {
        // 1. 创建 CLIENT Span，父 = 当前线程的 Context（即上文的 SERVER Span）
        Span span = tracer.spanBuilder(request.getMethod() + " " + request.getURI())
                .setSpanKind(SpanKind.CLIENT)
                .startSpan();

        try (Scope scope = span.makeCurrent()) {
            // 2. Inject：把当前 Context（traceparent + baggage）写进请求头
            propagator.inject(Context.current(), request.getHeaders(),
                    (MultiValueMap<String, String> carrier, String key, String value) ->
                            carrier.set(key, value));

            span.setAttribute("http.method", request.getMethod().name());
            span.setAttribute("http.url", request.getURI().toString());

            // 3. 真正发出请求
            ClientHttpResponse response = execution.execute(request, body);

            span.setAttribute("http.status_code", response.getStatusCode().value());
            return response;
        } catch (Exception e) {
            span.recordException(e);
            span.setStatus(StatusCode.ERROR);
            throw e;
        } finally {
            span.end();
        }
    }
}
```

注册到 RestTemplate：

```java
@Bean
public RestTemplate restTemplate(Tracer tracer, TextMapPropagator propagator) {
    RestTemplate restTemplate = new RestTemplate();
    restTemplate.getInterceptors().add(
            new TracingClientHttpRequestInterceptor(tracer, propagator));
    return restTemplate;
}
```

把 6.2 的 Filter 和 6.3 的 Interceptor 一起装上，一个两跳的调用链就完整地串起来了：

```
[order-service]                              [payment-service]
TracingFilter                                TracingFilter
  ├─ extract(无 traceparent) → 根               ├─ extract(traceparent) → 父=Span C
  ├─ Span A: SERVER GET /api/order/{id}         ├─ Span E: SERVER POST /pay/{id}
  │                                              │   (spanId=E, parent=C)
  │  TracingClientHttpRequestInterceptor         │
  │   ├─ Span C: CLIENT POST /pay/{id}           │
  │   ├─ inject(traceparent: ...-spanId=C-01)    │
  │   └─ HTTP 调用 ──────────────────────────────▶
```

注意看 `traceparent` 里写的是什么：发送方把**自己的 CLIENT Span C 的 spanId** 写进了 `parent-id` 段。接收方 extract 后，新建的 SERVER Span E 的 `parentSpanId` 就等于 C 的 `spanId`。**于是两个服务各自的 Span，就通过"parent-id ↔ spanId"这个约定咬合在了一起**——这正是第四节说的"树是事后拼出来的"的物理基础。

### 6.4 关键难点：Context 跨线程传递

上面一切成立的前提是：`Context.current()` 在正确的线程上是正确的值。而 `Context` 默认存在 ThreadLocal 里，一旦你的代码开线程池做异步，上下文就会"断"：

```java
Span parent = Span.current();

executor.submit(() -> {
    // 危险！新线程的 Context 是空的，Span.current() 是 invalid
    tracer.spanBuilder("async-task").startSpan();  // 这个 Span 会成为新的根，链断了
});
```

正确做法是**显式传递 Context**：

```java
Context ctx = Context.current();

// 方式一：包住单个任务
executor.submit(ctx.wrap(() -> {
    tracer.spanBuilder("async-task").startSpan();  // 正确挂到父 Span 下
}));

// 方式二：包装整个线程池，一劳永逸
ExecutorService wrapped = Context.taskWrapping(executor);
wrapped.submit(() -> {
    tracer.spanBuilder("async-task").startSpan();  // 同样正确
});
```

`ctx.wrap(runnable)` 的原理很简单：执行前把 `ctx` `makeCurrent()`，执行完再 `close()` 归还。这也是为什么框架级埋点（如 Spring 的 `@Async`、各种线程池）必须专门处理 Context 传播——否则异步场景的调用链必然断掉。

---

## 七、总结与最佳实践

### 7.1 一句话本质

**一条 Trace = 带着同一个 traceId 的一串 Span，靠 parentSpanId 串成树；树的"续接"靠 W3C traceparent 头在进程间传递 SpanContext；业务数据的透传靠 Baggage。**

回看整条链的协作：

```
埋点(手动/自动) → 创建 Span(makeCurrent) → SpanProcessor 采样、攒批
    → Exporter 导出 → Collector → 后端按 traceId 聚合 → 靠 parentSpanId 拼树 → UI 展示
    上下文传递：extract(进站) / inject(出站) / Context.wrap(跨线程)
```

### 7.2 最佳实践

- **能自动不手动**：优先 javaagent 或 Spring Boot 自动配置，手动埋点只补业务关键片段（用 `@WithSpan` 或 `tracer.spanBuilder`）。
- **attribute 要克制**：只放低基数、可检索的标签；高基数/大字段（完整 SQL、大 JSON）会撑爆存储、拖慢查询。
- **Baggage 别滥用**：只放轻量、非敏感的业务标识；密码、token 绝对不进 Baggage。
- **异步必传 Context**：线程池要么用 `Context.taskWrapping`，要么 `ctx.wrap()`；否则链会静默断开。
- **采样要统一**：用默认的 `parentBased`，保证整条链采样决策一致，别在中间服务乱改采样策略。

### 7.3 常见坑

| 现象 | 根因 |
|------|------|
| 调用链到某个服务就断了 | 该服务没做 extract，或异步线程没传 Context |
| 树里出现了两个"根" | 异步线程开了新 Span 但没继承父 Context |
| 上游采样了、下游没有 Span | 下游覆盖了采样策略，或 traceparent 头被网关/代理剥掉 |
| traceId 全是 0 / 相同 | 有服务用了不合规的 traceparent，或 extract 失败回退成根 |

---

理解了这些，你再看 Jaeger 里那棵树，看到的就不再是一堆花花绿绿的水滴，而是一条条 `parentSpanId` 咬合而成的、跨越进程边界的因果链。
