# 快速启动

## 安装依赖

```bash
pip install -e .
```

## 启动 Web 服务

```bash
# 必须加 --ws-ping-interval 0，否则推流时 WebSocket 会因心跳超时断开
uvicorn web.app:app --ws-ping-interval 0 --host 0.0.0.0 --port 9000 --reload
```

浏览器打开 http://localhost:9000

## 功能说明

- **数据库管理**：增删改查船只舷号
- **视频 Demo**：上传视频 → YOLO 检测 + VLM 识别 → H.264 实时推流 + 识别日志
- **摄像头 Demo**：浏览器摄像头 / 服务器摄像头 / RTSP → 实时识别推流

## v2.1 新增

- **pipe 缩放**：前端滑块控制输出帧下采样倍率（0.2x~1.0x），INTER_AREA 算法，降低传输带宽
- **识别日志**：视频下方实时显示识别结果（弦号+匹配），绿字=精确、黄字=语义、红字=未命中，自动清空
- **drain 修复**：移除 `drain()` 阻塞调用，由 OS pipe 天然背压，解决 40s 卡顿问题

## 参数说明

| 参数 | 说明 |
|------|------|
| `--ws-ping-interval 0` | 禁用 websockets 内置心跳，防止推流 TCP 缓冲满时连接崩溃 |
| `target_fps` | 目标帧率，低于源帧率时自动跳帧减少计算量 |
| `capture_fps` | 摄像头模式：浏览器推送到后端的帧率 |
| `process_every` | VLM 推理间隔（每 N 帧推理一次） |
| `detect_every` | YOLO 检测间隔（每 N 帧检测一次） |
| `pipe_scale` | 输出帧缩放系数（0.2~1.0），降低 pipe 传输量 |
