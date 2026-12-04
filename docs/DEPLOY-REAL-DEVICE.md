# 把 DSH Go 装到 iOS 真机：三条路线

> 本仓库原有的 `ios-sim-tour` / `ios-sim-boot` / `ios-guest-inventory` 只出**模拟器**产物。
> 模拟器包不能装到 iPhone 上——它没有签名，也不是 device 构建。

## 为什么模拟器流水线装不了真机

| 缺的东西 | 说明 |
|---|---|
| 签名 | iOS 只运行有有效签名的包；模拟器构建是 `arm64-apple-ios-simulator`，和真机的 `arm64-apple-ios` 不是同一个二进制 |
| 设备 | GitHub 托管的 macOS runner 没有插着你的 iPhone，做不到 wired 安装 |
| 凭证 | 签名需要开发者证书 + 描述文件，属于个人资产，不能放在公开仓库 |

三条路线的门槛差别很大，按你的账号情况选。

---

## 路线 A：OTA 分发（CI 全自动，需要付费开发者账号）

适合：你有 99 美元/年的 Apple Developer Program，设备 UDID 已知，想一键出包。

**做法**：`.github/workflows/ios-device.yml`（已在本仓库）

1. 在开发者后台创建：
   - App ID：`<bundle id>` 与 `<bundle id>.ShareExtension`
   - 两个 Distribution 证书（或一个，两个 target 共用一个也行）
   - 两个 **Ad Hoc** 描述文件，**把目标 iPhone 的 UDID 加进去**
2. 把资产转成 base64 存成 secrets：

```sh
base64 -i cert.p12 | pbcopy                  # → IOS_CERT_P12_BASE64
base64 -i main.mobileprovision | pbcopy      # → IOS_PROFILE_MAIN_BASE64
base64 -i ext.mobileprovision | pbcopy       # → IOS_PROFILE_EXT_BASE64
```

| Secret | 内容 |
|---|---|
| `IOS_CERT_P12_BASE64` | 证书 p12 |
| `IOS_CERT_PASSWORD` | p12 密码 |
| `IOS_PROFILE_MAIN_BASE64` | 主 App 描述文件 |
| `IOS_PROFILE_MAIN_NAME` | 描述文件名字（后台里一字不差） |
| `IOS_PROFILE_EXT_BASE64` / `IOS_PROFILE_EXT_NAME` | 扩展的，同上 |
| `IOS_TEAM_ID` | 10 位 Team ID |
| `KEYCHAIN_PASSWORD` | 随便设，只在 job 内有效 |
| `GH_RELEASE_TOKEN` | 可选，用来发 Release + 生成 OTA 链接 |

3. 跑 workflow：`method=adhoc`，`bundle_id` 填你的。
4. job 输出末尾会打印一条 OTA 链接：

```
itms-services://?action=download-manifest&url=https://github.com/.../manifest.plist
```

用 iPhone 的 **Safari** 打开这条链接 → 点安装。manifest 和 ipa 都在 release 资产上，走 HTTPS。

**注意**：Ad Hoc 只对描述文件里登记过 UDID 的设备有效；新设备要重新生成描述文件。

---

## 路线 B：免费账号 + 一台 Mac（不花钱，但离不开那台 Mac）

适合：手上有 Mac，能插线。

CI 只能出**未签名**的 device 包（`flutter build ios --release --no-codesign`），签名必须发生在有 Apple ID 的机器上：

1. 本机按 `app/ios/README.md` 走：`prepare-engine.sh` → Xcode 给两个 target 选 Team → `flutter run --release -d <设备>`。
2. 免费账号限制：**7 天过期**、最多 3 台设备、没有推送；App Group 能不能注册还没实测（不行就去掉 `ShareExtension` target，只是少分享入口）。

这条路上 CI 帮不上忙，除非把 Mac 自己做成 runner。

---

## 路线 C：TrollStore（不签名，设备侧安装）

适合：设备支持 TrollStore（特定 iOS 版本 + 安装方式）。

CI 出未签名 ipa 就能用：

```sh
flutter build ios --release --no-codesign
# 打包 Payload/ 成 .ipa，交给 TrollStore 装
```

社区已经有人做了：`fushanhuang/dsh-go-ios`、`622cc/dsh-go-ios`、`yss20025/dsh-go-ios-ipa`。

---

## 给接手方的交接清单

另一个 agent 要独立完成真机部署，至少需要：

1. 本仓库（含 `.github/workflows/ios-device.yml`）。
2. 上表里的 secrets（或一台已登录开发者账号的 Mac）。
3. 目标设备的 UDID（路线 A / B 需要），或一台支持 TrollStore 的设备（路线 C）。
4. 一个能装的入口：Safari 点 OTA 链接（A）、USB 线（B）、设备上 TrollStore（C）。

缺 2 就只能在模拟器里验证；缺 3 就只能出包不能装机。

## 坑位清单

- **两个 target 两份 profile**：`Runner` 和 `ShareExtension`，漏一个签名就失败。
- **Bundle ID 三处联动**：两个 target 的 `PRODUCT_BUNDLE_IDENTIFIER`、两份 `.entitlements` 的 App Group、`ShareExtension/ShareInbox.swift` 里的 `group`。
- **扩展 ID 必须以主 App ID 开头**，否则注册 App ID 会失败。
- **本机引擎版必须先 `tooling/ios/prepare-engine.sh`**，否则装出来的包只能连远程主机。
- **模拟器构建不要拿去装真机**：`flutter build ios --simulator` 的产物平台位是 `7`，设备要 `2`，装不上。
- **OTA 的 manifest 必须 HTTPS**；公开仓库的 release 资产满足，私有仓库需要 token，Safari 不会带。
