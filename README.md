# android_device_oppo_PBEM00-kernel

OPPO R17 (PBEM00 / SDM670) 的 7.3 内核预编译件,供 LineageOS 24.0 设备树直接引用,编译 ROM 时无需再构建内核。

## 内容

| 文件 | 说明 | md5 |
|---|---|---|
| `Image.gz` | 内核镜像(gzip 压缩,解压约 70MB) | `19bb26c6` |
| `dtbs/soc.dtb` | SoC 设备树 blob(含 first-stage fstab) | `62b1d23f` |

均提取自 PBEM00 实机完成启动验证的 7.3 内核 LOS24 引导腿刷件(73_D29_owninit.img 解剖,Image.gz 与内核构建记录 `19bb26c6` 字节级一致)。

## 引用方式(LOS 24.0 / A17)

A17 build/make 已移除 `TARGET_PREBUILT_KERNEL`;正规接法=设备树提供内核文件与 dtb,构建系统原生装配 boot.img(kernel + 原生 ramdisk + dtb):

BoardConfig.mk:

```make
BOARD_INCLUDE_DTB_IN_BOOTIMG := true
BOARD_PREBUILT_DTBIMAGE_DIR := device/oppo/PBEM00-kernel/dtbs
```

device Android.mk(TARGET_DEVICE 块内):

```make
$(PRODUCT_OUT)/kernel: $(LOCAL_PATH)/../PBEM00-kernel/Image.gz
	$(hide) mkdir -p $(dir $@) && cp $< $@
```

## 待补内容

- `dtbo.img` / `recovery_dtbo.img`
- `kernel-headers/`(由 `make headers_install` 生成)

内核源码:[android-linux-7.3-kernel-sdm670](https://github.com/PBEM00-ACK-7-3-project/android-linux-7.3-kernel-sdm670)(分支 android18-7.3)
