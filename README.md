# Alioth_Manifest_Twrp

Redmi K40（alioth，SM8250 / kona）TWRP Android 12.1 编译用的 repo 清单。

## 文件结构

| 文件 | 作用 |
|---|---|
| `default.xml` | 入口清单，基于 AOSP `android-12.1.0_r4`，末尾 `<include name="twrp-default.xml"/>` |
| `twrp-default.xml` | TWRP 定制层：替换 TeamWin 建编链、引入 magisk-prebuilt / bash / nano / ntfs-3g / qcom 仓，末尾 include `remove-minimal.xml` |
| `remove-minimal.xml` | 剔除不需要的 AOSP 项目，控制同步体积与编译时间 |

## 分支约定

- `bootable/recovery` → `VastCoreOS3/Alioth_Recovery_Twrp` @ `android-12.1`
- 构建系统与 AOSP 核心仓 → `TeamWin/*` @ `android-12.1`
- 外部库 / qcom 仓 → `LineageOS/*` @ `lineage-19.1`，qcom caf 仓（bootctrl）用 `lineage-19.1-caf`，二者与 `android-12.1` 对等

修改任意仓库分支时请保持这条对应关系，尤其是 `hardware/qcom-caf/bootctrl`，它远比表面看起敏感：版本不匹配常常在编译后期才报错。

## 使用

```
repo init -u https://github.com/VastCoreOS3/Alioth_Manifest_Twrp -b twrp-12.1 --depth=1
repo sync -j$(nproc --all) --force-sync
```

设备树需另行 clone 到 `device/xiaomi/alioth`，然后用 `Alioth_Builder_Twrp` 的 workflow 编译。
