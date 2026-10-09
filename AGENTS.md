# linxira-gaming-manager · Agent 开发规范

> **档位**:A 档 · 系统源仓(带 `VERSION` + `.github/workflows/release.yml`)。
> **本仓职责**:用户级游戏库与兼容性工作区——发现 Steam 库、导入非 Steam 可执行文件、以固定参数数组启动、检测兼容工具、创建显式 restic 备份、经 catalog 绑定计划部署游戏环境。
> 通用条款见工作区总纲 `f:\Linxira-OS\AGENTS.md`;发布/测试口径见 `linxira-os/docs/RELEASE_STANDARD.md`。本文件只写本仓特有约定。

## 职责与边界

- **负责**:Steam 库发现、非 Steam 游戏导入、固定 runner 启动、兼容工具检测、restic 备份、`bundle-gaming-setup` 环境部署。
- **环境部署走共享事务链**:setup 流程只向规范 Catalog 请求 `bundle-gaming-setup`,展示不可变包计划,并通过**与其他 Linxira 软件管理器相同的 `linxira-components` 确认/apply 边界**执行。本仓**从不直接调用包管理器或 shell**;提权只走 `linxira-components` + polkit。
- **不负责**:事务后端(归 `linxira-components`);catalog 数据(归 `linxira-catalog`)。

## 目录布局

```
src/linxira_gaming_manager/  app.py / discovery.py / launch.py / setup.py
                             store.py / backup.py / paths.py / about.py
data/                        org.linxira.GamingManager.desktop / .metainfo.xml
tests/                       test_discovery / test_launch(safety) / test_setup / test_store / test_metadata
```

## 本地校验

```sh
PYTHONPATH=src python -m unittest discover -s tests -v
python -m compileall -q src
```

CI(`.github/workflows/ci.yml`,Python 3.13)即跑上述两条。

## 运行事实与数据

- 状态库:`${XDG_DATA_HOME:-$HOME/.local/share}/linxira/gaming-manager/state.db`。
- 导入游戏使用稳定 ID、每游戏受管 prefix、环境变量白名单,以及固定的 UMU 或 Wine runner;**仅接受 `.exe`**;启动状态与日志在进程退出前保持可见。
- 备份使用用户选定的既有 restic 仓库与密码文件;**密码内容绝不由 Gaming Manager 存储**。

## 版本与发布

- 版本唯一来源是根目录 `VERSION`(当前 0.3.0);`pyproject.toml` version 必须同步。
- CLI 入口:`linxira-gaming-manager = linxira_gaming_manager.app:main`(依赖 `PySide6`、`vdf`,Python ≥ 3.11)。
- 提交 `VERSION` 变更即触发 `.github/workflows/release.yml` 走全自动发布链。**禁止手工 bump**。

## 禁区

- 不得绕过 `linxira-components` 直接调 pacman/其他包管理器或 shell。
- 不得引入任意 runner、任意环境变量透传或非 `.exe` 载荷;环境变量只走白名单。
- 不得持久化/打印 restic 密码内容或用户凭据。
- 破坏性操作(删除游戏条目、覆盖备份目标)先确认。