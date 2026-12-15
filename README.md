# 八达岭长城 · G1 徒步

一个单页浏览器演示：Three.js 搭的八达岭长城场景里，一台宇树 G1 人形机器人靠 MuJoCo WASM 物理仿真，踩着真台阶自己迈步走完全程。

页面没有用任何预渲染动画或视频——机器人怎么迈腿、手臂怎么摆，都是在浏览器里实时算出来的。

## 怎么看

用任意静态文件服务器打开本目录即可（需要联网，Three.js 和 MuJoCo 从 CDN 加载）：

```bash
git clone https://github.com/xiongy26/great-wall-g1.git
cd great-wall-g1
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

操作：

- **视角**：跟拍（默认）/ 头部相机（机器人第一视角）/ 自由看（拖动旋转、滚轮缩放、右键平移）
- **速度**：1×–5×，默认 2×
- **出发点**：城墙西头或四座烽火台前，直接跳过去，不用从头等
- 左上角实时显示已走距离、所在城墙段和速度

## 场景里有什么

按八达岭的布局还原：城墙顺山脊大起大落（有坡度很大的「好汉坡」段）、西头关城牌坊（「居庸外镇」匾额）、好汉坡石碑、四座敌楼（四面开窗、屋顶带脊线）、垛口、烽火台门洞。机器人从牌坊下穿过出发，走过石碑，最终沿城墙走到东头停住。

## 机器人怎么走（技术要点）

- **物理**：MuJoCo WebAssembly（`@mujoco/mujoco`），物理步长 0.002 秒，机器人本体和场景碰撞体都在物理引擎里。G1 模型为 29 自由度（双腿、腰、双臂），外观使用宇树官方 STL 网格（做过减面，原始文件约 20MB，减面后约 4.6MB）。
- **行走策略**：使用开源策略 [aidana-burabayeva/g1-humanoid-locomotion](https://github.com/aidana-burabayeva/g1-humanoid-locomotion) 的 `model_33800`（在 MuJoCo Lab 中训练的感知型步态策略）。它输入 283 维观测：本体感知（陀螺仪、投影重力、关节位置/速度、上一步动作、速度指令）+ 187 点高度扫描；输出 29 维关节动作。策略权重由 ONNX 导出后以 base64 内嵌在本页 `index.html` 里，网页端用手写 JavaScript 前向计算跑推理（结构：归一化 + 三层 ELU MLP：283→512→256→128→29），控制频率 50Hz。
- **台阶是真的**：长城坡面被切成一级级真实台阶（每级沿路 0.3 米，最陡处每级高约 0.085 米）。物理碰撞盒、画面里的台阶块、以及策略的高度扫描三者用同一份台阶数据生成，脚踩哪里看到哪里。转向由路点跟踪给出速度指令，策略自己平衡迈步。
- **自碰撞关掉**：按 mjlab 的 `FULL_COLLISION_WITHOUT_SELF` 配置，机器人自身各部位之间不碰撞（对外碰撞——脚踩台阶、腿碰墙体——都保留）。实测发现浏览器里经典 MuJoCo 的自碰撞接触力会持续把步态带偏（横着走然后摔倒），关掉之后走稳；代价是极近距离下手臂摆到躯干位置可能穿模，正常步态幅度下基本看不出来。

## 已知限制

- `model_33800` 是作者的实验版权重，在其留出测试（mjlab）中整条含 10cm 台阶的路线成功率约 83–88%，所以页面里机器人偶尔摔倒属于正常物理结果，点出发点按钮即可重来。仓库里的正式版 `model_28996` 成功率数据更好，但台阶上限只有约 5 厘米。
- 台阶级高按坡度生成，上限约 0.085 米；15 厘米以上的台阶这个策略走不上。
- 跟拍相机在机器人钻烽火台门洞的几秒可能会短暂卡进墙体，属已知的相机跟随问题。
- 首次打开需要联网加载 Three.js 与 MuJoCo WASM（CDN，几 MB），加载后可离线（浏览器缓存）。

## 文件结构

```text
.
├── index.html          # 整个页面：场景、物理、策略推理都在这一个文件里（含内嵌策略权重）
├── meshes/             # G1 官方网格模型（STL，减面后）
├── licenses/           # 第三方组件许可证原文
├── LICENSE             # 本项目代码的许可证（MIT）
├── THIRD_PARTY_NOTICES.md
└── README.md
```

除 `index.html` 引用的 `meshes/` 外没有其他本地依赖；Three.js 与 MuJoCo 通过 CDN 以 ES Module 方式加载。

## 致谢与许可证

- 页面代码与场景：MIT，见 [LICENSE](LICENSE)。
- G1 行走策略权重：[aidana-burabayeva/g1-humanoid-locomotion](https://github.com/aidana-burabayeva/g1-humanoid-locomotion)（Apache-2.0），见 [licenses/Apache-2.0-aidana.txt](licenses/Apache-2.0-aidana.txt)。
- G1 网格模型与机器人描述：Unitree Robotics（BSD-3-Clause，网格已减面修改），见 [licenses/Unitree-BSD-3-Clause.txt](licenses/Unitree-BSD-3-Clause.txt)。
- 机器人物理模型参数（关节结构、惯量、执行器刚度/阻尼）源自 MuJoCo Lab / unitree_rl_mjlab 的 G1 配置（Apache-2.0）。
- Three.js（MIT）与 MuJoCo WebAssembly（Apache-2.0）通过 CDN 加载，未打包进仓库。

详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
