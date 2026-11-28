# PBEM00 kernel prebuilts (android18-7.3, LOS 24.0)

OPPO R17 (PBEM00 / SDM670) 7.3 内核预编译件,供 LineageOS 24.0 设备树以 prebuilt 内核方式引用。
布局范式: [Ying-Chen/android_device_oppo_PBEM00-kernel](https://github.com/Ying-Chen/android_device_oppo_PBEM00-kernel)

## 当前内容

| 文件 | md5 | 出处 |
|---|---|---|
| `Image.gz` | `19bb26c6` | 73_D29_owninit.img (3241897d) 解剖提取 @0x1000,压缩 28.4MB / 解压 69.7MB,ARM64 魔数校验通过 |
| `dtbs/soc.dtb` | `62b1d23f` | 同上 @0x1b125b8,362KB,U2 DT-fstab 手术版(erofs fstab 内嵌,LOS24 引导腿实刷件) |

注:Image.gz md5 19bb26c6 与 D28/D29 内核构建记录一致,解剖件与构建直产物字节级相同。

## 待回填

- `dtbo.img` / `recovery_dtbo.img`:待下次内核构建产物
- `kernel-headers/`:待 `make headers_install` 生成

内核源码: [android-linux-7.3-kernel-sdm670](https://github.com/PBEM00-ACK-7-3-project/android-linux-7.3-kernel-sdm670) (android18-7.3)
