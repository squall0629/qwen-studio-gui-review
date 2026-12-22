# Qwen Studio GUI 验收测试报告

> **第二轮补充（2026-12-22，HEAD `2bab602`）**：修复 3 个 P1 与 P2/P3 后重新采集浅色 + 深色各 16 页主截图与 8 张响应式截图，全量 pytest `411 passed, 2 warnings`，定向测试 `16 passed`，两套主题均无 JS 错误。详见 [ROUND2_REPORT.md](ROUND2_REPORT.md) 与 `round2/`。以下为第一轮原始记录。

日期：2026-12-22  
代码基线：`C:\Data\SD`，分支 `master`，HEAD `54878bc`（测试阶段未修改业务代码）。  
审查目录：`docs/FINAL_GUI_REVIEW/`

## 1. 测试环境

- **操作系统**：Windows 11 Pro for Workstations 10.0.26300
- **FastSD 隔离后端**：`127.0.0.1:8098`，由临时脚本 `launch_backend.py` 启动；工作目录为临时 runtime，使用临时 SQLite 工作区、临时 `jobs-history.jsonl`、临时 `workstation.json` 与临时 `results/`，不触碰生产 `8008` 与生产 results。
- **Studio 前端**：`127.0.0.1:8011`，环境变量：
  - `FASTSD_API=http://127.0.0.1:8098`
  - `FASTSD_WORKSTATION_CONFIG=<temp>/workstation.json`
  - `FASTSD_RESULTS_DIR=<temp>/results`
  - `QWEN_STUDIO_PORT=8011`
- **浏览器**：Playwright Chromium（真实页面操作，非 mockup/静态拼图）。
- **后端版本**：`/version` 返回 API 1.46；`/health` 返回 `status=ok`。
- **数据隔离**：所有角色、项目、摄影企划、模板、收藏夹、标签、生成图均写入临时工作区与临时 results；生产环境未写入验收数据。

## 2. 验收数据

通过后端真实接口创建并生成：

- 项目：`春季人像企划`（`p_929dded4f2b8`）
- 角色：`林夏`（`65e67a5520c5`）、`苏晴`（`38bb98d008f0`），均带参考脸图
- 提示词模板：1 个
- 摄影企划：`春日街头人像`（4 镜）、`咖啡馆短篇`（2 镜）
- 收藏夹：`精选人像`；标签：`人像`、`胶片`、`街景`、`静物`、`Qwen`
- 真实 Qwen 生成：角色肖像、风景、Qwen Edit 结果、Qwen photo-set 批次（含联系表与原图）
- 图库最终保留 8 张 SFW 真实 Qwen 图像用于截图；早期 SD 测试图因全局人物提示词产生 NSFW 内容，已通过 `/library/delete` 全部删除并重截图库相关页面。

## 3. 自动化与回归测试

在本轮验收前执行并记录：

- 全量后端测试：`409 passed, 2 warnings`
- Studio E2E 与静态检查：`30 passed`
- 契约快照：`fastsdcpu/tests/contract/api-1.46.json` 已与当前 REST/MCP 契约一致
- 搜索接口专项：`tests/test_search.py` 通过
- 本轮验收未修改业务代码，因此上述结果仍对应当前 HEAD。

## 4. 页面截图（15 张，1440×920）

目录：`screenshots/`

| 文件 | 页面 | 说明 |
|---|---|---|
| `01_dashboard.png` | Dashboard 总览 | 快捷操作、最近作品/项目/角色/摄影企划、服务状态、最近活动；暴露卡片重叠与摄影企划空态问题 |
| `02_generator_default.png` | Generator 默认 | 千问文生图空状态，五列布局（侧栏/上下文/参数/成品/Inspector） |
| `03_generator_result.png` | Generator 已生成结果 | 真实 Qwen 文生图完成，结果 512×768、seed、耗时与操作按钮 |
| `04_qwen_edit.png` | Qwen Edit | 真实参考图编辑：咖啡馆人像改为傍晚海边背景，保留人物与毛衣 |
| `05_gallery_grid.png` | Gallery 网格 | 8 张真实作品瀑布流，顶部搜索与筛选区 |
| `06_gallery_filters.png` | Gallery 筛选 | 按 Qwen 模型筛选后显示当前条件 chip |
| `07_gallery_lightbox.png` | Gallery Lightbox | 灯箱大图、缩放条、右侧 Inspector、版本树与操作按钮 |
| `08_gallery_compare.png` | Gallery 双图对比 | 两张人像并排对比，右侧 Inspector 与底部明细表 |
| `09_characters_list.png` | Characters 列表 | 角色编辑器、参考脸、角色资产库卡片；暴露跨模式结果残留 |
| `10_characters_detail.png` | Characters 详情 | 载入历史批次后的套图结果与联系表 |
| `11_photoshoots.png` | Photoshoots 企划与镜头 | “咖啡馆短篇”结果总览、联系表、镜头列表与编辑表单 |
| `12_region_edit_mask.png` | Region Edit 蒙版 | 海岸源图 + 矩形蒙版选区、形状/笔刷控件与编辑指令 |
| `13_image_analysis.png` | Image Analysis | 肖像图人脸框、图片元数据、项目/标签/收藏夹信息 |
| `14_tasks.png` | Tasks | 14 条真实任务历史，状态/耗时/提示词/重试与详情按钮 |
| `15_settings.png` | Settings | 推理后端设置、高级 API/数据库/日志诊断；显示隔离环境 API 8098 |
| `16_command_palette_search_error.png` | 补充证据：Ctrl+K 搜索错误 | 输入“林夏”后显示“搜索失败：请求的资源不存在或服务版本不匹配…”，对应审计 P1-1 |

