# 3D开发交接：D15 / v2.7.0

更新：2026-12-03（北京时间）。仓库：<https://github.com/danmoshi11/gym_floor_exercise_fun_choreo_v_4_0>。

## 当前基线

完整D12上继续开发的D13。先读`UPDATE_D13_REVIEW_AND_FILE_AUDIT.md`、`PATCH_MANIFEST_D13.json`、`ASSET_COVERAGE.md`及源码。补丁仅包含相对D12新增/修改文件，不能直接覆盖原始GitHub旧版；保留此前各批配套文件。

用户流程：2D画路线/标注动作 → 音乐与动作编排 → 过渡分段与舞句 → 保存 → 完整放映。要求预设小人示意、可靠性优先、动作列表细节完整。用户已明确：技巧串的间接连接和舞句/走步/技巧之间的衔接都要做。

约束：保留旧ID、instanceId、clipId、旧变体选择、冻结评分与历史；音乐/动作/镜头共用主时钟。装饰舞句、用户动作、视觉修饰、镜头不自动改变D/E/ND。只交付变更文件、更新.md、示例、测试和真实视频；不推送GitHub、部署、写线上数据或联系第三方。

132项技巧仍是逐ID代表性程序化映射，64项内置过渡仍为44舞蹈/地面、20走步；全变体和专业动作审核未完成。D11/D12生成的示例/版本和骨架功能不得重复计入内置资产数量。

## 当前已实现与未完成

| 方向 | 已实现 | 待做 |
|---|---|---|
| 成套保存版本 | D11成功保存版档案、命名、摘要差异、分支恢复、复制、备份预览、持久化与失败回滚 | 逐键/无限记录、逐字段图形diff、云同步 |
| 扣分/完整放映 | D9冻结实例/时间事件、入场亮相/E HUD；D10直体空翻屈膝/绞腿示意 | 其他动作/扣分形变、真实严重程度还原 |
| 用户造型 | D10固定骨长15关节、手脚/膝肘、髋高度、支点/关键帧；D11显式v2躯干角度和支点标记；D12髋移动/端点对齐与显式v3沿线资产 | 全部关节、任意翻转、多周造型、人体碰撞/动力学 |
| 动作库 | 版本库、独立预览、拖放内嵌；D11完整备份合并、移除、最高版本流水 | 高级检索、跨设备同步、与计分技巧绑定 |
| 过渡衔接 | D11端点诊断/地面桥接；D12原姿态参考、髋/手脚对齐、可达范围；显式v3沿线走步与世界落脚 | 无缝匹配、腾空/倒立/任意路线自动衔接、接触/碰撞动力学 |
| 间接连接 | D11明确辅助动作选择、独立预览、真实插入实例、时间/空间预留、判罚索引迁移、当前评分失效 | 所有比赛连接识别、专业物理衔接 |
| 镜头 | D10手动轨道、5预设、渐入/渐出、全身跟随、规则建议、回轨 | 专业摄影、美学/遮挡智能选择、视频导出 |

## 文件入口

| 文件 | 职责 |
|---|---|
| routine_document.js | 原v2文档规范化；不要丢弃未知但应保留的旧资产选择 |
| routine_controller.js | 保存/导入/历史/工作区事务；D11将versionHistory与文档同次写入，恢复时避免默认画布边界误算冻结D分 |
| routine_versions.js | 纯保存版模型、内容比较、分支ID、容量保留、差异摘要 |
| version_timeline.js/.css | 独立版本浏览器、命名/恢复/复制/备份；未确认的备份只预览 |
| editor_policy.js | 统一占用判断，含versionTimeline和indirectEditor；不要再堆独立按键锁 |
| routine_connectors.js | 纯显式间接动作插入，保留原两端身份/关系，迁移skillIdx，改动后评分待重算 |
| indirect_editor.js/.css | 间接连接独立预览和确认，提交失败整体回滚 |
| motion_handoffs.js | 相邻端点诊断、旧比例到新骨架重定向、同锚点地面衔接生成 |
| motion_rig.js | v1/v2固定骨长、IK、支点、关键帧；v2躯干方向，显式upgrade与bridge |
| pose_studio.js/.css | 关节编辑/独立预览/动作库备份合并移除/版本流水；支持从衔接生成窗口继续编辑 |
| choreography_plan.js / choreography_editor.js | 原过渡时间分段/空间锚点、固定版本内嵌、悬停/拖放；新衔接按钮只对空预留片段生成草案 |
| motion_plan.js / motion_renderer.js | 原技巧映射与时间编译；旧技巧未改写，新Rig走customMotion，显示contactWorld |
| performance_replay.js / performance_stage.js | 原冻结事件和音乐主时钟、视觉修饰/镜头/完整放映，不向评分写新金额 |

