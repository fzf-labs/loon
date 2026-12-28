# loon

个人维护的 [Loon](https://nsloon.app/) 远程规则仓库。

只放规则文件，不放完整配置。`.lcf`、机场订阅链接、证书等敏感内容不要提交到本仓库。

## 目录

```text
rules/
  Telegram.list        # 按原先 Telegram.lsr 整理，40 条
  TikTok.list          # 按原先 TikTok.lsr 收成后缀
  AppleDev.list        # Xcode / DDI / TSS，DIRECT
  Apple.list           # Apple 服务域名，指向美国
  OpenAI.list          # OpenAI / ChatGPT / Sora
  Claude.list          # Anthropic / Claude
  Google.list          # Google 全家桶（含 Gemini、AI Studio、DeepMind、Antigravity、YouTube、Gmail 等）
  Copilot.list         # GitHub Copilot
  Perplexity.list
  Mistral.list
  Kimi.list            # Kimi / Moonshot
  Poe.list
  HuggingFace.list
  Groq.list
  Meta.list
  Ollama.list
  OpenRouter.list
  JetBrains.list
  Trae.list
  Alibaba.list         # 阿里云国际
  Zhipu.list           # 智谱国际
  StepFun.list         # 阶跃星辰国际
  SiliconFlow.list     # 硅基流动国际
  MiniMax.list
  Xiaomi.list          # 小米国际 Token Plan
  Zed.list
  Devin.list
  Nvidia.list
  SpaceXAI.list        # Cursor、Grok、Grok Bot、登录域名和 X
  LLM-Gateway.list     # 其余模型 API 与网关
  Speedtest.list       # 按原先约 18500 条测速主机名压缩
  UURemote.list        # 网易 UU 远程，DIRECT
  DoubaoIme.list       # 豆包输入法，DIRECT
  WeType.list          # 微信输入法，DIRECT
  Umeng.list           # 友盟，DIRECT
  LAN.list             # 私网地址，DIRECT
  China.list           # GEOIP,cn，DIRECT
configs/
  all.lcf              # 当前使用的配置，订阅地址和证书已换成占位
```

## 在 Loon 中使用

在配置的 `[Remote Rule]` 中添加：

```ini
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Telegram.list, policy=兜底后备策略, tag=Telegram, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/TikTok.list, policy=TikTok策略, tag=TikTok, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/AppleDev.list, policy=DIRECT, tag=AppleDev, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Apple.list, policy=时延优选-美国, tag=Apple, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/OpenAI.list, policy=手动选择-日本, tag=OpenAI, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Claude.list, policy=时延优选-日本, tag=Claude, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Google.list, policy=时延优选-日本, tag=Google, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Copilot.list, policy=时延优选-日本, tag=Copilot, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Perplexity.list, policy=时延优选-日本, tag=Perplexity, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Mistral.list, policy=时延优选-日本, tag=Mistral, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Kimi.list, policy=时延优选-日本, tag=Kimi, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Poe.list, policy=时延优选-日本, tag=Poe, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/HuggingFace.list, policy=时延优选-日本, tag=HuggingFace, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Groq.list, policy=时延优选-日本, tag=Groq, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Meta.list, policy=时延优选-日本, tag=Meta, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Ollama.list, policy=时延优选-日本, tag=Ollama, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/OpenRouter.list, policy=时延优选-日本, tag=OpenRouter, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/JetBrains.list, policy=时延优选-日本, tag=JetBrains, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Trae.list, policy=时延优选-日本, tag=Trae, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Alibaba.list, policy=时延优选-日本, tag=Alibaba, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Zhipu.list, policy=时延优选-日本, tag=Zhipu, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/StepFun.list, policy=时延优选-日本, tag=StepFun, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/SiliconFlow.list, policy=时延优选-日本, tag=SiliconFlow, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/MiniMax.list, policy=时延优选-日本, tag=MiniMax, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Xiaomi.list, policy=时延优选-日本, tag=Xiaomi, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Zed.list, policy=时延优选-日本, tag=Zed, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Devin.list, policy=时延优选-日本, tag=Devin, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Nvidia.list, policy=时延优选-日本, tag=Nvidia, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/SpaceXAI.list, policy=时延优选-日本, tag=SpaceXAI, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/LLM-Gateway.list, policy=时延优选-日本, tag=LLM-Gateway, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Speedtest.list, policy=兜底后备策略, tag=Speedtest, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/UURemote.list, policy=DIRECT, tag=UURemote, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/DoubaoIme.list, policy=DIRECT, tag=DoubaoIme, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/WeType.list, policy=DIRECT, tag=WeType, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/Umeng.list, policy=DIRECT, tag=Umeng, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/LAN.list, policy=DIRECT, tag=LAN, enabled=true
https://raw.githubusercontent.com/fzf-labs/loon/main/rules/China.list, policy=DIRECT, tag=CN REGION, enabled=true
```

这些服务规则互不重叠，改某一条的 `policy` 不会影响其他服务。仓库需要公开，Loon 才能拉取 `raw.githubusercontent.com` 链接。添加后在 Loon 中更新远程规则。

## 配置

`configs/all.lcf` 是当前正在使用的配置副本。订阅地址和 MITM 证书已换成空占位，导入后需要自己填回本机的订阅链接。本机完整配置仍以 iCloud 里的 `all` 为准，不要把带订阅 token 的文件提交到这个仓库。

## 规则说明

`rules/SpaceXAI.list` 覆盖 Cursor、Grok、Grok Bot、登录域名和 X：`cursor.sh`、`cursor.com`、`cursorapi.com`、`cursor-cdn.com`、`cursorvm.com`、`anysphere.inc`，以及 `spacexsi.com`、`grok.com`、`grokbot.com`、`x.ai`、`grokusercontent.com`、`grokipedia.com`、`x.com`、`twitter.com`。`rules/Google.list` 覆盖 Google 全家桶，共 61 条，把原先 `Gemini.list` 的 18 条并入其中，同时包含 Google、YouTube、Gmail、Google Play、Android、Firebase、Blogger、Chromium 等域名，不包含 `google.cn`、`googleapis.cn`、`gstatic.cn`。`rules/OpenAI.list` 只包含 OpenAI 相关域名，共 23 条，不包含整站 `stripe.com`、`sentry.io`、`auth0.com`。ChatGPT 自己的 `o33249.ingest.sentry.io` 和 `o207216.ingest.sentry.io` 单独保留。原先 `AI.lsr` 里的其他服务按产品拆成独立规则，`LLM-Gateway.list` 只放剩余的模型 API 和网关。`microsoft.com`、`aliyuncs.com` 只保留具体主机，不包含整站 `bing.com`。`rules/China.list` 只有 `GEOIP,cn`。

`rules/AppleDev.list` 只覆盖 Xcode 真机调试 / Developer Disk Image / TSS 相关主机，共 9 条，策略为 `DIRECT`，且必须排在 `Apple.list` 之前。包含 `gs.apple.com`、`developer.apple.com`、`developerservices2.apple.com`、`appstoreconnect.apple.com`、`idmsa.apple.com`、`gdmf.apple.com`、`mesu.apple.com`、`oscdn.apple.com`、`updates.cdn-apple.com`。不含整站 `apple.com`、`cdn-apple.com`。本机配置另在 `[General]` 为这些域名设置 `real-ip`，避免 Fake IP。

`rules/Apple.list` 覆盖 Apple 服务域名，共 21 条，远程规则策略为 `时延优选-美国`。包含 `apple.com`、`icloud.com`、`mzstatic.com`、`cdn-apple.com` 等后缀。不包含整站 `akadns.net`、`edgekey.net`、`crashlytics.com`，也不包含 `apple.com.cn`、`icloud.com.cn`。

`rules/UURemote.list` 只覆盖网易 UU 远程，共 13 条，策略为 `DIRECT`。包含 `nrd.nie.163.com`、`uuyc.163.com`、`gameviewer.com`、`proxima.nie.netease.com`、`fp.ps.netease.com`，以及 `gv.163.com`、`sentry.netease.com`、`o540343.ingest.sentry.io`、`adl.netease.com` 这些具体主机。不含整站 `163.com`、`netease.com`。整包进程直连写在配置里：`PROCESS-NAME,/Applications/UURemote.app/,DIRECT`，这样会话节点的 UDP 不依赖域名。

`rules/DoubaoIme.list` 只覆盖豆包输入法 macOS 1.1.2，共 10 条，策略为 `DIRECT`。包含 `ime.doubao.com`、`ime-igw.doubao.com`、`frontier-ime.doubao.com`、`shurufa.doubao.com`、`ime.oceancloudapi.com`、`ime-gw.oceancloudapi.com`、`lf-wave.doubaocdn.com`，并用 `audio-ime`、`ime-clip`、`ime-pts-sign` 盖住序号会变的语音长连接和词库 CDN。不含整站 `doubao.com`、`doubaocdn.com`、`bytedance.com`、`zijieapi.com`、`snssdk.com`、`byteimg.com`，也不含 `api-normal.doubao.com`、`speech.bytedance.com`、`pc-mon.zijieapi.com`。整包进程直连写在配置里：`PROCESS-NAME,/Library/Input Methods/DoubaoIme.app/,DIRECT`，设置页和更新进程都在这个包里，语音和监控这些公共主机只在输入法进程内直连。

`rules/WeType.list` 只覆盖微信输入法 macOS 3.0.3，共 5 条，策略为 `DIRECT`。包含 `wetype.weixin.qq.com`、`wetype995.weixin.qq.com`、`wetype.wxqcloud.qq.com`、`wxkeyboardcms-1258476243.file.myqcloud.com`，以及云端联想的 `wx-input-method-test-access.edgeless.cdn.myqcloud.com`。不含整站 `weixin.qq.com`、`qq.com`、`weread.qq.com`、`myqcloud.com`，也不含 `download.weread.qq.com`、`cdn.weread.qq.com`、`oss.weread.qq.com`、`z.weixin.qq.com`、`download.z.weixin.qq.com`、`ios.rqd.qq.com`、`rmonitor.qq.com`。整包进程直连写在配置里：`PROCESS-NAME,/Library/Input Methods/WeType.app/,DIRECT`，设置页、反馈页和更新进程都在这个包里，微信读书 CDN、微信反馈页和 Bugly 这些公共主机只在输入法进程内直连。

`rules/Umeng.list` 覆盖友盟及相关域名，共 28 条，策略为 `DIRECT`。`umeng.com` 的后缀包含 `upush.umeng.com`、`msg.umeng.com`、`ulogs.umeng.com`、`errlog.umeng.com`。另外包含 `umengcloud.com`、`umsns.com`、`umtrack.com`、`um0.cn`、`um1.cn`，以及广告插件里和 `umeng.com` 写在同一段的 `lydaas.com`、`wrating.com`、`mobmore.com`、`whalecloud.com` 等关联域名。不含个推 `getui.com`、`igexin.com`。

`rules/Speedtest.list` 把原先约 18500 条测速服务器主机名收成 `speedtest`、`ookla` 两个关键词。`rules/TikTok.list` 把原先同一 CDN 下的多条主机名收成后缀，并去掉 `cocacola.co.jp`、`courses.snapsolve.com`、`api.snapkit.com`、`engagements.appsflyer.com` 这几个与 TikTok 无关的域名。

## 参考

配置写法以 Loon 官方文档为准。下面这些仓库只作来源说明，本仓库不是它们的镜像。可莉的 `.lsr` 和插件正文没有放进本仓库，插件仍从原地址加载。

### 文档

- [Loon](https://nsloon.app/)
- [Loon 手册](https://nsloon.app/LoonManual/)
- [规则](https://nsloon.app/docs/Rule/)
- [策略](https://nsloon.app/docs/Policy/)
- [策略组](https://nsloon.app/docs/Policy/policygroup)

### 仓库

- [luestr/ShuntRules](https://github.com/luestr/ShuntRules)：可莉的分流规则。`configs/all.lcf` 的配置段和插件入口沿用这份自动配置，作者为 [iKeLee](https://t.me/iKeLee)，插件中心是 [hub.kelee.one](https://hub.kelee.one)。`Telegram`、`TikTok`、`Speedtest`、`AI`、`LAN`、`China` 按本机旧 `.lsr` 重写。
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)：`rules/Telegram.list` 的 40 条与其中的 [Telegram.list](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Loon/Telegram/Telegram.list) 一致，许可证为 GPL-3.0，全文见 `LICENSE-GPL`。
- [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip)：`geoip-url` 使用的 `Country.mmdb`。数据来自 [MaxMind GeoLite2](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data)。
- [P3TERX/GeoLite.mmdb](https://github.com/P3TERX/GeoLite.mmdb)：`ipasn-url` 使用的 GeoLite2 ASN 库。
- [sub-store-org/Sub-Store](https://github.com/sub-store-org/Sub-Store)：`resource-parser` 使用的订阅解析脚本。
- 策略组图标：[Orz-3/mini](https://github.com/Orz-3/mini)、[Koolson/Qure](https://github.com/Koolson/Qure)、[shindgewongxj/WHATSINStash](https://github.com/shindgewongxj/WHATSINStash)。
