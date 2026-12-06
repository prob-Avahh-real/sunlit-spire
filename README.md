# 晴光碑谷 (Sunlit Spire)

纪念碑谷风格的等距旋转解谜，主题偏明快晴空：珊瑚、薄荷、黄油色建筑，阳光与云层背景。

## 目标平台

| 平台 | 方式 | 产出 |
|------|------|------|
| 🍎 iOS | Capacitor → Xcode | IPA |
| 🤖 Android | Capacitor → Gradle | APK |
| ⌚ 手表 | 窄屏自适应 | 同 APK |
| 💍 智能戒指 | DeviceOrientation | 倾斜转向 |
| 🦯 智能手杖 | DeviceMotion | 轻点寻路 / 摆动转向 |

## 玩法

- 点击地砖：角色沿连通路径行走
- 拖动彩色旋钮：旋转建筑组，改变通路
- 到达金色光门过关
- 5 关：晨光第一步 → 旋转廊桥 → 双塔对齐 → 折角回廊 → 日冕之环

### 智能硬件

| 输入 | 动作 |
|------|------|
| 戒指左右倾 | 旋转当前/第一座塔 |
| 手杖轻点（加速度尖峰） | 尝试走向光门 |
| 手杖左右摆 | 旋转第一座塔 |

## 技术栈

- Canvas 2D 等距渲染 + BFS 寻路
- Capacitor 原生包装
- DeviceOrientation / DeviceMotion

## 构建

```bash
npm install
./build.sh          # 同步 www + 打 Android debug APK
```

改 `index.html` 后需复制到：

- `www/index.html`
- `android/app/src/main/assets/public/index.html`（`npx cap sync` 或 `./build.sh`）
