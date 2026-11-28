# android_device_oppo_PBEM00-kernel

OPPO R17 (PBEM00 / SDM670) 的 7.3 内核预编译件,供 LineageOS 24.0 设备树直接引用,编译 ROM 时无需再构建内核。

## 内容

| 文件 | 说明 | md5 |
|---|---|---|
| `Image.gz` | 内核镜像(gzip 压缩,解压约 70MB) | `19bb26c6` |
| `dtbs/soc.dtb` | SoC 设备树 blob(含 first-stage fstab) | `62b1d23f` |

两个文件均取自在 PBEM00 实机上完成启动验证的 7.3 内核 boot 镜像。

## 引用方式

设备树 BoardConfig.mk 中指向本仓路径即可,例如:

```make
TARGET_PREBUILT_KERNEL := device/oppo/PBEM00-kernel/Image.gz
```

## 待补内容

- `dtbo.img` / `recovery_dtbo.img`
- `kernel-headers/`(由 `make headers_install` 生成)

内核源码:[android-linux-7.3-kernel-sdm670](https://github.com/PBEM00-ACK-7-3-project/android-linux-7.3-kernel-sdm670)(分支 android18-7.3)