index.html是实际加载顺序。routine_versions在routine_controller之前；handoffs在renderer之后、Workbench之前；indirectEditor和VersionTimeline在主要状态桥接/策略/播放器之后挂载。

## 保存版合同与事务

工作区仍使用`gymChoreoWorkspacesV2`、schemaVersion=2，单个ws新增可选`versionHistory`：schemaVersion=1、routines[]、removedCount、omittedCount、lastOmission。每个routine有routineId、headId、nextSequence、entries[]；entry有versionId、sequence、parentId、savedAt、label、reason、document，恢复时可有sourceVersionId。不要把整套保存版与全局动作库版本混淆。

旧工作区缺少档案时，第一次成功保存记录当时实际基线与当前文档，不伪造过去操作。内容比较忽略revision计数，包含评分与音乐/编排；相同文档自动去重，强制命名版可相同。恢复追加新记录，选中的旧版作为可用父节点；来自外部/已保留范围外的来源用sourceVersionId标记。复制新成套重新分配文档ID，不继承原草稿版本链。

上限：每套40版、每草稿8个成套分组、约420000 JSON字符。较旧记录/分组可被移除，界面显示removedCount；长期用备份保存。单个超大文档自动保存仍写当前草稿，只记录版本遗漏（按内容去重的lastOmission）；强制命名版过大明确拒绝。不要因为版本容量把原本可保存的成套变成不可保存。

档案与文档在W.saveCurrentState/S.persist的同一localStorage写入，不做第二个“尽量保存版本”的非原子写入。S.atomic回滚画板、工作区、session和会话撤销栈。版本恢复/间接提交窗口在内部committing/restoring状态允许自身事务调用，失败时窗口/原内容仍可继续。

版本备份格式`gymchoreo/edit-versions` schemaVersion=1，带workspaceId和history；读取上限2MB，先验证，按当前routineId只读预览；恢复/复制才落地。备份不包含音频文件和独立放映快照中的镜头设置。

## 造型与动作库合同

旧格式：gymchoreo/custom-motion，schemaVersion=1，rigId=schematic-15-v1。新格式：schemaVersion=2，rigId=schematic-15-v2。均保留稳定assetId/assetVersion/name/duration/nonScoring=true/frames。v2每帧pose新增torso={lean,side,twist}（弧度）；v1不允许非零躯干姿态，显式upgrade才转换，保存为独立版本。

本地X前后/Y高度/Z左右，v2整段躯干/髋连接由三个角度重建，固定骨长，手脚IK重解。角度范围前后85°、侧倾65°、朝向180°，朝向插值走短路径，不能冒充多周转体。手脚支点跨帧保持位置，需先解锁再移动。15点预检与密集测试不是连续时间动力学证明；运行时冲突仍暂停提示。

Rig.sample保留本地contacts供编辑，并提供按世界朝向/镜像转换的contactWorld供渲染。新增帧/复制帧必须保留torso，不能只拷joints/contacts，否则v2会丢方向合同。

库键gymChoreoCustomMotionsV1，schemaVersion=1，assets[]与新增versions[]最高版本流水。原单动作schema不等于库schema。最多100个可选版本/4MB，流水最多2000资产ID；移除保留流水，下一次保存不能复用旧版本号。完整备份为gymchoreo/custom-motion-library，带assets和versions；合并同ID同版本内容冲突时整体拒绝。已移除内容不保留全文，同版本冲突检查仅针对现存库条目；外部恢复需可信备份。已嵌入片段的customMotion副本不受库移除、合并或新版本影响。

## 两类衔接边界

间接连接的“++”只是评分关系，不足以推断具体中间动作。2D列表明确选择辅助动作后才插入，每次产生独立instanceId，沿用ghost语义，不增加DV；两端间接关系按原引擎保持。manualDeductions.skillIdx随插入偏移，原两端instanceId和其他路线不变。预留两端之间的时间/路程、总路线时间不变，相关confirmed=false。当前E报告解冻、needsRecalculation=true、最终结果null；旧历史和保存版本不动。不要为了保留旧成绩而忽略新动作造成的评分输入变化。

