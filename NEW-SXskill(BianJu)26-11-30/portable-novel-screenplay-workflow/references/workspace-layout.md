# 工作区架构

source/（来源）放原始材料；canon/（正典）放已确认事实；production-assets/（制作资产）放稳定制作说明；screenplay-context/（剧本上下文）放改编过程资料；deliveries/（交付物）放成品。

不要让同一条故事事实同时在多个位置各写一份。原文、Canon、事实包和剧本各自承担不同职责：

~~~text
原文/用户确认 → Canon → 章节事实包 → 剧本/导演交接
~~~

事实优先级、资料状态和迁移规则以 screenplay-context/source-manifest.json 为准。旧知识库可继续留在原处，通过来源清单接入；确认迁移完成前，不要同时把旧、新目录视作同级事实源。
