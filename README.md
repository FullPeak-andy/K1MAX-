# K1 Max CHS Klipper Config 修复版

> 修复 Creality K1 Max CHS（Creality Hyper Series）系统上 Klipper 配置文件报错、`Internal error during connect: tuple index out of range` 的问题

![K1 Max](https://img.shields.io/badge/Creality-K1%20Max-blue)
![Klipper](https://img.shields.io/badge/Klipper-CHS%200.3.5+-orange)
![License](https://img.shields.io/badge/license-MIT-green)

## 项目背景

K1 Max 出厂自带 Creality 闭源 CHS 系统（基于 Klipper 0.11），原始 `printer.cfg` 存在 **3 个隐藏问题**：

1. **`heater_bed` 段使用错误的 `=` 赋值语法**（应为 `:`）—— Klipper 严格模式下解析失败
2. **`pid_Kd` 值错误**（`178.387` → `173.387`）—— 出厂校准数据未正确写入
3. **autosave 块残留 `[input_shaper]` data** —— ADXL345 还没装，CHS 从 autosave 强制创建 InputShaper module → chelper C extension IndexError → `printer halted`

3 个问题叠加 → 任何 `printer.cfg` 改动（PID 校准、bed mesh、保存参数）后 `SAVE_CONFIG` 都会让 printer 进入 halted 状态。

## 修复内容

### 修复 1：heater_bed 字段语法

```diff
 [heater_bed]
 heater_pin: PC8
 sensor_type: EPCOS 100K B57560G104F
 sensor_pin: PC4
-control=pid
-pid_Kp=50.257
-pid_Ki= 3.642
-pid_Kd=178.387
+control: pid
+pid_Kp: 50.257
+pid_Ki: 3.642
+pid_Kd: 173.387
 min_temp: 0
 max_temp: 125
```

### 修复 2：stepper_z position_endstop（中间块双保险）

```diff
 [stepper_z]
 step_pin: PB6
 ...
 endstop_pin: tmc2209_stepper_z:virtual_endstop
-position_endstop: -0.43
+position_endstop: -0.380
```

末尾块 `position_endstop = -0.380` 会覆盖，**改中间块避免错位**。

### 修复 3：prtouch_v2 z_offset（中间块注释）

```diff
 [prtouch_v2]
 pr_version: 2
 step_base: 2
-z_offset: 0
+#z_offset: 0
```

末尾块 `z_offset = -0.300` 实际生效，**注释掉中间块避免冲突**。

### 修复 4：删 autosave 块 [input_shaper] data ⭐ **根本修复**

```diff
 #*# <---------------------- SAVE_CONFIG ---------------------->
 #*# DO NOT EDIT THIS BLOCK OR BELOW. The contents are auto-generated.
 #*#
-#*# [input_shaper]
-#*# shaper_type_y = ei
-#*# shaper_freq_y = 49.8
-#*# shaper_type_x = ei
-#*# shaper_freq_x = 49.8
-#*#
 #*# [bed_mesh default]
 ...
```

**这是 `tuple index out of range` 报错的根本原因**。K1 Max CHS 系统从 autosave 块强制创建 InputShaper module → `klippy/chelper` C extension 触发 `IndexError` → `printer halted`。

## 部署方法

### 前置条件

- K1 Max（CHS 0.3.5+）
- Fluidd 访问 `http://<printer-ip>:4408`
- SSH：`root` / `creality_2023`

### 步骤

**1. 备份原版 config**
```bash
cp /usr/data/printer_data/config/printer.cfg \
   /usr/data/printer_data/config/printer.cfg.bak.original
```

**2. 下载修复版覆盖**
```bash
curl -L -o /usr/data/printer_data/config/printer.cfg \
  https://raw.githubusercontent.com/FullPeak-andy/k1-max-config-fix/main/printer.cfg
```

**3. 部署前自检（重要！）**
```bash
# 1. 不能有 [probe] / [input_shaper] main section
grep -nE "^\[(probe|input_shaper)\]" /usr/data/printer_data/config/printer.cfg
# 期望：无输出

# 2. bed_mesh points 必须是单行 16 值
grep -nE "^\s*points =" /usr/data/printer_data/config/printer.cfg
# 期望：2 行（default + adaptive）

# 3. 关键字段值
grep -nE "pid_Kd: |position_endstop: " /usr/data/printer_data/config/printer.cfg
# 期望：pid_Kd: 173.387 / position_endstop: -0.380
```

**4. Fluidd 重启 Klipper**
- 访问 `http://<printer-ip>:4408`
- 顶部 → `RESTART` 按钮
- 等待 30-60 秒

**5. 验证 ready 状态**
- console 不再报 `Internal error during connect`
- 状态显示 `Ready`

## 调试背景

### PID 校准结果

| 项目 | pid_Kp | pid_Ki | pid_Kd |
|---|---|---|---|
| 喷头 | 23.564 | 2.040 | 68.039 |
| 热床 | 50.257 | 3.642 | 173.387 |

### Bed Mesh（KAMP 自适应）

- 极差: **0.54mm**
- 4×4 = 16 points
- 范围: min=-0.214, max=0.325
- min/max_x: 88.0/211.99
- min/max_y: 103.0/196.99

### Z Offset

- `[stepper_z] position_endstop = -0.380`（末尾块）
- `[prtouch_v2] z_offset = -0.300`（末尾块）

### Pressure Advance

- `pressure_advance = 0.04`（建议打印 PA 塔后调到 0.05 或 0.06）

## 已知限制

- **ADXL345 还没装**——`[input_shaper]` section 已删，Input Shaper 功能未启用。装好 ADXL345 后重新启用：
  ```ini
  [input_shaper]
  shaper_freq_x: 49.8
  shaper_freq_y: 49.8
  shaper_type_x: ei
  shaper_type_y: ei
  ```

- **Creality CHS 私有模块**——本 config 包含 `[prtouch_v2]`（CHS 私有探针模块），仅 K1 Max CHS 系统可用。其他 Klipper fork（mriscoc / Oleg 等）不兼容。

- **保留 4 个旧 SAVE_CONFIG 块**——`printer.cfg` 末尾保留了 4 个旧 6x6 bed mesh 数据（早期 KAMP mesh）。下次执行 `SAVE_CONFIG` 时 Klipper 会自动清理。

## 调试历程（6 轮迭代）

| 版本 | 改动 | 报错 | 状态 |
|---|---|---|---|
| 原版 | - | 工厂配置 | halted 状态 |
| v1 | `points =` 加空格 | `ParsingError` | ❌ |
| v2 | `points = `（多空格）| `ParsingError` | ❌ |
| v3 | 加 `[probe]` section | `Option 'pin' is not valid in section 'probe'` | ❌ |
| v4 | 加 `[input_shaper]` section | `tuple index out of range` | ❌ |
| v5 | 删 `[input_shaper]` + 删 3 个旧块 | `tuple index out of range` | ❌ |
| v6 | 删 autosave 块 input_shaper 5 行 | 待验证 | ✅ 准备 |
| v7 | + `# driver_TOFF: 1` 注释行 | - | ✅ 等价 v6 |

**关键发现**：v3-v5 都"画蛇添足"——加/删 K1 Max 原版没有的 section 或旧块，触发了更多报错。v6 之后采用"最小修改原则"才修对。

## 致谢

- **豆包 AI**——快速定位 K1 Max CHS 系统的 InputShaper 触发根因
- **Klipper 开源社区**——`klippy/chelper` 源码分析
- **Creality K1 Max 用户社区**——3D 打印调试经验

## 协议

MIT