舞句桥接从自定义尾帧到首帧或站立参考；接触改变时插入显式解除接触阶段，共享地面锚点可保留。预留片段从两侧生成时，要求空片段、pathStart=pathEnd、相邻时间连续、空间同锚点、可站立地面姿态；拒绝缺动画、腾空/倒立和瞬移。读取实际程序化端点后重定向到新骨架，记录endpointReferences和retargetMaxError。**示例最大偏差约0.268m，属于需人工调整的推断舞句，不能宣称无缝完成或专业合格。**不会自动覆盖原舞句，需保存为新资产并显式拖回片段。

衔接检查的距离/朝向阈值只是提示。不要用几何相近判断FIG连接是否成立，不要在视觉层自动加分或扣分。

## 原有放映合同继续保留

entering→ready→playing/paused→finished，入场时time=0；有音乐用audio.currentTime，无音频才累加预览delta。镜头直接读取同一time，无独立镜头计时器。PoseStudio和连接独立预览有自己的时钟，暂停父Workbench，不改变成套主时钟。

冻结E事件保留D9的visualStatus=text-only字面值用于快照一致性检查；实时是否形变看运行层visualApplied/HUD，不能改写冻结事件。屈膝/绞腿只适配腾空直体空翻，绞腿还要求有转体；金额不决定角度。不支持则文字标签。

放映快照仍gymchoreo/performance-replay schemaVersion=1，presentation包含visualEffects和cameraTrack。镜头预设wide/overhead/side/front/follow；不重叠，ease≤0.8秒且不超过段长一半。镜头设置仍只随放映快照导出，不自动进入主草稿或保存版。音频文件需重新选择；旧快照无presentation继续可读。

## D11历史验证与当时后续（D12更新见文末）

新增tests/d11_features.cjs和demo/continuity-flow.cjs；保留原评分/草稿/132技巧/64过渡/放映/D10创作回归。实际结果和源码SHA见demo/verification/d11-validation-summary.json；视频为真实本地Chromium原速、无音轨；未验证生产云端、真实手机/多引擎或专业动作。

examples/d11内5个原创夹具分别为躯干动作、推断地面衔接、带衔接成套、待重算的间接成套、两版保存备份；不是运动员原版或用户真实编辑日志。导入入口对应格式，不互相混用。

后续优先：更细的版本差异/保留管理，衔接端点手动对齐与可达性提示，再做根运动/走步和更多接触阶段；之后扩展更多扣分形变与摄影策略。旧技巧骨架迁移必须逐ID/变体对比，不批量替换；全变体、物理真实性、完整专业审核与带音乐视频导出仍未完成。


## D12 接续说明（以本节和当前源码为准）

D11运行目录清理后，本次由历次差异包、已保存浏览器追踪中的HTML/CSS及GitHub未修改原文件重建运行基线；没有用GitHub旧版替代D11。D11补丁45项和保存验证记录的40次源码校验（涉及27个文件）逐项匹配，重新运行既有逻辑/浏览器基线。恢复证据摘要随D12验证报告交付，运行时和完整项目不打入差异包。

`motion_rig.js`保留v1/v2分支；新增可选endpointTargets（原姿态、来源实例、start/end），以及translate/targetFor/endpointReport。目标坐标先逆转片段朝向偏移和镜像，保存在作者局部坐标中。固定端点蓝色参考只在首尾编辑帧显示；平均/最大/选中关节误差和两骨段可达范围是几何提示。髋部移动继续保持锁定支点，失败回滚；调整不保证骨架全身重合。

`MotionHandoffs.referencesForClip`只给固定锚点自定义片段补充参考，不改已嵌入副本；另存新版本后需手动填回。原来的空段生成仍要求同锚点、连续时间、地面可站立姿态；没有自动腾空/倒立桥接。

**新走步是显式v3，不迁移旧资产。** schemaVersion=3、rigId=schematic-15-travel-v1、travel={schemaVersion:1,planner:mid-stance-v1,referenceDistance,swingHeight,maxStride}。作者局部髋XZ固定0，暂不允许手部地面支撑；沿用v2躯干。frames中contacts定义下一个帧区间的足部支撑。`travel_motion.js`按实际路线弧长定位根；每个连续支撑区间以其中点路线位置规划一个固定世界落脚点；摆动脚插值并抬脚，再以两骨段IK求腿。不累加支撑状态，不启用第二个成套时钟；任意seek读取相同结果。

