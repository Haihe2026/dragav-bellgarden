# 铃花小夜曲

![一只萤火虫飞过湖边的四朵花，每碰一朵就留下一点光](preview.gif)

[有声正片](demo.mp4) · [第四声落点](example.png) · [双语提示词](prompts.md)

下载 [index.html](index.html) 原文件，在浏览器中打开即可离线玩。点 **Sound** 开声，选 **Low bloom** 或 **High bloom**，画面会停在第二朵花。把进度拉回开头点 **Play**。轻点画面暂停，播放结束可点 **Replay**。

听第二声从 G5 升到 D6，看萤火虫如何改道。**Save PNG** 保存当前画面。**Path kit** 下载所选路线的 ZIP。上方动图静音，有声版为低花路线，1408 × 768，24 帧每秒，共 124 帧。

## 试做轨迹

[DragAV](https://huggingface.co/guangzhaoli/DragAV) 为 MiniMax-H3 FL2VA 增加点轨迹控制。这里的短片与铃声用 Canvas 和 Web Audio 原创，未调用模型。高低两包分开解压，每包含一条 cases.jsonl 图文记录、frames 目录下的 704 × 384 首帧和 tracks 目录下的 NPZ 轨迹。坐标原点在左上，单点 124 帧均有效。

已核对[作者的数据格式](https://github.com/guangzhaoli/DragAV/blob/main/dragav/data.py)并用 NumPy 读回两种路线。未实测上游推理，有 GPU 环境时可按[作者说明](https://github.com/guangzhaoli/DragAV)另行配置并核对相关许可。音高及触花时刻是本片的设计目标，模型输出可能不同。

## 做一张封面

把[第四声截图](example.png)放进 [Teruns 封面工具](https://teruns.com/youtube-thumbnail?utm_source=github&utm_medium=bellgarden&utm_campaign=ai_thumbnail&utm_content=youtube-thumbnail)。标题分两行填 GARDEN 和 BELLS，短标签填 FOUR NOTES。保留默认布局，让萤火虫停在标题右侧，保存 PNG。封面步骤只用一张图。

本仓原创内容采用 [MIT](LICENSE) 许可，不含上游权重或素材。
