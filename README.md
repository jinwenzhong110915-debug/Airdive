# Airdive

Android 悬浮语音助手：点球说话或长按打字 → 送进 DSH Go 会话，五色状态圆点、悬浮字幕与播报，Root / Shizuku / 无障碍三通道自动选路。

## 它做什么

点一下悬浮球说话（或长按弹出输入框打字），文字会送进本机 DSH Go 的 ingress 会话，由会话里的 AI 来回复；回复以悬浮字幕显示并用 TTS 播报，全程不用切出当前 App。

- 五种颜色表示状态：白 待机 / 蓝 监听 / 黄 思考执行 / 绿 完成 / 红 出错
- 执行通道：Root、Shizuku、无障碍 自动选择，也支持一键开启无障碍
- 连接 DSH Go：填 ingress 地址、令牌、umo 即可；AI 称呼留空自动用模型名，用户称呼默认 User
- 长按悬浮球在任意界面弹出输入框；字幕 60 秒自动收起成小球
- 内置语音识别同音/近音容错提醒（可改文案、可关闭）
- 悬浮球位置可拖动；界面是纯黑背景

## 安装

- 下载 Releases 里的 Airdive-x.y.apk 安装
- 首次打开按页面提示授予：悬浮窗、麦克风；Root / Shizuku / 无障碍 按需开启
- 在「连接 DSH Go」卡片里填入你的 ingress 地址、令牌、umo 和称呼，保存即可

## 构建

需要 Android SDK 里的 aapt2、apksigner、zipalign，以及 build/lib/android.jar、build/lib/r8.jar。

```bash
bash scripts/build.sh air
```

签名用根目录的 skydive.ks（可用 KS、KS_PASS 环境变量改）。没有的话自己生成一个：

```bash
keytool -genkeypair -keystore skydive.ks -alias skydive -keyalg RSA -keysize 2048 \
  -validity 10000 -storepass skydive123 -keypass skydive123 -dname "CN=Airdive"
```

## 说明

- 连接 DSH Go 的 ingress 跑在本机（默认 http://127.0.0.1:3188/inbound）；令牌和 umo 以你自己环境里的配置文件为准
- 没有 Root 时可以用 Shizuku 或无障碍模式，功能会少一些 shell 类能力
- 源码里不包含任何令牌或密钥
