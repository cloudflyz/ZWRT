# configs 目录

- `common.config` — 所有机型共用的包 / 内核选项（dae、prism、IPTV、MaoFan、Lucky、Tailscale、upnp、wol、fwupdate、firewall4、BTF）
- `devices/<机型>.config` — 只写 target + 机型选择（3 行）
- `../docs/release-notes/<机型>.md` — 该机型的 Release 说明（机型介绍、包含的固件、刷机方式）

## 新增机型（3 步）

1. `configs/devices/<机型>.config`：照抄一份，改 `CONFIG_TARGET_zte_zx279133_DEVICE_<device>=y`
   （机型 ID 见 `target/linux/zte/image/pon-onus.mk` / `routers.mk` 里的 `Device/<id>`，去掉厂商前缀就是 workflow 的 device 名）
2. `docs/release-notes/<机型>.md`：照抄一份改机型说明
3. GitHub Actions → **Build ZWRT Firmware (per-device)** → Run workflow → `device` 填 `<机型>`，`release_tag` 可留空（默认 `v<日期>-<机型>`）

workflow 会：`cat common.config devices/<机型>.config` → `make defconfig` → 校验全部包符号与机型符号 → 编译 →
收集 `bin/targets/zte/zx279133/*` → 用 `docs/release-notes/<机型>.md` 作正文 + 追加本次构建信息发布 Release。

每个机型独立 tag / 独立 Release，一个机型编译失败不影响另一个。
