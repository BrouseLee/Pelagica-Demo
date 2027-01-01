<div align="center">

# Pelagica · 远洋观察手册

**[▶ 在线观看 · Watch the film](https://brouselee.github.io/Pelagica-Demo/?zh)**　 ·　 **[Watch in English](https://brouselee.github.io/Pelagica-Demo/?en)**　 ·　 **[Windows x64 试玩 · Play](https://github.com/BrouseLee/Pelagica-Demo/releases/download/v1.3.1/Pelagica-Windows-x64-1.3.1.zip)**

[![跟随长尾鲨进入沙丁鱼群，点击播放影片 · Click to watch Pelagica](docs/stills/shoal.jpg)](https://brouselee.github.io/Pelagica-Demo/)

*点击封面，直接在浏览器播放。中英文各有一部完整影片，切换语言时保留播放进度。*  
*Click the cover to watch in your browser. Switch between the Chinese and English films without losing your place.*

**02:29**　 ·　 Unity 6　 ·　 [1080p 中文下载](https://github.com/BrouseLee/Pelagica-Demo/releases/download/v1.3.1/Pelagica-ZH.mp4) · [1080p English film](https://github.com/BrouseLee/Pelagica-Demo/releases/download/v1.3.1/Pelagica-EN.mp4)　 ·　 [操作说明 / Controls](https://github.com/BrouseLee/Pelagica-Demo/releases/latest)

</div>

## 从潜水员的视角看海洋 · A diver’s view

潜水时，呼出的一串气泡会让长尾鲨游远吗？为什么海龟游到水面时，只探出一点点鼻子？**Pelagica** 从一个 VR 毕业项目发展而来。你可以在十分钟里潜入浅礁、跟随捕猎的长尾鲨，或停在两万条沙丁鱼中间，看看第一条转弯的小鱼怎样带动身边的同伴。

Will a trail of bubbles send a thresher shark away? Why does a turtle barely break the surface to breathe? **Pelagica** began as a VR graduation project. In a ten-minute dive, explore the reef, follow a hunting shark or stop in the middle of 20,000 sardines and watch a turn spread through the shoal.

| 01　浅礁相遇 · Reef encounters | 02　海龟换气 · Surfacing |
| :--- | :--- |
| ![浅礁中的鱼群与潜水员视野](docs/stills/reef.jpg) | ![蠵龟在水面吸气](docs/stills/turtle.jpg) |
| 慢慢靠近鲸鲨，观察它怎样让行。屏息等待长尾鲨，再呼出气泡，看看它如何反应。 | 游动消耗氧气，滑行节省力气。海龟会预留上浮所需的氧气，鼻孔露出水面才能补充储备。 |
| Approach a whale shark to see it change course. Hold your breath near a thresher, then exhale to see its response. | The turtle budgets oxygen for the ascent. Gliding saves energy, and only a breath at the surface restores oxygen. |

| 03　甩尾捕猎 · Tail strikes | 04　两条长尾鲨 · Two hunters |
| :--- | :--- |
| ![长尾鲨过顶甩尾](docs/stills/hunt.jpg) | ![两条长尾鲨从不同方向接近鱼群](docs/stills/pair.jpg) |
| 350 条鱼的小群便于观察一次捕猎。长尾鲨以过顶甩尾为主，也能对受伤或落单的鱼侧向补击。扑空后，鲨鱼会调整位置，鱼群则重新聚拢。 | 两条鲨鱼分别管理饥饿值和捕猎阶段。出击前先检查前方有没有鱼，同伴刚得手时就退向侧翼。 |
| Follow a hunt among 350 fish. The shark usually strikes overhead and can sweep sideways at a weakened or isolated fish. After a miss, the shark repositions while the shoal regroups. | Each shark has its own hunger level and behaviour state. It checks for prey ahead before striking and yields after the other shark scores a hit. |

| 05　鱼群内部 · Inside the shoal | 06　蝠鲼进食 · Feeding rays |
| :--- | :--- |
| ![潜水员身边的沙丁鱼](docs/stills/diver.jpg) | ![蝠鲼群旋涡进食](docs/stills/manta.jpg) |
| 潜水员进入鱼群中心后，鲨鱼暂时退开，鱼群从不同高度绕过潜水员。 | 翻跟头能让蝠鲼反复游过一团食物。许多蝠鲼同向游动时，就能观察到旋涡进食。 |
| The sharks pull back when the diver enters the shoal. Fish pass above, below and around you. | A somersault brings a ray through the same patch of food again. Watch groups of rays circle together as they filter plankton. |

## 两万条沙丁鱼如何一起转向 · GPU Boids

- **邻居搜索 / Neighbour search**　每条鱼根据邻居调整间距、方向和聚集程度。GPU 把水域划成三维网格，每条鱼只查询所在格及周围 26 格，每格最多采样 64 个候选。  
  Fish separate, align and regroup. A compute shader searches the current grid cell and its 26 neighbours, sampling up to 64 candidates per cell.
- **逃逸反应 / Escape waves**　鲨鱼靠近时，附近的小鱼会加速、转向。邻居的反应把警报传向远处。鱼群从鲨鱼两侧分流，再向后合拢。  
  Nearby fish accelerate and turn. Neighbours relay the alarm, allowing the school to split around the shark and close behind it.
- **绘制与判定 / Rendering and interaction**　GPU 根据距离选择三档模型细节，批量绘制鱼群。每条鱼保留固定编号，CPU 异步读取状态，判定尾击、眩晕和进食。  
  Indirect instancing draws three levels of detail. Stable fish IDs and asynchronous readback let the CPU resolve strikes, stunned prey and feeding.

## 水下摄影 · Underwater photography

[从 01:56 看中文演示](https://brouselee.github.io/Pelagica-Demo/?zh&chapter=camera) · [Start the English camera demo at 01:56](https://brouselee.github.io/Pelagica-Demo/?en&chapter=camera)

| 举机拍摄 · Raise the camera | 拉远取景 · Zoom out |
| :--- | :--- |
| ![相机背屏观察蝠鲼](docs/stills/camera-zh.jpg) | ![Wide view of the feeding rays](docs/stills/framing-en.jpg) |

按鼠标**右键**举起或放下防水相机。背屏初始放大约 **2.10×**。向下滚动鼠标滚轮，平滑缩回 **1.00×**，按**左键**拍照。手和机身不会出现在照片里。

**Right-click** to raise or lower the underwater camera. Scroll from **2.10×** back to **1.00×** to fit more of the scene on the rear display. **Left-click** to take a photo without the hands or camera in the frame.

## 带回一组照片 · Your dive exhibition

![游戏影展，照片左侧展示，右侧显示物种与行为说明](docs/stills/exhibit-zh.jpg)

快门会记录画面中可见的物种和当时的行为。最多拍 15 张，按 **Tab** 回看，潜水结束后进入影展。物种名保留中英文，说明只显示所选语言。照片仅保留到本次体验结束。

Photographs record the visible subject and its behaviour at that moment. Take up to 15 photos and press **Tab** to browse. The final exhibition keeps both species names and displays notes in the selected language. Photos last for one dive.

## 开始体验 · Getting started

完整解压 [Windows 试玩包](https://github.com/BrouseLee/Pelagica-Demo/releases/download/v1.3.1/Pelagica-Windows-x64-1.3.1.zip)，运行 **Pelagica.exe**。按 **1–6** 切换观察点，**WASD** 游动，**Q / E** 下潜或上浮，按住 **空格** 最多屏息 20 秒，**鼠标左键** 拍照，**Esc** 暂停或结束，**L** 切换语言，**F11** 切换全屏。无需头显、Unity 或 Blender。

Extract the full ZIP and run **Pelagica.exe**. Use **1–6** for dive sites, **WASD** to swim, **Q / E** to descend or ascend, **Space** to hold your breath for up to 20 seconds, **left click** for photos and **Esc** to pause or finish. Use **L** to change the language and **F11** for fullscreen. No headset, Unity or Blender required.

> 这是科普模拟。双鲨配合和时间尺度经过简化。影片包含慢动作、跟拍和专门的水线镜头。浏览器可观看影片，互动试玩需要 Windows x64 和支持计算着色器的显卡。  
> This educational simulation simplifies hunting coordination and time. The film includes slow motion, tracking shots and a custom waterline. Watch in a browser or play on Windows x64 with a compute-capable GPU.
