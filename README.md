# ue-project-rules

可复用的 UE 工程 Cursor 规则插件（Cursor Plugin 格式，清单为 `.cursor-plugin/plugin.json`）。

## 内容

- `rules/ue-source-grounded.mdc`：UE 源码锚定，禁止臆造 API。按当前工程的 `.uproject` 定位引擎源码、主模块和本仓插件。碰到 UE 工程、C++ 源文件、蓝图或关卡资产时生效。改了 C++ 或构建文件后，用当前工程对应的引擎编译编辑器目标。写代码时，在本次已经改到的文件里收紧重复与失效逻辑，不限于 UI。定位到的引擎源码只用来核对，不要修改。新建放在 `Public/` 下的公开类型要带该模块的导出宏。编译通过后，如果已有自动化测试覆盖本次改动，再运行这些测试。重命名反射类型、属性或枚举时，在 `Config/DefaultEngine.ini` 补 Core Redirect。移动或重命名 `.uasset`、`.umap` 时，在编辑器里做并留下 Redirector。
- `rules/source-layout.mdc`：新建或改动 C++ 时按域分子目录，Public/Private 镜像。匹配 `.uproject`、C++ 源文件和构建文件，不匹配 `.uasset`、`.umap`。
- `rules/ui-live-bind.mdc`：改 UI 绑定或刷新时使用。先对齐现有数据流，抽共用再写差异。通用的代码收紧见 `ue-source-grounded`。
- `rules/svn-commit.mdc`：用户要求 SVN 提交、更新或处理冲突时使用。提交前对整个项目路径看 `svn status`。项目路径下仍是 `?` 的文件，包括此前留下的未纳入版本控制的项目文件，先 `svn add` 再提交，不只看 `Content/`。构建产物、打包文件、构建日志和 `.scratch` 这类临时目录除外。移动或重命名造成的缺失路径用 `svn move` 保留历史，不要当成删除。为反射改名写入的 Core Redirect 所改动的 `DefaultEngine.ini`，要与同批改动一起提交。
- `templates/ue-project-binding.mdc`：新工程用的绑定模板，不会当作规则加载。

引擎版本、主模块名和插件目录因工程而异，但找法相同：读当前工程的 `.uproject`。版本号查 `HKLM:\SOFTWARE\EpicGames\Unreal Engine\<版本>\InstalledDirectory`，GUID 查 `HKCU:\Software\Epic Games\Unreal Engine\Builds`，再取其下的 `Engine\Source`。

当前工程的 `.cursor/rules/ue-project-binding.mdc` 只保留推不出来的约定：源码域分区、备用引擎树、更窄的可写范围、编辑器工具和冲突约定。

## 在一个 UE 工程里使用

1. 把本目录整个复制到 `~/.cursor/plugins/local/ue-project-rules`（Windows：`C:\Users\<用户>\.cursor\plugins\local\ue-project-rules`）。必须是真实目录，不要用符号链接或目录联接。不要把备份目录放进 `plugins/local`，否则会被当成另一个插件。
2. 把 `templates/ue-project-binding.mdc` 复制到工程的 `.cursor/rules/ue-project-binding.mdc`，只填写该工程自己的分区和约定。没有这些约定时，可以不放绑定文件。
3. 如果工程 `.cursor/rules/` 里还有这些通用规则的副本，删掉副本，避免同一条规则加载两次。
4. 在 Cursor 里执行 Reload Window，在 Customize 里确认 `ue-project-rules` 已列出并启用。
