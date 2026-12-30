# LTO 模式：thin（GitHub CI）vs full（只有 ECS 能编）

## 结论先说

- **GitHub 托管 runner 只能跑 `lto_mode=thin`**（实测 20.8 min 可完成，见 run 52519854750）。
- **`lto_mode=full` 的输入项已经加好**（`build.yml` 的 `lto_mode` 输入，leaf：`LTO="${{ inputs.lto_mode }}"`），
  但托管 runner（2 核 / 7 GB / 6 小时）跑 full LTO 的**链接阶段**（`ld.lld` 单进程常驻 10+ GB，
  实测峰值 RSS 10.9 GB，用时 > 3.5 min 且未结束）会 OOM 或超时，因此 **full 只在 ECS 上编**。

## 三种运行形态

| 目标 | 在哪跑 | 怎么跑 |
|---|---|---|
| thin LTO 验证（日常、免费）| GitHub Actions 托管 runner | Actions → `corot thin-LTO verify`，`lto_mode=thin` |
| **full LTO + 功能全开**（成品质）| 付费 ECS（8 核 / 61 GB 起）| 见本仓库同级 `corot-kernel-proj/docs/ECS-FULL-LTO-2026-12-29.md` |
| 管理器 APK / ksud（对齐自签 key）| 托管 runner `ubuntu-latest` 的 `aligned-manager.yml` | workflow_dispatch |

## 功能开关（两边一致）

`use_bbg` / `use_networking`（BBRv3+IPSet+Qdisc+WireGuard+CIFS）/ `use_rekernel` / `use_nomount`
/ `use_zram` / `enable_susfs`（KSU_SUSFS 系列）/ `use_kpm: "disabled (关闭)"`（builtin 分支 Kconfig 默认 n；
本机无 KernelPatch 故开启也无实际效果，**没有实测证据说 KPM 会 bootloop**）。

## ECS 上 full LTO 的最小命令（已实测）

```bash
cd /root/build/android13-5.15-227
HERMETIC_TOOLCHAIN=0 LTO=full BUILD_CONFIG=common/build.config.gki.aarch64 \
  CC="/usr/bin/ccache /usr/lib/llvm-18/bin/clang" \
  KBUILD_BUILD_TIMESTAMP="$(date -u '+%a %b %d %T UTC %Y')" KBUILD_BUILD_VERSION=1 \
  SOURCE_DATE_EPOCH=$(date +%s) \
  bash build/build.sh -j$(nproc)
```

> 注意：`SOURCE_DATE_EPOCH` 必须是非负十进制整数（否则 fixdep 阶段直接失败）。
> 详细的前置（镜像替换 / build.sh 来源 / NDK 绕过 / check_defconfig / BBG 的 CONFIG_LSM）
> 见 `corot-kernel-proj/docs/ECS-FULL-LTO-2026-12-29.md`。
