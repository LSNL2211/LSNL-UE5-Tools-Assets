# 玉貔貅 · UE5.1

[材质使用说明](材质使用说明.md) 包含换色、白棉、透光、光泽和局部散射的调整方法。

使用 UE 5.1.1 打开 PixiuJade.uproject，默认进入唯一的展示关卡 L_Pixiu_Jade_Studio。在大纲中右键 CAM_Pixiu_Jade_Studio，选择「驾驶」，按 G 隐藏辅助图标，画幅 16∶9。机位对应 36 秒运镜版约 10.04 秒处，保留腹底微光，关闭胶片颗粒。

## 切换玉色

选中 Pixiu，将 Environment/Meshes/Props 下的实例拖入材质槽 0。单个模型 SM_Pixiu_Jade_Statue 共用同一个槽，默认槽名与 A01 一致。

| 截图 | 实例 | 材质 |
| --- | --- | --- |
| 1 | MI_Pixiu_Jade_Statue_A01 | 深青玉 · 腹底微光 |
| 2 | MI_Pixiu_Jade_Statue_A02 | 暖玉 |
| 3 | MI_Pixiu_Jade_Statue_A03 | 和田黄玉 |
| 4 | MI_Pixiu_Jade_Statue_A04 | 冰青玉 |

四个实例直接继承 Environment/Materials/Jade/M_Pixiu_Jade。Profiles 内包含母材质默认散射配置及四个同号配置。Functions 保存材质函数。贴图位于 Environment/Meshes/Textures/SM_Textures。Materials/Studio 下唯一的辅助材质用于灰色背景和地面。图二至四沿用原材质参数，在图一的灯光下色彩和透光会有所不同。

## 放入已有工程

保留 Content/Environment 层级，复制前检查同名文件。在目标工程启用虚拟纹理支持并重启编辑器。渲染参数可对照 Config/DefaultEngine.ini，按需合并。无需原工程 C++ 模块。已保留贴图数据，重新导入时请自行指定本机源文件。

## 原创内容许可

[LSNL](https://github.com/LSNL2211/LSNL-UE5-Tools-Assets) 的原创内容采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，允许署名后修改、分享和商用。分发时请附上来源与许可链接，并注明改动。

## 模型署名

[Pixiu, a creature from Chinese mythology](https://sketchfab.com/3d-models/pixiu-a-creature-from-chinese-mythology-1bbcd0150dc54748b2e5cb290f88c49c) 由 mofashi 创作，模型采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。本项目转换了模型格式、修正局部切线、设置顶点色并替换材质与灯光。该模型的署名独立于 LSNL 的原创内容。单独分发 Content 时请一并保留署名与许可链接。