## 5. 响应式截图（8 张）

目录：`responsive/`

| 文件 | 页面 | 视口 | 说明 |
|---|---|---|---|
| `generator_1440x920.png` | Generator | 1440×920 | 与主截图 02 对照可见上下文栏显隐不一致（见审计 P3-3） |
| `generator_1280x800.png` | Generator | 1280×800 | 隐藏上下文栏，参数/成品/Inspector 三列 |
| `generator_1040x700.png` | Generator | 1040×700 | 隐藏 Inspector，参数列偏窄且徽标裁切 |
| `gallery_1440x920.png` | Gallery | 1440×920 | 网格与筛选栏完整显示 |
| `gallery_1280x800.png` | Gallery | 1280×800 | 筛选栏换行，网格重排 |
| `gallery_1040x700.png` | Gallery | 1040×700 | 筛选栏三行，网格自适应无横向溢出 |
| `characters_1440x920.png` | Characters | 1440×920 | 角色编辑 + 资产库 + 空成品状态 |
| `characters_1040x700.png` | Characters | 1040×700 | 角色编辑 + 资产库，底部内容可滚动 |

## 6. 操作录屏

目录：`recordings/`

- 文件：`recordings/qwen_studio_walkthrough.mp4`（5.3 MB，H.264 + yuv420p，便于在线播放）与 `recordings/qwen_studio_walkthrough.webm`（36.2 MB，原始录制）
- 分辨率：1440×920
- 时长：252.2 秒（约 4 分 12 秒）
- 流程：
  1. 启动并打开 Studio（真实加载临时后端数据）
  2. Dashboard 总览浏览
  3. 进入 Generator，输入英文 Prompt 与 seed，提交真实 Qwen 文生图
  4. 切到 Tasks 查看任务状态，返回 Generator 等待并查看结果
  5. 打开 Gallery，查看网格，按模型筛选、点标签、清除筛选
  6. 打开 Lightbox，缩放、下一张、关闭
  7. 多选两张作品进入双图对比并退出
  8. `Ctrl+K` 打开命令面板，输入“林夏”演示全局搜索（真实呈现 Studio 代理 404 错误）
  9. 使用命令面板命令跳转角色套图、打开作品库，并在作品库搜索“海岸”打开作品灯箱
  10. 使用命令面板命令跳转摄影企划、项目
  11. 打开通知中心、设置页并滚动查看

> 说明：录屏中 Ctrl+K 全局搜索失败是当前真实缺陷（见 `GUI_AUDIT.md` P1-1），未用 mock 或补丁掩盖；其余导航通过命令面板命令与作品库搜索完成真实演示。

## 7. 安全与隔离检查

- 未修改 FastSD 生产服务监听配置；生产服务仍监听 `0.0.0.0:8008`，局域网地址 `http://192.168.31.141:8008/health` 可访问（验收结束时复检）。
- 未停止生产 `8008`；验收使用的 `8098` 与 `8011` 为独立临时实例。
- 发布材料不包含 Civitai API token、模型权重、生产 results 或个人隐私内容；截图中的路径均为本机临时验收目录。
- 审查期间未改动任何业务代码；仅新增 `docs/FINAL_GUI_REVIEW/` 材料。

## 8. 已知限制

- 为保证录屏在 3–5 分钟内，未在视频中演示所有长耗时功能（如完整角色套图重生成、换脸、2× 超分、局部编辑实际提交）；这些功能在后端与截图数据准备阶段已真实调用。
- 截图与录屏使用隔离临时后端 `8098`，因此 Settings 页显示 8098 与临时路径，而非生产 8008。
- 浏览器验收为 Playwright Chromium 自动化真实操作，不包含人工鼠标手感与多显示器 DPI 主观评价。
- 审计问题均为实际观察或接口/代码定位，未虚构问题；部分 P2/P3 为体验优化建议，不影响功能正确性。

## 录屏元数据

- 主文件：`recordings/qwen_studio_walkthrough.mp4`，252.24 秒，1440×920，5,548,740 bytes，H.264（libx264 crf 23）+ yuv420p，`+faststart`
- 原始文件：`recordings/qwen_studio_walkthrough.webm`，37,975,914 bytes，Playwright Chromium 原始录制
- 录制脚本：Playwright `record_video_dir`，真实点击/输入/等待任务完成；录制结束时页面 `JS_ERRORS []`
