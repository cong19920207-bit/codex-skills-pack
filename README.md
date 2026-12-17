# Codex Skills Pack

[下载 88 个技能的完整 ZIP](https://github.com/cong19920207-bit/codex-skills-pack/releases/download/v2026.12.17/codex-skills-88-20261217-public.zip) · [查看发布页](https://github.com/cong19920207-bit/codex-skills-pack/releases/latest)

请下载发布附件。仓库源码压缩包仅含说明。

SHA-256  `50db58a3b3ea89b70cab3be670c49e1df8d032c0322dbc194e20788da026bf0e`


共 88 项，包含配套资源及原有调用配置，其中 9 项仅限显式调用。不含系统技能、插件、账号、全局设置或对话历史。

## 安装

完整解压到普通文件夹，在 install.py 所在目录打开终端。请先确认来源可信。
- macOS 或 Linux 运行 `python3 install.py`
- Windows 运行 `py -3 install.py`
- 仅校验可在命令末尾加 ` --check`。需要 Python 3.8 或以上，无需安装第三方库。
- 也可直接让目标 Codex 执行下方这句话。

> 请解压这份 ZIP，检查 install.py 并运行它，将技能安装到当前用户的 Codex，跳过所有同名技能，核对安装结果。

脚本按 manifest.json 校验文件，写入 CODEX_HOME 下的 skills，默认是 ~/.codex/skills。整目录跳过重名项，不合并、不覆盖。完成后重启 Codex 并新建会话。
没有 Python 时，也可手动把 skills 下各个缺失的技能文件夹复制到目标 skills 目录，避免多套一层 skills。手动安装需自行保留脚本执行权限。

## 迁移说明

- 仅迁移技能文件。各技能运行依赖、账号和外部工具按使用需要另行配置。impeccable 自带 Apple Silicon Mac 程序，其他平台可能在首次使用时下载对应程序。
- Obsidian 技能已去除原电脑的绝对路径，使用前需指定目标笔记库。未包含笔记。
- 公开版将业务案例及测试项目名换成通用示例，已排除 Python 缓存。清单记录 SHA-256 和可执行标记。
- 各第三方组件沿用各自许可，具体见技能目录中的许可文件和素材来源说明。以下上游项目的许可已随包补入。

| 技能 | 上游项目 |
| --- | --- |
| design-taste-frontend | [Taste Skill](https://github.com/Leonxlnx/taste-skill) |
| impeccable | [Impeccable](https://github.com/pbakaus/impeccable) |
| ui-ux-pro-max | [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| short-drama 系列 | [Drama Skills](https://github.com/zenstory-ai/drama-skills) |
