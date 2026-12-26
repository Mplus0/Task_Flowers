# Task_Flowers 机器人插花多模态数据集

大数据分析课程期末作业 · 全量数据参考版，选用 20261113_v1_source_videos。统计单位是训练片段。混合集有 **1,513 条、396,580 帧**，其中 491 条是人工接管片段。一次原始录制可以产生多条片段。原始长视频帧数不能直接加总为训练帧数。

| 数据范围 | 训练条数 | 验证条数 | 训练帧 | 验证帧 | 总帧 |
|---|---:|---:|---:|---:|---:|
| 三视角基线 | 341 | 37 | 128,716 | 14,321 | 143,037 |
| 专家示范 | 917 | 105 | 302,973 | 34,899 | 337,872 |
| DAgger 纠正 | 416 | 75 | 49,390 | 9,318 | 58,708 |
| 混合 | 1,333 | 180 | 352,363 | 44,217 | 396,580 |

## 参考资料

[**浏览全部 1,513 条轨迹**](catalog/README.md) · [三视角视频样例](samples.md) · [轨迹与划分索引](episodes.csv) · [文件数量及原始大小](inventory.csv) · [构建清单](mixed/build_manifest.json) · [片段审核记录](mixed/clip_reviews.json)

本目录收录全部 **3,378 个源视频（5,750,812,152 字节）**，覆盖头部、左腕、右腕三视角。多个纠正片段可共用同一段录制。样例页只列举 17 条，完整视频请从[轨迹目录](catalog/README.md)按划分和编号查找。

| 目录 | 内容 |
|---|---|
| [baseline](baseline/) | 20261105 三视角基线的 Parquet、元数据、归一化参数和原始划分 |
| [mixed](mixed/) | 混合训练表格、任务指令、源录制与片段的对应关系、审核和全部源视频 |
| [gta_vla](gta_vla/) | 专家示范的花名、目标框、操作阶段及位姿标注 |
| [recap](recap/predictions/) | 专家示范的价值预测、优势、正样本和强制纠正标记 |

## 统计口径

- 378 条基线均属于 1,022 条专家示范。轨迹 ID、划分、状态、动作、时间戳与三路视频均核对一致。为保留原实验的字段和编号，基线另存原版 Parquet。合并统计时每条 source_id 只计一次。
- [轨迹索引](episodes.csv) 每行是一条混合轨迹。domain 为 expert 或 dagger，split 为 train 或 val。baseline_episode 非空表示属于基线。两套原始划分分别保留在各目录的 train 和 val 中。
- 混合 Parquet 中 source_domain 为 0 表示专家示范，1 表示人工接管纠正。状态和动作各 7 维。采集有效不代表插花成功。纠正数据只统计被选中的人工片段。
- 视频为 640 × 480、30 帧/秒。[轨迹索引](episodes.csv) 的三列 observation.images 路径均相对本目录。start 为起始帧，end 为结束位置（不含），与 source_frame_index 对齐。为避免重复存储，原始元数据中的 videos 路径通过[视频映射](video_links.csv)对应到 mixed/source_videos 内的源文件。
- inventory.csv 的大小是各组 Parquet 和去重源视频的字节总数，不含标注与元数据。混合集原有 4,539 个视频引用，实际对应 3,378 个源文件。各组存在重叠，大小不能直接相加。

## 专家示范的附加标注

- `mixed/base_manifest.json` 包含中英文花名、阶段、原始帧范围、相机投影参数及标注审核状态。阶段范围按原清单使用闭区间。抓取位姿仍标为待复核。视频 bundle_path 相对 mixed，标注文件校验路径相对 gta_vla。
- `gta_vla/episodes/<source_id>.jsonl.gz` 每帧一行，stage 表示操作阶段，cot 中的 box_start 和 box_end 标记目标框。配套 NPZ 保存帧映射和有效训练窗口，poses 目录保存末端位姿。
- `recap/predictions/{values,labels}/` 用索引中的 recap_file 关联。用 NumPy 读取 values、advantage、positive、forced_correction。阈值见 labels/manifest.json。仅纳入与 1,022 条专家示范匹配的结果，纠正片段无此版本的配套预测，空白表示缺失。

## 数据范围与隐私

已移除操作员和审核者标识、相机序列号及服务器绝对路径。未收录模型、优化器、缓存或训练日志。构建记录中的历史摘要用于追溯原始输入，本目录文件以 [SHA256SUMS](SHA256SUMS) 为准。视频保留原始画面，公开分享前需确认数据使用权限与画面隐私。