编译生成runtime event.travelContext，M.sample与Renderer.pose共用它；导出只保存原路线/片段/内嵌资产。v3拖入后保留空间终点，v1/v2仍固定锚点。路径、镜像、朝向、时间分段改动会重编译校验，失败不替换原编排。原始v3局部帧不能直接作为固定桥接世界端点，必须在编排中读取实际端点。

新建模板2—12步，参考距离0.2—12m，0.6—120s，抬脚0.04—0.35m；每帧仍受原骨长和关节边界约束。单脚相邻落脚的水平距离受maxStride（0.4—1.8m）限制，完整映射以101等分点、帧边界及两侧epsilon、最多64处大于45°转角检查IK/穿地；过多急转要求拆段。模板参考距离不强制实际路线同长；运行时错误仍会暂停提示。采样通过不是连续时间/动力学证明。

动作库保存修复：外部资产修改后首次落库不复用源版本；新版本大于本地最高流水及输入版本；删除后也不复用、不过度递增。旧草稿内嵌版本和历史快照保持。仅存动作库不会自动替换成套。

D12示例三个：examples/d12/README.md说明入口。d12-reference-handoff带原姿态参考但未人工消除所有偏差；d12-route-walk为原创十二步；d12-walking-routine为22秒完整夹具，原评分E=9.2，参考端点和走步仅演示、不计分。新增测试tests/d12_features.cjs、自动流程demo/route-walking-flow.cjs（npm run walking）。实际验证见demo/verification/d12-validation-summary.json；录屏无音轨。

后续可继续：按端点差异调整真实衔接资产、跨骨架统一迁移审查、更多步型/接触和路径朝向编辑、更细的版本差异与检索、更多扣分形变/摄影策略。所有细分技巧变体、腾空/倒立自动衔接、人体碰撞/完整动力学、专业动作审核、真实移动设备和生产云端验证仍未完成。本批没有新增或减少132项技巧代表映射和64项内置过渡。


## D13 续接说明（优先于历史章节）

用户补充：希望自己编辑并导出一套JSON，每次演示通过网页真实文件入口导入同一文件复测。主编辑区已有“导出成套”和“导入成套”；音频需另附，镜头可另导出放映快照。当前尚未收到用户自编文件，不能把本批示例测试称为已测用户成套。

新增demo/routine-file-audit.cjs（npm run file:audit）。支持--routine路径、--audio路径、--full-play及原有--channel/--executable/--headless/--output。始终本地隔离服务器、阻止真实远端写入，不连接线上网址，不覆盖源文件。通过真实input[type=file]和下载事件导入/导出/重导，保存/刷新，逐实例首中尾，条件满足时完整放映和快照导出。报告记录输入文件SHA-256、时间事件、警告、是否完整播放及明确的跳过原因；不自动确认技巧或重算评分。音频缺省≤180秒用明确合成测试音，更长用无音频时钟。待确认/过期评分等不满足放映条件时记录skip，不伪装通过。此工具不是任意JSON自动覆盖全部执裁和交互。

实际文件流程暴露并修复：W.init首次无存档时没有渲染新工具栏，现先观察状态再直接渲染，不额外重算恢复评分。RoutineView的文件读取采用序号，只处理最后一次选择；若读取期间草稿ID/成套ID改变则取消，失败或完成后清空选择器供重选。此序号同时覆盖成套与放映快照入口，不让旧读取结果覆盖新目标。

ChoreographyPlan.spatialEnd现在可穿过多个被越过的走步终点，继续同步后续空间锚点；仍保留时间、clipId与嵌入资产。越到终点的片段可收缩为零位移，不删除资产；原有步幅/可达检查仍执行，失败仍不改原编排。终点早于自身起点明确拒绝。ChoreographyEditor.commit对完全相同的计划直接返回，不写入重复撤销记录或把未改内容标脏。

MotionHandoffs.compare(plan,fromId,toId)只接受实际相邻稳定ID，返回两侧真实世界端点、15项关节距离、最大/平均、时间间隔、路线锚点差与实际足部高度/显式contactWorld标记。没有显式支点不等于腾空；缺动画拒绝猜测。handoff_review.js/.css在Workbench原窗口内提供两幅可旋转/缩放的只读对照画布，分别居中，空间误差以数值为准。父播放暂停，无新增时钟或评分；编辑重编译后重新采样，换文档/关闭/收起时清理Renderer。父Workbench的统一锁继续生效。

