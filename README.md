# Airdive

Android 悬浮语音助手：点球说话或长按打字 → 送进 DSH Go 会话，五色状态圆点、悬浮字幕与播报，Root / Shizuku / 无障碍三通道自动选路。

## 它做什么

点一下悬浮球说话（或长按弹出输入框打字），文字会送进本机 DSH Go 的 ingress 会话，由会话里的 AI 来回复；回复以悬浮字幕显示并用 TTS 播报，全程不用切出当前 App。

- 五种颜色表示状态：白 待机 / 蓝 监听 / 黄 思考执行 / 绿 完成 / 红 出错
- 执行通道：Root、Shizuku、无障碍 自动选择，也支持一键开启无障碍
- 连接 DSH Go：填 ingress 地址、令牌、umo 即可；AI 称呼留空自动用模型名，用户称呼默认 User
- 长按悬浮球在任意界面弹出输入框；字幕 20 秒自动收起成小球（点开可展开）
- 内置语音识别同音/近音容错提醒（可改文案、可关闭）
- 悬浮球位置可拖动；界面是纯黑背景

## 0.3 新增

- **独立模型模式**：不走 DSH Go，用任意 OpenAI 兼容 LLM（默认本机 `127.0.0.1:8793`）做规划并本机执行，执行后把屏幕文字回给模型，多轮推进
- **语音口令**：「换人」在 DSH Go ↔ 独立模型 间切换；「切换到 dsh」「用独立模型」指定模式；「等下 / 不对 / wait」暂停，「继续 / continue」恢复；「点击 X」「向下/向上滑动·滚动」等快捷动词
- **本机手机执行引擎**：`127.0.0.1:8799`（`/snapshot` 带 id 控件树、`/run` 批量执行、`/interrupt` 打断、宏），配套 `phone_ctl.py`
- **宏**：常用步骤存成宏，直接说宏名回放
- 悬浮球**双击**暂停/恢复连续监听；通知栏「暂停监听 / 继续监听」；看门狗自动补监听线程
- 修复白球与字幕的空白；悬浮窗透明度略增；字幕 20 秒自动收起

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
