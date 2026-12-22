# Scoop 编程 skill

让 AI 助手结合 [Scoop](https://github.com/scoop-lang/scoop) 的示例、库声明和编译诊断，编写、调试和测试 `.scoop` 程序与 `Cone.toml` 项目。

## 安装

在要使用 skill 的项目根目录运行 [Skills CLI](https://github.com/vercel-labs/skills)，按提示选择 AI 助手。

```sh
npx skills add scoop-lang/scoop-programming-skill
```

要让 Codex 在所有项目中使用它，可以全局安装。

```sh
npx skills add scoop-lang/scoop-programming-skill --skill scoop-programming -a codex -g
```

如果已有本地仓库，直接传入仓库根目录。例如在目标项目中执行以下命令即可安装到当前项目。

```sh
npx skills add ~/repos/scoop-programming-skill -a codex
```

## 使用

编译和运行程序需要单独安装 [Scoop 工具链](https://github.com/scoop-lang/scoop/blob/main/scripts/distribution/README.md)。在 macOS 或 Linux 上用 `scoop --version` 确认命令可用，在 Windows 上用 `sco --version`。

需要查询项目依赖或已缓存库时，用 `scoop api --help` 检查是否有 `--project` 和 `--package`。这两个选项从 [scoop-api 0.1.1](https://github.com/scoop-lang/scoop-api#readme) 起提供。在支持独立子命令的工具链上可用 `scoop install scoop:scoop-api` 安装或更新，Windows 用 `sco install scoop:scoop-api`。

在 Codex 中可以这样开始任务。

> 使用 $scoop-programming 写一个统计文本行数的命令行程序，测试空文件和末行没有换行符的情况。

## 维护

修改 [SKILL.md](skills/scoop-programming/SKILL.md) 和按需读取的[参考资料](skills/scoop-programming/references/)。在仓库根目录运行 `npx skills add . --list` 应能发现 `scoop-programming`。涉及语言、库或工具用法的改动，按 [Scoop 编程材料更新工作流](https://github.com/scoop-lang/scoop/blob/main/docs/scoop-programming/UPDATE-WORKFLOW.md) 验证。

## 许可证

可选用 [MIT](LICENSE-MIT) 或 [Apache-2.0](LICENSE-APACHE)。