TravelMotion.schedule提供左右足支撑/摆动的完整分段、对应原始帧索引和结束帧触地（不把最终触地反推为前一区间支撑）。PoseStudio新增左右脚支撑时间轴，点击定位到真实编辑帧及该脚；播放实时显示支点状态，不因此更改资产。关节/时间调整后仍需按原有规则校验并独立保存版本。

新增tests/d13_features.cjs（25项）、demo/handoff-review-flow.cjs（22个场景）、scripts/build-d13-examples.cjs和两份示例JSON。固定文件工具用可放映示例与待确认旧示例分别验证；后者完整放映明确不运行。详细证据见demo/verification/d13-validation-summary.json。D13视频含指定文件导入/导出/完整放映和新面板，原速、无音轨、明确示例。

内置数量仍132技巧代表映射、64过渡。本批六步示例是既有v3模板实例，不计新内置资产。全技巧变体、专业审查、全身碰撞/动力学、自动腾空/倒立/任意空间衔接仍未完成。后续拿用户自编JSON作为固定回归样例，再按实际失败点补充断言；可继续做从成套片段直接编辑内嵌动作、支点/步型扩展、版本差异和更多扣分/摄影策略。不要宣称本次检查消除了所有Bug。


## D14 续接说明（本节优先）

本批在38项D13补丁逐字节匹配、13项未改动原文件按既有记录校验后开发；原始GitHub仅用于恢复已知未改动文件，不视为D13。未推送/部署/写线上数据。

用户上传秦心怡视频：101.517642秒、1280×720、约59.94fps，SHA为`3c7bf26f56a8ebef1d4472181e3fa31c6dccdcae3d80a70a192335608c8c44df`。`reference_motion_assets.js`制作15个独立手写关键帧补编（10固定/5沿线），来源时间和简化均在provenance中；不计分。ChoreographyEditor将参考目录与个人库合并展示，同ID同版本已在个人库时去重，原64内置和132技巧不变。不可把15项称为原比赛全部编舞完成或专业审核。`QIN_XINYI_2025_VIDEO_BREAKDOWN.md`列出全视频区间及未制作项；57.4秒示例只是选段合集。

`editEmbedded()`捕获workspace+routine身份及父编排JSON，PoseStudio在副本上编辑。单独保存库不回填；明确“保存新版本并替换此片段”先另存，再回调P.assignCustom+compile+commit，仅目标clip改变，父窗口仍须保存。外部未改动源也另存更高版本；目标在创作期间变化则拒绝。路线编译失败时已保存库版本保留，可调整或重试，不声称库写入回滚。只读禁写，旧clip/asset/instance/评分/历史副本不受影响。

T.create新增可选style=soft/prance/cross；不传保留旧默认字段和行为。柔步降低髋并延长重叠支撑，抬脚步缩短支撑并用更高默认摆脚，交叉步改变足部横向锚点；仍是mid-stance-v1规划器、无第二主时钟。travel.style仅允许这些新值，旧资产无style继续兼容。没有声称完成踝/足尖、全身碰撞或膝/臀等新支点。

统一工程为JSON容器`gymchoreo/project` schema1，扩展名`.gymproject`，不是ZIP。`project_archive.js`纯数据预检/字节SHA256/规范base64/镜头校验；`project_session.js`负责浏览器音频解码时长预检及现有RoutineState.importJSON事务。一个成套+已载入音频+presentation，不含全局库/所有历史。音频≤24MB，工程≤38MB，成套≤4MB；缺少已记录音频时拒绝导出，要求重新载入或显式移除记录。拒绝损坏编码/校验、不可解码、过短音频和不合法镜头，提交前不改变草稿。主JSON/快照/工程共用最后一次选择序号；慢文件或切换目标时不回填。确认取消/写入失败不更新附件上下文。

工作附件按workspaceId+documentId与路线/实例/编排/音乐签名隔离，最多10个内存条目，不自动写音频进localStorage或服务器。刷新后成套仍按原草稿保存，音频与镜头需重新“打开工程”；界面和文档明确此边界。主界面可导出保存过的工程；Workbench导出当前未保存编排及载入音乐；Stage导出当前音乐+镜头+冻结document。镜头不写评分；build恢复使用P.restore生成新的冻结快照，不能修改P.create返回的只读对象。修改路线/编排后旧镜头缓存失配，不自动错误绑定到新时间线。

