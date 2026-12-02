# Tasks

## 1. 叠层与鼠标命中

- [x] 1.1 在 `TrainingWindow` 中将工作区底色与共用的 `AcquireInput` 和 `ReleaseInput` 对齐。用现有窗口测试验证初始、开局失败、开始或恢复以及释放时的底色和光标状态，并运行 `./build.ps1 -Test`。
- [x] 1.2 修改 `tests/desktop-smoke.ps1`，复用原生命中探针验证启动时面板内命中训练窗、面板外命中下方目标、光标自由，核对窗口的物理边界与主屏工作区一致。在交互式桌面运行 `./tests/desktop-smoke.ps1`。

## 2. 对局切换验收

- [x] 2.1 扩展 `tests/CompetitionWindowTests.cs` 的交互式生命周期检查。运行 `./bin/DesktopIconFlick.Tests.exe --desktop-competition`，验证竞赛倒计时、开赛、取消准备、中断和结算后的原生命中及光标约束，并覆盖单机开局、暂停、恢复和结算。
- [ ] 2.2 更新 `docs/desktop-acceptance.md` 与 `README.md` 的冒烟说明。按清单实测局外面板控件和面板外的桌面操作、局内空白处不误点真实桌面，以及切出后重新回焦。记录验证时的显示器排列、缩放和结果，按桌面验收清单覆盖另一组缩放及双屏布局。
