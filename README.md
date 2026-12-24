# gos

**Scientific Way to Search Website For People Of Chinese Mainland**

## 简介

`gos`（`org.qings2329:gos`）是基于 Spring Boot 2.3.5 的 Java Web 项目，以 WAR 包形式构建，包含搜索 Servlet、WebSocket 示例、JSP/Thymeleaf 页面以及若干 Java 学习示例。

应用入口为 `src/main/java/com/App.java`，启用了 Apollo 配置中心（`@EnableApolloConfig`）与 Servlet 组件扫描（`@ServletComponentScan`）。

## 环境要求

- JDK 8+
- Maven 3.x

## 构建与运行

```bash
mvn clean package
mvn spring-boot:run
```

也可将 `target/gos-1.0.war` 部署到外部 Servlet 容器（如 Tomcat）。

> 注：项目由 Spring Boot 2.3.5 管理的 Lombok 1.18.12 在 JDK 9+ 上可能需要额外的 `--add-exports` 参数才能完成注解处理；推荐使用 JDK 8 构建。

## 配置

- `src/main/resources/application.properties`：MVC 视图前缀/后缀、隐藏方法过滤器等。
- `src/main/resources/logback-spring.xml`：INFO 级别日志，输出到控制台与按天滚动文件 `${catalina.base:-.}/logs/stdout_searcher.log`（嵌入式容器下默认写入 `./logs`）。
- Apollo 配置中心：通过 `@EnableApolloConfig` 接入。

## 文档

- `docs/welcome.html`：项目欢迎页（静态 HTML，可直接在浏览器打开）。

## 依赖安全更新

| 变更 | 说明 |
| --- | --- |
| 移除 `log4j:log4j:1.2.17`，日志改用 SLF4J / Logback | Log4j 1.x 已停止维护（CVE-2023-26464 等） |
| `net.sf.json-lib:json-lib:2.4` → `org.kordamp.json:json-lib-core:3.1.0` | 修复 CVE-2024-47855；3.x 包名为 `org.kordamp.json` |
| 移除 `commons-lang:commons-lang:2.6`，统一使用 `commons-lang3:3.18.0` | 修复 CVE-2025-48924 |
