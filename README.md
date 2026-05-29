# Auto Mimi

自动逗猫装置项目记录。

目标：用 ESP32 控制舵机做随机摆动，带动柔软逗猫配件；优先保证猫、电气和机械安全。

## 当前方案

- 主控：ESP32 开发板
- 执行器：MG90S 金属齿 180 度舵机
- 舵机电源：独立 5V3A 电源
- 电源转接：DC 5.5x2.1 母头线
- 稳压缓冲：1000uF 电解电容并在舵机供电端
- 玩具端：柔软、可替换、轻量逗猫头

## 目录

- `docs/requirements.md`：需求、安全边界和版本范围
- `docs/bom.md`：最终物料清单
- `docs/shopping.md`：淘宝筛选、候选、已购、淘汰记录
- `docs/wiring.md`：接线说明
- `docs/esp32-first-test.md`：ESP32 首次上电和烧录测试
- `docs/test-log.md`：到货和功能测试记录
- `docs/decision-log.md`：关键选择的理由
- `docs/project-log.md`：对话整理出的项目推进日志
- `docs/safety-checklist.md`：安全检查清单
- `archive/rejected-parts.md`：淘汰件记录
- `firmware/`：ESP32 程序
- `assets/photos/`：实物照片、接线照片
- `assets/screenshots/`：淘宝截图、评价截图
- `datasheets/`：规格书、商家参数图

## 淘宝选品标准

配件默认按以下标准筛选：

- 交易量高
- 至少 50 条以上评价
- 差评和追评中没有明显功能性瑕疵
- 页面不显示评价、差评或追评时，标记为“不可核验”

## 同步方式

另一台电脑可以通过 GitHub 克隆本项目：

```powershell
git clone https://github.com/Amanda-Qu/auto-mimi.git
```

更新本地项目：

```powershell
git pull
```

提交并同步新记录：

```powershell
git add .
git commit -m "更新项目记录"
git push
```

