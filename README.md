# ZWRT-Actions-Build

用 GitHub Actions 免费 runner 编译 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 固件。

## 为什么能行
- runner：4 vCPU / 7 GB RAM，清理后约 50 GB 可用磁盘
- 单次作业上限 6 小时，够跑完 ZX279133 目标（云端 2 核机器要 5 小时以上，这里快很多）

## 怎么用
1. 仓库 → **Actions** → 左侧 **Build ZWRT Firmware** → **Run workflow**
2. 三个输入保持默认即可：
   - `target` = `zte`
   - `subtarget` = `zx279133`
   - `device` = `zte_g7615tv2`
3. 跑完在 **Releases** 里直接下载

产物两个：
- `*-ZWRT-zte_g7615tv2-initramfs.itb` —— 内存引导，先 tftp 验证，不写 flash
- `*-ZWRT-zte_g7615tv2-squashfs-sysupgrade.bin` —— 持久化刷写包

## 换机型
只改 `device` 输入即可，例如 `zte_g7615v2`、`star_sg350h`。完整列表见 ZWRT README 机型总表。

## 已知注意点
- ZWRT 的 `tools/util-linux` 宿主机端需要 ncurses 头文件，workflow 里已装 `libncurses-dev`，缺了会报 `Dependency "curses" not found`
- 编译慢不要紧，日志里 `make[3] -C tools/xxx compile` 是正常推进；只有出现 `ERROR: tools/xxx failed to build` 才是真失败
- 固件产物默认按 `CONFIG_TARGET_..._DEVICE_<slug>=y` 自动匹配重命名

## 刷写提醒（G7615TV2）
TTL 刷写需先把引导变量改成 `16M @0x1700000 + 216M UBI`，不要照抄 `docs/flashing/ttl-flash-g7615v2.md` 里联通版的分区偏移；`u-boot` / `parameter tags` / `wlan` / `usercfg` / `others` 不要碰。
