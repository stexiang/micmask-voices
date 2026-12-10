# micmask-voices

MicMask 模型仓库（自用）。音色：**秧秧（鸣潮中配）** —— 中文女声 RVC v2 40k，流式 48k 输出，QDQ int8。

## 用法

MicMask → 设置 → 模型仓库 → 添加仓库 → 填本仓库地址：

```
https://github.com/stexiang/micmask-voices
```

App 会自动取 `models.json`。

## 参数

音高 **+12**（男声→女声）｜检索比例 **0.42**｜无声段保护 **0.25**｜共振峰 **+1**｜音高算法 RMVPE

## 文件

- `models/yangyang/yangyang_stream_qdq.onnx` 标准档 0.35s 块
- `models/yangyang/yangyang_stream_b50_qdq.onnx` 省电档 0.55s 块
- `base/hubert_dyn8.onnx`、`base/rmvpe_q8.onnx` 基础模型

## 检索索引（可选，需手动导入）

App 的仓库通道白名单只收 `*_stream_*.onnx`，清单里写 `_stream_index.bin` 会报「文件名不合法」，
所以索引不放进清单。需要检索（音色更贴）时：

1. 浏览器下载本仓库根目录的 `Yangyang_compressed.index`（31.6 MB，faiss 原始索引）
2. MicMask → 变声 → AI 变声 → 导入模型 → **只选这个 `.index`**（文件名含音色名 `yangyang`，会挂到该音色上）

不导入也能用：检索关闭时咬字更清楚，只是音色没那么贴原角色。

## 来源与授权

音色权重来自 [Richopera/Yangyang-rvc-v2](https://huggingface.co/Richopera/Yangyang-rvc-v2)，
遵循其《Richopera游戏角色音色权重使用协议 v1.0》（基于 CC-BY-NC-4.0）：**仅供个人非商业使用**，
不得商用、不得用于违法或冒充用途。转换使用 MicMask 自带 `tools/convert_rvc.py`。

角色cv与语音模型署名见 `NOTICE.md`。
