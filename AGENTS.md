# FlashFlow

面向巨量广告代理商的企业内部 BPM 系统。后端模块化单体，技术栈 JDK 25 / Spring Boot 4 / Flowable 8 / MyBatis / MySQL 8 / Redis 8 / RocketMQ / XXL-JOB；前端 Vue 3 + Element Plus + TypeScript。

## 文档规范

写任何文档、Issue 正文或注释前，先读 [document-conventions.md](./document-conventions.md)。

五条硬规则：

1. 正文以中文为主，技术术语用英文（`tenant`、`idempotency`、`snapshot`、`BPMN`）。
2. 业务术语以 [产品概览](./docs/product/product-overview.md) 第 2 章为唯一权威，不自造同义词。广告币、打款额、消耗额三个口径不得混用。
3. 标题必须编号：`# 1.` → `## 1.1` → `### 1.1.1`。文档标题写在文档头的引用块里，不占 H1。
4. 金额必须注明口径（人民币 / 广告币），政策是乘数不是百分比。
5. 文件名、目录名使用英文（文档 kebab-case，Java/Vue 用 PascalCase），禁止中文与拼音。

## 当前阶段

设计阶段，逐项讨论并沉淀文档，不做业务代码。议题见 GitHub Issues（里程碑 M0）。
