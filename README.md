# @sws/cli

公司内部的 Quicktype CLI 工具，用于从 API URL 生成 TypeScript 类型定义。

![node](https://img.shields.io/badge/node-%3E%3D18-brightgreen)
![license](https://img.shields.io/badge/license-ISC-blue)

## 安装

```bash
npm i -g @sws/cli
```

或在项目内安装：

```bash
npm i -D @sws/cli
```

## 使用

安装后可直接使用命令：

```bash
sws-gen
```

无参数运行会进入交互模式，按提示输入：
- API URL
- 类型名称
- 保存路径

也可以通过 npx 直接运行（无需全局安装）：

```bash
npx sws-gen
npx sws-gen --version
npx sws-gen --help
```

也可以通过参数直接生成：

```bash
sws-gen -u https://example.com/api -n ApiTypes -p ./types
```

## 参数

- `-u, --url <url>` API URL 地址
- `-n, --name <name>` 生成的类型名称（默认：`ApiTypes`）
- `-p, --path <path>` 保存路径（默认：桌面或当前目录，取决于交互模式）

## 输出示例

生成后会在指定路径创建 `ApiTypes.ts`（以实际名称为准），并在终端预览类型内容。

## 环境要求

- Node.js 18+（使用内置 `fetch`）

## 许可证

ISC

## 变更记录

请查看 `package.json` 中的 `version` 字段作为版本参考。

## 发布流程

以下为基础发布步骤（如有内部规范，请以内部流程为准）：

1. 确保 `package.json` 中的 `version` 已更新
2. 执行 `npm publish`