测试与真实录屏见`demo/verification/d14-*.json`，主脚本`demo/project-assets-flow.cjs`，15舞句逐项预览`demo/qin-reference-preview.cjs`，逻辑`tests/d14_features.cjs`。详细数量以本次UPDATE_D14和最终验证摘要为准。接下来优先新增显式多支点骨架再补完整地面舞句，进一步姿态/朝向连续性、全技巧细分变体和专业审查；持久音频缓存、多引擎/真实手机/云端、带音乐视频导出仍未做。


## D15 续接说明（本节优先）

目标主流程以用户本次澄清为准：画板路线/动作 → D分 → 音乐时间编排 → 2D/3D同钟完整播放。E回放/造型/镜头为附加能力。D14 49项变更逐项哈希匹配后复制baseline_d14；无GitHub/线上写入。

新增floor_motion.js显式schemaVersion=4/rigId=schematic-15-floor-v1，仍15关节/固定骨长；pose.orientation单位四元数，不混旧torso。髋0.019–2m、关节不穿地；腿/臂屈曲上限175/170度仅适用新rig。supportJoints为手、足、膝、hip、neck（后两者是坐骨/背部接地点示意，无体表）。F.make/solve约束两骨段；锁膝同时约束髋到膝及膝到足长度，不可达拒绝。接点跨帧固定，改变前显式插入解除帧；F.between线性根/目标+四元数最短路径+IK，32点预检及密集采样，不等于连续动力学证明。沿线v3不能直接升级，需读实际世界端点。

MotionRig仅在显式v4/带orientation造型处分派新模块，旧分支不改；F.fromLegacy复制v1/v2为显式v4，原关节几何保留，保存独立更高版本；不批量迁移。F.fromModel用于实际地面端点同骨架参考，MotionHandoffs.forClip在两侧有v4时产生v4桥接；保持空段、同锚点、连续时间条件及来源ID/目标记录，不覆盖已有舞句。

FloorStudio由PoseStudio facade打开/关闭/status/message转发，统一EditorPolicy识别，不增加另一套主锁；切文档释放renderer。支持关节目标、髋高、旋转增量、多支点锁、帧时间、增删帧、撤销、六种参考造型、独立库保存、明确回填。将锁定造型直接应用一帧若与相邻帧冲突会拒绝；另提供“新建此造型动作”建立独立完整静态片段。新建/生成未保存关闭可取消。参考7版在floor_motion_assets.js：4新ID/3旧ID v2，旧15参考版本不删，目录22版19ID。

RoutineActions.calculateD使用现有D引擎+原存储事务，不开始E会话、不重随机E。PerformanceReplay.createRoutine生成source.presentationMode=d-only、无E事件/表演身份的只读播放快照；Stage在基础播放副本重新算当前D，不改写原报告/历史。P.restore按source模式恢复，未知模式拒绝；旧P.create评分核验保持。主入口routine-play与Workbench routine-play为基础播放，原performance为E回放。2D/3D只切Renderer.mode，同一time/audio.currentTime；视角选择本身未写入镜头工程。

ReferenceVideo为Workbench局部details，SHA匹配当前编排事件provenance、校验时长；按start+(end-start)*sample.progress seek参考video，静音、pause、无独立播放clock、不影响音频主时钟。非映射段隐藏并不猜测；移除/换文档清理URL/事件/待加载Promise。源视频不进入项目JSON，需本地重选；支持浏览器原生可解码格式。当前H.264在精简Chromium不能解码，已以完整Chrome131旧headless验证。不是任意视频一键识别/重建。

示例examples/d15，脚本demo/floor-workflow-flow.cjs支持--reference-video；本环境完整Chrome用--legacy-headless兼容模式，用户常规Chrome/Edge无需此选项。具体最终逻辑计数以UPDATE_D15和demo/verification/d15-validation-summary.json为准。ROADMAP_QIN_FULL_RESTORE.md记录全部后续项；下一步应核对本视频技巧/跳跃/转体与原始路线、完整时间轴和所有交界，不把选段或通用示意动作冒充原版整套。


D15交付前新增修复：Workbench.change/ChoreographyEditor.change对数字/路线字段使用changingFields重入保护，避免活动input在innerHTML重绘时原生blur/change再入，造成DOM移除异常和时间回退。Workbench音频/倍率不被此同步字段保护阻塞。最终浏览器断言3→6秒在输入、compiled.duration、保存document和实际导出.gymproject中一致，完整播放6秒；不要只检查播放成功而不查目标时长。
