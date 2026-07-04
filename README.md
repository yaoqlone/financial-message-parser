<div align="center">

# 💰 Financial Message Parser (FMP)

### Lightweight, High Performance Financial Message Parsing SDK for Java

**让金融报文解析像 JSON 一样简单。**

[![Java](https://img.shields.io/badge/Java-8+-orange.svg)]()
[![Maven](https://img.shields.io/badge/Maven-3.x-blue.svg)]()
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)]()
[![Build](https://img.shields.io/badge/Build-Passing-brightgreen.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PR-Welcome-success.svg)]()

支持 **SWIFT MT**、**ISO 20022**、未来支持 **HVPS**、**财政支付** 等金融报文标准。

</div>

---

# ✨ Features

✅ 自动识别报文类型（Auto Detect）

✅ SWIFT MT103 Parser

✅ SWIFT MT103 Builder

✅ ISO 20022 pacs.008 Parser

✅ ISO 20022 pacs.008 Builder

✅ Java Object ⇆ Financial Message 双向转换

✅ 模块化设计

✅ 高性能

✅ 易扩展

---

# 🚀 Why FMP？

传统金融报文开发通常需要：

- 手写正则
- String.substring()
- XML 节点层层解析
- 大量 if/else
- 极易出错

FMP 提供统一 API：

```java
ParsedMessage message = processor.parse(rawMessage);
```

即可获得：

```
Raw Message
      │
      ▼
 Auto Detect
      │
      ▼
 SWIFT MT
 ISO20022
 HVPS
      │
      ▼
 Java Object
```

无需关心底层协议。

---

# 📦 Architecture

```
                     +----------------------+
                     |    Financial API     |
                     +----------+-----------+
                                |
                                ▼
                 +----------------------------+
                 | FinancialMessageProcessor  |
                 +-------------+--------------+
                               |
        +----------------------+----------------------+
        |                      |                      |
        ▼                      ▼                      ▼
   Swift Parser         ISO20022 Parser        Gov Parser
        |                      |                      |
        ▼                      ▼                      ▼
    Java Object          Java Object           Java Object
```

---

# 📦 Module Structure

```
financial-message-parser
│
├── fmp-core
│
├── fmp-common
│
├── fmp-swift-mt
│
├── fmp-iso20022
│
├── fmp-gov
│
└── fmp-facade
```

---

# 🚀 Quick Start

## Maven

```xml
<dependency>
    <groupId>com.fmp</groupId>
    <artifactId>fmp-facade</artifactId>
    <version>1.0.0</version>
</dependency>
```

---

## Parse Financial Message

```java
FinancialMessageProcessor processor =
        new FinancialMessageProcessor();

ParsedMessage result =
        processor.parse(rawMessage);

System.out.println(result.getType());
```

自动识别：

- MT103
- pacs.008
- （未来支持更多）

---

## Parse MT103

```java
MT103 mt103 = result.getAsMT103();

System.out.println(mt103.getSender());

System.out.println(mt103.getReceiver());

System.out.println(mt103.getAmount());
```

---

## Build MT103

```java
MT103 mt103 = new MT103();

...

String swift = new MT103Builder().build(mt103);
```

---

## Parse ISO20022

```java
Pacs008 pacs008 = result.getAsPacs008();

System.out.println(pacs008.getMessageId());

System.out.println(pacs008.getAmount());
```

---

## Build ISO20022

```java
String xml =
        new Pacs008Builder().build(pacs008);
```

---

# 📖 Supported Standards

| Standard | Message | Parse | Build | Status |
|-----------|----------|-------|--------|--------|
| SWIFT MT | MT103 | ✅ | ✅ | Stable |
| SWIFT MT | MT202 | 🚧 | 🚧 | Roadmap |
| SWIFT MT | MT940 | 🚧 | 🚧 | Roadmap |
| ISO20022 | pacs.008 | ✅ | ✅ | Stable |
| ISO20022 | pain.001 | 🚧 | 🚧 | Roadmap |
| ISO20022 | camt.053 | 🚧 | 🚧 | Roadmap |
| HVPS | CNAPS | 🚧 | 🚧 | Roadmap |
| Government | Treasury XML | 📝 | 📝 | Planned |

---

# ⚡ Performance

相比传统 XML / String 手工解析：

- 更少代码
- 更少 Bug
- 更好的可维护性

目标：

- 百万级报文解析
- 高吞吐
- 低 GC

---

# 💡 Use Cases

✔ 国际汇款

✔ 银行核心系统

✔ 支付平台

✔ 金融中台

✔ 清算中心

✔ 银企直连

✔ 财政支付

✔ 跨境支付

✔ 测试 Mock

---

# 🛠 Tech Stack

- Java 8+
- Maven
- JAXB
- Lombok
- JUnit5
- AssertJ

未来：

- Spring Boot Starter
- GraalVM Native
- Kotlin DSL

---

# 🗺 Roadmap

## v1.0

- [x] MT103 Parser
- [x] MT103 Builder
- [x] pacs.008 Parser
- [x] pacs.008 Builder

---

## v1.1

- [ ] MT202

- [ ] MT940

---

## v1.2

- [ ] pain.001

- [ ] camt.053

---

## v2.0

- [ ] HVPS

- [ ] CNAPS

- [ ] Government XML

- [ ] Spring Boot Starter

---

## v3.0

- [ ] Visual Message Designer

- [ ] Online Validation

- [ ] Message Diff

- [ ] Message Converter

---

# 🤝 Contributing

欢迎任何贡献！

```bash
Fork

↓

Create Branch

↓

Commit

↓

Push

↓

Pull Request
```

---

# 📄 License

Apache License 2.0

---

# 👨‍💻 Author

GitHub：

**@yaoqlone**

欢迎：

- Issue
- PR
- Feature Request

---

<div align="center">

## ⭐ Star History

如果这个项目对你有帮助，请点一个 Star ⭐

你的支持，是项目持续更新最大的动力。

</div>