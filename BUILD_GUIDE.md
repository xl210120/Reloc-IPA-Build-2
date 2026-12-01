# Reloc IPA 打包指南（v1.0.7）

## 1. 工程事实
- 纯 Swift + Objective-C，无第三方依赖、无 CocoaPods/SPM 外部包。
- 目标：iOS / iPadOS 16.0+，Swift 5，Xcode 15。
- Bundle ID：dev.reloc.ios，版本 1.0.7 (8)。
- 构建前需要 MFi 占位/真实凭证：Reloc/Resources/MFi/certificate.p7b + identity.pk8。
  本套件已放入自签占位凭证，可直接编译、App 可启动；
  需要系统级配件鉴权通过时，换成 Apple 真实 MFi-v3 凭证后重新打包。

## 2. 云端打包（无需 Mac）
1. 把本仓库 push 到自己的 GitHub 账号（fork 或新建仓库均可）。
2. 确认 .github/workflows/build-ipa.yml 已在仓库内。
3. 打开 Actions → "Build Unsigned IPA" → Run workflow。
4. 约 10-15 分钟后在该次运行的 Artifacts 里下载 Reloc-unsigned-ipa。
5. 产物是未签名 IPA，用 AltStore / SideStore / TrollStore / LiveContainer 签名安装。

## 3. 本地 macOS 打包
brew install xcodegen
xcodegen generate
xcodebuild build -project Reloc.xcodeproj -scheme Reloc \
  -configuration Release -sdk iphoneos \
  -derivedDataPath build/DerivedData CODE_SIGNING_ALLOWED=NO
rm -rf build/Payload && mkdir -p build/Payload
ditto build/DerivedData/Build/Products/Release-iphoneos/Reloc.app build/Payload/Reloc.app
(cd build && zip -qr Reloc.ipa Payload)

## 4. 签名与安装注意
- 未签名 IPA 安装前需自签；保持 Bundle ID dev.reloc.ios 或改成你自己的前缀。
- 下载 IPA 用 Chrome/桌面浏览器，iOS Safari 直链会截断导致"包损坏/Bundle ID 不匹配"。
- 若使用自签占位 MFi 凭证：UI、地图、路线规划等全部可用；
  开始虚拟定位时系统配件鉴权会拒绝自签证书链，需换真实 MFi-v3 凭证重打包。

## 5. 真实 MFi 凭证放置路径
Reloc/Resources/MFi/certificate.p7b  （DER 格式 PKCS#7 证书容器）
Reloc/Resources/MFi/identity.pk8    （未加密 DER PKCS#8 P-256 私钥）
要求：私钥必须匹配容器内恰好一枚非 CA 的 P-256 叶子证书。
