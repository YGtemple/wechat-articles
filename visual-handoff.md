# 视觉与兼容性安装交接

本地紧凑验收通过，staged HTML/manifest 已原样安装；未进行微信后台动作。

- 最终正文：[minimax-m4-wechat.html](deliverables/minimax-m4-wechat.html)，21,520,201 bytes，SHA-256 `1b0bb18b300091e62acdc812a8b4490682a7624c5bc9165613aaff2ea45ca788`。
- 主图片清单：[image-manifest.json](research/minimax-production/image-manifest.json)，21,580,877 bytes，SHA-256 `f19ed2416113081fb8f010b346ce10ee05030b199808df9560ff783fc771da45`。
- 完整交接：[final-handoff.json](research/wechat-paste-20261206/compatibility/final-handoff.json)，包括51图按序绝对本地路径、MIME、bytes、尺寸与SHA-256。转换图选normalized_path，未转换图选local_path，均与正文内嵌字节一致。

51图全部完整解码：15 JPEG、36 PNG；最大单图768,425 bytes，最大边4096；30图已转换、21图逐字节保留。正文、51条图注、图序及除img src外的HTML字节完全相同。没有缩文、拆文或改动旧素材。

复用[静态报告](research/wechat-paste-20261206/compatibility/static-acceptance.json)：实际退出码0，33 pass、8 manual_review、0 fail；正文无TBD占位。复用[四宽报告](research/wechat-paste-20261206/compatibility/mobile-audit/run-20261206T070519Z-8ac36f25/report.json)：360/390/414/430均退出0，每宽51图加载成功、无横向溢出、无失败/未完成检查；203个现存截图文件hash与报告吻合。没有重跑转换或四宽截图。

实际打开转换后封面、价表、混合成本图、原50.18MP图，以及对应360px截图。价表$0.80/$3.10/$0.05和单位、混合成本95%/100:1/$0.1173均可辨。原50.18MP图已缩至4096×2822，转换图的Expert/Training/Throughput/Time/With-Without等标签可辨；360px全图细字较小，需放大阅读。未据此宣称全篇逐屏人工验收或真实微信手机预览完成。

证据缺口：旧转换脚本原执行退出码未留存，记为null而不推定0；原样安装的manifest引用compatibility-report.json，但该旧引用目标不存在，可用证据是本次交接、conversion-map、静态与四宽报告。首次安装前检查退出1是读取换行规范化造成的比较误差，改为两侧同样decode原始字节后通过，HTML字节未修改。

用户要求12月7日08:00发布。草稿保存、重开、真实微信预览及定时发布均由主代理继续；本子代理未登录、上传或发布。
