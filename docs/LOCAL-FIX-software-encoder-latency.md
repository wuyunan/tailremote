# 本地修复：软件编码器帧延迟优化（Intel/无硬件编码器 Mac）

## 背景

在无 VideoToolbox 硬件编码器的 Mac（如本机 AMD Ryzen 7 8845HS + Radeon 780M）上，
TailRemote 使用软件 H.264/HEVC 编码器。但实测发现：

- `tailremote status` / `/api/sessions/:id/stats` 的 `avgEncodeMs` 高达 **~700ms**
- viewer 拖拽窗口有明显延迟（~500ms+）
- 鼠标移动同步，但窗口拖拽/大面积画面变化时延迟明显

## 根因

`TailRTCBackend+Video.swift` 的 `pushVideoFrame` 在调用
`VTCompressionSessionEncodeFrame` 后，**不逐帧调用 `VTCompressionSessionCompleteFrames`**。

VideoToolbox 软件编码器在此模式下会**内部缓冲多帧**，导致每帧从"提交"到"回调输出"
的延迟累积（实测 500~900ms/帧）。硬件编码器通常不需要此调用，但软件编码器必须主动
刷新才能及时输出。

### 实测验证

独立测试（软件 H.264 1080p@30fps，提交后立即调用 vs 不调用 `CompleteFrames`）：

| 模式 | 平均帧延迟 | 最大帧延迟 |
|------|-----------|-----------|
| 每帧调用 `VTCompressionSessionCompleteFrames` | **18.4ms** | 140.6ms |
| 不调用（TailRemote 现状） | **535.1ms** | 925.1ms |

## 修复

在 `pushVideoFrame` 的 `VTCompressionSessionEncodeFrame` 成功后，**总是调用**
`VTCompressionSessionCompleteFrames(session, untilPresentationTimeStamp: pts)`，
强制编码器立即输出当前帧（原代码仅在 TailVision 第一帧时通过
`drainFirstFrameIfNeeded` 调用）。

修改文件：`macos/Sources/TailRemote/Media/TailRTCBackend+Video.swift`

```swift
guard encStatus == noErr else {
    tailVision?.failed(sequence)
    if shouldForceKF { armKeyFrame() }
    return false
}
// 强制软件编码器立即输出帧（软件编码器需要，否则内部缓冲导致高延迟）
VTCompressionSessionCompleteFrames(session, untilPresentationTimeStamp: pts)
tailVision?.drainFirstFrameIfNeeded(session)
return true
```

## 验证标准

1. 重建并重启 host
2. viewer 连接后，`/api/sessions/:id/stats` 的 `avgEncodeMs` 应 **< 100ms**
3. 拖拽窗口延迟应显著降低（肉眼可感知）

## 影响范围

- 仅影响软件编码器路径（硬件编码器调用 `CompleteFrames` 无害，标准做法）
- 不影响 TailVision（其 `completeFrames` 默认值即 `VTCompressionSessionCompleteFrames`）
- 不改变协议/格式，纯 host 端编码刷新行为
