# OpenViking 索引说明

版本：v1.1（创建于 2026-12-09，同日更新：记录重复目录 blog_1 已删除）

## 索引位置

本项目已经导入到本机运行的 OpenViking 服务。服务地址是 http://127.0.0.1:1933，版本 0.5.6，认证方式是开发模式。项目对应的资源目录是 viking://resources/blog，导入时附加了检索标签 project=blog。

## 已索引的内容

- opencode.json：声明了 MCP 服务器（hugo）和 LSP 服务器（HTML、YAML、Markdown）的配置文件，2026-12-09 导入。
- docs/openviking-index.md：本说明文档，2026-12-09 导入。

## 常用命令

在项目范围内做语义检索：

```
ov find "查询问题" --uri viking://resources/blog
```

查看资源目录结构：

```
ov tree viking://resources/blog
```

读取某个文件的原文：

```
ov read viking://resources/blog/opencode.json
```

## 新增文件之后如何更新索引

往项目里新增文件之后，用下面的命令把单个文件追加到已有的资源目录：

```
ov add-resource <新文件的路径> --parent viking://resources/blog --tags project=blog
```

需要注意的一点：不要对整个项目文件夹重复执行 add-resource。2026-12-09 实测的结果是，对已经导入过的文件夹再次执行 add-resource 不会同步更新原有的 blog 目录，而是在 viking://resources 下面新建一个带数字后缀的重复目录（这次产生的是 blog_1）。如果要整体重建索引，需要先删除旧的 blog 目录再重新导入，删除操作要先征得用户同意。2026-12-09 经用户确认后，测试产生的 blog_1 重复目录已经删除，当前索引中只保留 blog 目录。