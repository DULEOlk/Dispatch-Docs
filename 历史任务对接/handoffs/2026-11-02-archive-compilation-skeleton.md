# 档案编纂独立控件骨架

UI-ARCHIVE-001 《北境来的钟》整理画布复用事实卡摆放起点、终点与铜钉；本轮仅静态摆位，两点间的互动待设计。编辑器编译及两项预览通过，布局待复看。[实际预览](../evidence/2026-12-01-bell-endpoints/desk.png)

UI-ARCHIVE-001 材料栏默认选中「全部」，四个分类互斥切换浅纸签与深墨字。 UE 整理预览已接入悬浮提亮（140 ms）、按压文字下沉 1 单位（40 ms）、松开纸签交叉淡入淡出（100 ms）。ArchiveFilterMotion.log 验证切换；实际鼠标手感待复看。纸纹采用原图的内部区域，按底图槽口裁切，边缘多覆盖半个布局单位。UE 预览已验证点击「事件」后纸签转移，材料内容筛选待接入。[实际选中态](../evidence/2026-12-01-material-insert/event.png)

2026-12-01，UI-ARCHIVE-001。新增材料栏下半块专用槽位纹理 T_ArchiveMaterialRail_LowerGroove，滑块使用 Scroll_Materials。初验时末卡被截断，改为按可视区域高度缩放；再次打开编辑器，两项预览测试通过，CheckMaterialScroll 覆盖八卡容量、超长列表滚轮与末项。构建、ArchiveMaterialGrooveApply / Fit / Preview 日志及[截图](../evidence/2026-12-01-material-scroll/ArchiveMaterialOverflow.png)可查。手动拖拽手感待复看。

2026-12-01，UI-ARCHIVE-001。材料徽记改用持久化笔刷尺寸 36 × 24，正文从 15 调为 13。重载后的 ArchiveBadgeFitPreview.log 两项用例通过。材料栏接入八个 UE 按钮，使用 MaterialEntries 目录的四张纹理。桌面截图已核对短标题、双行标题和右侧留白。编辑器构建成功，ArchiveMaterialsImport.log 与 ArchiveMaterialsAuthor.log 导入、保存成功；ArchiveMaterialsPreview.log 的桌面和钟声草稿用例通过。滑槽留待确认定位后制作。[实际画面](../evidence/2026-12-01-material-badge-fit/materials.png)

2026-12-01，UI-ARCHIVE-001。按用户提供的窄栏实物比例校准了标题、内嵌槽及列表起点。实机预览发现中间材质试排未显示底板，改用同一纹理的连续分段。DispatchEditor 构建成功，ArchiveRailRegister.log 零错误零警告，ArchiveRailAlignPreview.log 中 ArchiveDeskPreview 与 ArchiveDeskPreviewBellDraft 通过，已检查截图。标题 Y 由 29 下移至 34。ArchiveHeadingLowerPreview.log 两项预览通过，已检查新截图，待用户复看。[当前画面](../evidence/2026-12-01-material-rail-layout/header-aligned.png)

初次套位（后由上述调整替换）：2026-12-01，UI-ARCHIVE-001。整理态材料栏使用 T_ArchiveMaterialRail_FourSlots。四个分类的点击区与文字贴合底图凹槽。ArchiveSlotArt.log 导入成功，ArchiveIntegratedSlots-Preview.log 两项通过。[实际预览](../evidence/2026-12-01-material-rail/desk.png)。筛选业务待接入，视觉待复看。

上版试排（外观已替换）：2026-11-30，UI-ARCHIVE-001。WBP_ArchiveWorkspaceOrganizing 的材料栏排版已写入资产。四个独立按钮居中叠字，使用现有纸签和深色皮片呈现默认选中与普通外观。按照实机截图缩小标题及分类字号。最终 ArchiveMaterialHeader-ArtApply.log 零错误零警告，ArchiveMaterialHeader-ArtPreview.log 两项预览测试通过，退出码 0。工作区截图与套位尺寸见[材料栏设计](<../../总策划文档/02 游戏设计/UI/ARCHIVE_COMPILATION_DESIGN.md>)。背景和筛选业务待后续制作。

2026-11-30，UI-ARCHIVE-001。按用户模拟和《北境钟声调查整理桌面》参考，七个标题、材料栏、底栏元素从日期与记录本阴影层迁至 WBP_ArchiveWorkspaceOrganizing。编辑器在选中事件时加载此控件，中间 Host_EvidenceBoard 承载原 Slate 交互。上沿为书封预留空间，底栏右段放现有操作提示。备份在 Saved/CodexBackups/ArchiveOrganizingMock-20261130。首次迁移遇到旧 GUID 诊断，恢复刚备份的蓝图并修正控件移除方式后重做。最终 Apply2 日志零错误零警告，ArchiveOrganizingMock-Final.log 三项测试通过、退出码 0。[重载后的整理态](../evidence/2026-11-30-organizing-mock/organizing.png)。用户审美验收及正式材料数据另计。

2026-11-02，子任务 UI-ARCHIVE-001；父级 DEMO-WRT-001 / DEMO-VIS-001。

## 身份与范围
用户授权创建独立控件骨架供后续导入设计和制作交互预览；用户纠正目录为 Content/BluePrints/Widget/ArchiveCompilation。main，HEAD 24646d04c961a8c201d7a3aaaf8b242e12a25b68。已读取当前交接、规则、创作入口、初步构造、相关总设计/技术职责/玩法段落；已打开 workspace-concept.png。Idea Inbox 触发条件已核对，此次不做新玩法，不升级候选。

开工条件满足：目录、模块、隔离范围明确。退出条件：生成可打开和编译的独立 WBP，具名布局容器、操作按钮和条目模板可编辑，说明后续接入点。美术及交互预览验收另做，不以骨架冒充完整原型。

不覆盖 DEMO-DAY/CLUE 的业务实现，不接正式剧情、DT/DA、Writing、日期、存档、地图、结局或正式 UI 入口。保留现有开场蓝图和 Demo 地图改动；不提交推送。

## 实施方案（使用 writing-plans / executing-plans）
- [x] 新增仅编辑器使用的 ArchiveCompilationSkeleton commandlet；默认只验证，显式 -Create 才创建；拒绝覆盖已有资产。
- [x] 在指定目录生成工作区及事件夹、记录本、材料夹、操作区、全天汇总和三种条目模板，共九个 WBP。全部继承 UUserWidget；无运行时业务代码或事件图接线。
- [x] 编译 DispatchEditor Development，创建资产，再用独立进程重新加载验证；核对变更边界并同步入口矩阵。

方案选择为助手实施判断：直接生成普通 Widget Blueprint，避免为纯骨架引入永久运行时父类。布局为可替换灰盒；按钮禁用，避免误认封存已实现。工作区嵌入五个模块，汇总默认折叠；行模板供后续列表使用，不放虚构剧情。

## 验证与停止点
骨架已生成，Development 构建、创建及独立进程重载编译通过；美术和交互验收基线未建立。两项既有资产变更保留。
`n构建已启动：Build.bat DispatchEditor Win64 Development -Project=Dispatch.uproject -WaitMutex -NoHotReloadFromIDE；日志 Saved/Logs/ArchiveSkeleton-Build.log；exec 会话 23706。生成器源码已写入，资产尚未生成。
`n首次构建失败：ConstructWidget 的 TSubclassOf 类型不匹配；已定位 GeneratedClass 为 UObject 子类包装，传入 .Get() 修正。首次失败日志保留 ArchiveSkeleton-Build.log；重建日志 ArchiveSkeleton-Build2.log。未生成资产。
`nDevelopment 构建第二次成功。开始运行 UnrealEditor-Cmd.exe Dispatch.uproject -run=ArchiveCompilationSkeleton -Create -unattended -NullRHI -nosplash -abslog=Saved/Logs/ArchiveSkeleton-Create.log；仅写九个新目标资产。
`n创建进程退出0，日志 ArchiveSkeleton-Create.log 显示 CREATED 九项、SUCCESS 9/9。当前工作区已有九个 WBP；开始独立进程默认只读重载验证（不传 -Create），日志 ArchiveSkeleton-Verify.log。


## 最终验证、边界与下一步
2026-11-02 19:51 Asia/Shanghai，HEAD 未变。Development 构建第二次 Succeeded（Build2.log）；创建进程退出0，CREATED 9/9；独立默认验证进程退出0，VERIFIED 9/9，见 Saved/Logs/ArchiveSkeleton-Verify.log。这不是自动化玩法测试；未运行 PIE、未验收实际布局和审美，不宣称可交互预览完成。命令行同创建命令去掉 -Create，仅日志改为 Verify。全部进程已结束，无遗留本轮后台任务。

变更：新增两个 DispatchEditor 生成器源码、九个 WBP、同目录 README；没有改运行时源码、配置、正式数据、地图接线或旧 Writing。生成器仅通过父 UUserWidget 和五个子模块构成工作区；所有按钮禁用，汇总折叠，行模板尚未填入列表。只读重载不保存资产。后续手工编辑后不要重新生成，生成器拒绝覆盖。

保护核对：BP_IntroSequence SHA256=52300D2ACF7F89753F86C38DF0435B6A5F63273A0917583CFD424ED7CC3E4177；Demo.umap SHA256=500436718C970FC6420DC63A93933CCBE2A764B15DDF93947B77A0EDC771721C，生成前后相同。git status 仅上述新增及原两项修改；未提交推送。相关新资产哈希清单见 Saved/Logs/ArchiveSkeleton-AssetHashes.json。

退出：本轮骨架交付已具备可编辑资产及编译证据，待用户在 Designer 复看。后续第一步打开 /Game/BluePrints/Widget/ArchiveCompilation/WBP_ArchiveCompilation，按 README 的模块映射导入界面设计；之后再建立隔离预览会话。正式业务字段与必填选择仍待收敛，不由本次占位决定。

更替检查：CURRENT、矩阵当前快照/子任务/WRT 行、设计第11节同步为骨架已生成；旧交接“仅文档”保留为历史。父级总设计不升级完成。独立新资产不改变既有业务验证范围，旧 WRT 测试依然只是历史旧合同证据。

## 2026-11-04 计划修订

用户要求按新对话重写要求。[当前要求](<../../总策划文档/02 游戏设计/UI/ARCHIVE_COMPILATION_DESIGN.md#archive-writing-current>)替代本交接中按旧组装直接导入设计的下一步。下一步按新的原型退出条件复看可复用控件。既有资产与编译证据仍对应旧骨架。本轮为设计文档修订，无新版实现或体验证据。

## 2026-11-16 两个独立视图

UI-ARCHIVE-001 / DEMO-WRT-001 / DEMO-VIS-001。用户要求创建两个控件，随后自行搭建 UI。新增 WBP_ArchiveDesk 和 WBP_ArchiveWritingBook，位于 /Game/BluePrints/Widget/ArchiveCompilation。两者为 UserWidget 派生的普通 WBP，根节点 Canvas_Root，尚未接入切换。DispatchEditor Development 构建成功，命令行用 -run=ArchiveCompilationSkeleton -Views -Create 创建，另开进程去掉 -Create 重载编译 2/2，退出0。日志在 Saved/Logs/ArchiveViews-Build.log、ArchiveViews-Create.log、ArchiveViews-Verify.log。可打开两个 Designer 开始搭建，视觉及交互待验证。

## 2026-11-16 清理旧骨架

按用户授权删除九个旧骨架。九个文件与创建时哈希一致，源码和配置仅生成器命中旧名称，Content 下二进制名称扫描命中仅限这九个资产。两个保留控件前后哈希相同。生成器收敛为两个目标。ArchiveCleanup-Build.log 构建成功，ArchiveCleanup-Verify.log 独立重载编译 2/2，退出 0。下一步由用户搭建两个视图，需要时再拆子控件。
`n2026-11-17：用户授权整理桌面层级与锚点，已备份手工搭建的桌面蓝图，Development 构建中，日志 ArchiveDeskLayout-Build.log。

2026-11-17：UI-ARCHIVE-001 桌面三层布局已保存。ArchiveDesk-BeforeLayout.uasset 为原始备份。首次编译日志暴露 FMargin 日志格式问题，首次应用发现新组缺 GUID，恢复备份后用 OnVariableAdded 注册并重新应用。ArchiveDeskLayout-Build3.log 构建成功，Apply2.log 保存成功且 0 error / 0 warning，Verify.log 独立重载编译 2/2、退出0。使用 -run=ArchiveCompilationSkeleton -OrganizeDesk -unattended -NullRHI 应用，去掉 -OrganizeDesk 验证。截图为 1280×720，DPI 为约 2/3，因此使用 1920×1080 布局基准。未取得改后实际画面，待 Designer 复看。

2026-11-17：用户认可当前桌面图层，授权增加左右区域。左侧三条一页，右侧分离可缩放内容与固定控件。本轮先搭 Designer 容器。备份 ArchiveDesk-BeforeRegions.uasset，构建日志 ArchiveDeskRegions-Build.log。

2026-11-17：UI-ARCHIVE-001 左右区域已保存，Asset 备份见 Saved/Logs/ArchiveDesk-BeforeRegions.uasset。Development 构建成功，ArchiveDeskRegions-Apply.log 用 -run=ArchiveCompilationSkeleton -AddDeskRegions -unattended -NullRHI 写入，Apply 和 Verify 均 0 error / 0 warning，独立重载编译 2/2。实际布局、分页逻辑和缩放未验收。

用户要求左上植物纸和右下地图纸压在桌板下，备份 ArchiveDesk-BeforePaperOrder.uasset，开始 Development 构建。

2026-11-17：左上植物纸与右下地图纸已移到 Layer_DeskBackground 内，位于木桌图之上和整理板之下。保持原槽布局。ArchiveDeskPaperOrder-Build.log 构建成功，Apply.log 记录两张纸，Verify.log 独立重载编译 2/2，两个命令均零错误零警告。实际叠放待 Designer 复看。

2026-11-17：用户授权左下地图纸置于整理板下、右上记录本设为独立按钮。备份 ArchiveDesk-BeforeBookButton.uasset。开始 Development 构建，日志 ArchiveDeskBookButton-Build.log。

2026-11-17：左下地图纸和右上记录本按钮已保存。ArchiveDeskBookButton-Build.log 成功，Apply.log 与 Verify.log 均零错误零警告，独立重载编译 2/2。使用 -run=ArchiveCompilationSkeleton -SetDeskBookButton 应用，省略 -SetDeskBookButton 验证。备份和日志在 Saved/Logs。Designer 实际画面待复看。

2026-11-17：按用户提供第三张预览制作整理板和记录本的轮廓阴影，已备份当前桌面，构建日志 ArchiveDeskShadows-Build.log。

2026-11-17：WBP_ArchiveDesk 新增 Shadow_WorkBoard 和 Shadow_RecordBook。沿原图透明度采样，阴影层不参与命中测试。-run=ArchiveCompilationSkeleton -AddDeskShadows 应用，默认模式独立重载。ArchiveDeskShadows-Build.log 成功，Apply 和 Verify 均零错误零警告，重载编译 2/2。备份 Saved/Logs/ArchiveDesk-BeforeShadows.uasset。未取得当前渲染截图。

2026-11-17：UI-ARCHIVE-001 用户授权将当前桌面放进 Validation/Preview 供无数据查看。退出条件为下拉可选、可打开与关闭原比例纯界面预览。采用 Story Workspace 独立 Slate 窗口承载源 Widget，日志 ArchiveDeskPreview-Build.log。

首次构建发现状态文本分支误插入布尔返回，已修正。重新构建与定向编辑器预览自动化，日志 ArchiveDeskPreview-Build2.log、ArchiveDeskPreview-Test.log。

2026-11-17：Validation/Preview 新增「档案整理桌面」。打开预览以独立可缩放窗口展示当前 WBP_ArchiveDesk，16:9 等比适配。点击关闭预览或关闭窗口即可退出。入口不依赖 Campaign、Day、DA、PIE 或预览协调器。Development 构建成功，ArchiveDeskPreview-Test.log 的 Dispatch.Editor.StoryWorkspace.Editor 组 8/8 成功，进程退出 0，新测试走选择及打开窗口路径。实际视觉验收待用户。

2026-11-17：用户授权整理三个手工文字区。已备份 ArchiveDesk-BeforeLabels.uasset。只读检查确认三个文本与四张配图在 Shadow_RecordBook 下。首次检查器构建为字号日志格式错误，改为浮点后检查成功。开始布局写入工具构建。

2026-11-17：WBP_ArchiveDesk 三个标题区已保存，Canvas_EventHeading、Canvas_PendingCount、Canvas_RecordDate 从 Shadow_RecordBook 独立出来。日期和数量设为变量。Development 构建成功，ArchiveDeskLabels-Apply.log 与 Verify.log 退出0、零错误零警告，独立重载编译 2/2。备份 ArchiveDesk-BeforeLabels.uasset。离屏渲染启动等待引擎默认材质的着色器编译，尚未取得改后截图。
离屏渲染在默认材质着色器编译阶段结束，实际画面对照由 Story Workspace 桌面预览复看。

2026-11-17：用户要求以下方装饰线为基准，仅改变上方线的 Y 位置。已备份用户最新 Widget，构建 ArchiveDeskDividers-Build.log。

2026-11-17：MatchDeskDividers 仅写入上方 Image_12，以下方 Image_14 为基准，并按父容器不同高度换算锚点。ArchiveDeskDividers-Build.log / Apply.log / Verify.log 构建和保存成功，重载编译 2/2，退出0，零错误零警告。原始备份 ArchiveDesk-BeforeDividerMatch.uasset。未做画面复看。

2026-11-17：UI-ARCHIVE-001 用户授权制作事件卡、未选事件、开始整理三个子控件，并迁移档案编纂纹理至 UI 素材库。退出要求为三个可编辑子控件、13 张纹理归类、桌面引用可独立加载和编译。保留现有桌面与书页编辑范围。

2026-11-17：三个子控件已创建。BuildArchiveParts 创建，MoveArchiveTextures 使用 AssetTools 迁移 13 张纹理，重存桌面及事件卡并清理重定向，SetSavedArchiveCardSize 补默认最小高度。两次 Development 构建成功，ArchiveParts-Final-VerifyArchiveParts.log 独立重载编译 5/5，退出0、零错误零警告。原文件备份在 Saved/CodexBackups/ArchivePartsAndTextures-20261117。Designer 实际布局和接线待做。

### 2026-11-19 四卡迭代进行中
UI-ARCHIVE-001，父级 DEMO-WRT-001 / DEMO-VIS-001。授权四张卡片导入与每页四卡排布，正式数据和交互仍不包含。相关桌面/卡片视觉验证需要重验。开始前已核对 Git，保留用户地图和 IntroSequence 修改，备份五控件。

四卡实施：首构建因 GeneratedClass 的 TSubclassOf 泛型转换失败（Build.log），改为显式 UArchiveEventCardWidget 子类转换，Build2.log 成功。Author.log 四张导入及两WBP保存，0错误/警告；Verify.log 五控件独立重载编译成功退出0。真实 RHI 渲染日志 ArchiveFourCards-Render.log，当前在编译引擎默认材质着色器。桌面/卡片已备份，用户其他资产未保存。

2026-11-19 本轮停止点：已交付四卡资产及桌面排布，待用户预览审美。最终 Build3.log 成功，RuntimeVerify.log 在新进程创建桌面真实 UUserWidget/Slate，检查四个子卡实例同步后的 Button.Normal 实际资源，各自匹配 Gold_1..4，unique 4/4，0错误/警告、退出0。五控件编译见 Verify.log SUCCESS 5/5。自动渲染在缺失 WorldGridMaterial SM6 着色器处持续编译，未得到截图；已核对命令行及父进程身份后停止自启 PID4844 及其 ShaderCompileWorker，不宣称实际画面已验。Render.log 保留。没有运行正式剧情、写正式数据或提交Git。

源码变化：新增 Runtime Widget/ArchiveEventCardWidget.h/.cpp，仅提供每卡可编辑 CardTexture 并在 SynchronizeProperties 更新背景；编辑器命令新增 AddFourArchiveCards 与 VerifyFourArchiveCards。使用方式：Designer 打开 WBP_ArchiveDesk，选择 List_EventPage 下 EventCard_1..4，可在 Archive Card/Card Texture 换底图；Story Workspace 原「档案整理桌面」入口看整桌效果。页数仍未接线，待记录数仍为旧演示值3，不代表卡片数。验收基线未升级。

### 2026-11-19 未选择事件画面
UI-ARCHIVE-001，DEMO-WRT-001 / DEMO-VIS-001。用户授权素材导入和提示文字「选择一个事件」，默认放进已有桌面右侧。五控件写前备份 Saved/CodexBackups/ArchiveEmpty-20261119。当前参考 docs/历史任务对接/evidence/2026-11-19-archive-empty/reference.png。Build/Build2.log 构建；Author.log 保存；不涉及正式数据或点击切换。本轮空态视觉需重验。

本轮结果：ArchiveEmpty-Build2.log 成功，ArchiveEmpty-Author.log 0错误/警告，ArchiveEmpty-Verify.log SUCCESS5/5、0错误/警告、退出0。新材质与空态已保存并默认接入桌面，未运行实际截图。下一步用户打开现有桌面预览复看。

2026-11-22，UI-ARCHIVE-001（DEMO-WRT-001 / DEMO-VIS-001）确认按日续写及历史证据链的编辑边界。[现行设计与参考图](<../../总策划文档/02 游戏设计/UI/ARCHIVE_COMPILATION_DESIGN.md#daily-evidence-board>)。本次仅更新讨论依据，跨日整理尚待实现和实际体验验证。下一项设计问题是玩家如何将今天的材料连到此前的记录。

2026-11-23，UI-ARCHIVE-001 延续原父级。已将两步选择、玩家可见反馈、跨日封存和旧钟示例记入[现行分工](<../../总策划文档/02 游戏设计/UI/ARCHIVE_COMPILATION_DESIGN.md#archive-clue-board-writing>)。用户本轮要求只整理记录，素材待设计。两步选择的设计已记录，交互实现和人工体验留待后续。

同日按用户要求进行[两日纸面试配](<../../总策划文档/02 游戏设计/UI/ARCHIVE_COMPILATION_BELL_SAMPLE.md>)。试写把实际获知、当篇采用和正式落笔分开；用 R 提供缺少 M 时仍能完成的内容，用 D1.S 引用第一日已封存的证言。来源、题目和段落均为示例。供复看的是 Q3 同一组证言下的两个结尾。

### 2026-11-23 左栏纸卡悬浮和点击

UI-ARCHIVE-001，父级 DEMO-WRT-001 / DEMO-VIS-001。UArchiveEventCardWidget 在已有 Button_Event 内绘制每卡自己的纸面、内容和依透明轮廓生成的柔影。参照记录本委托纸卡，移入放大 1.8%、上移 2.5 个设计单位，按下回落。投影以板面为基准。原型采用同页单选，松开后保留抬起，换选后旧卡归位。业务数据及右侧工作区联动待后续。

Development 构建成功。完整编辑器的 Dispatch.Widget.Archive.EventCardInteraction 加载实际 WBP_ArchiveDesk，离屏渲染并通过窗口命中网格逐张路由鼠标。渐进移入、按压、移出后保留选中、换选和固定命中位置 4/4 通过。第一张卡命中范围下方六像素带内，悬浮相比静止有 778 个板面像素变暗。日志 Saved/Logs/ArchiveCardInteraction-Editor.log，退出 0。[实际裁图，从左至右为静止、悬浮、按下](../evidence/2026-11-23-archive-card-interaction/card-states.png)。此前单独 commandlet 缺少 Slate 窗口，交互证据取自完整编辑器。用户审美及手感待验收。

同日配色试做（UI-ARCHIVE-001）。四种底图共用 M_ArchiveCardPaper，每个实例单独按现有抬起和下压曲线更新纸面色，文字和投影独立绘制。按参考图纸面采样确定线性 RGB 系数，悬浮 (1.25,1.29,1.21)，按下 (0.78,0.70,0.63)。选中卡松开后回到亮金。Development 构建通过。首次离屏验证时材质未画出，复测在首次绘制后等待着色器编译，并将显示颜色直接写入取样目标。最终 Dispatch.Widget.Archive.EventCardInteraction 通过，退出 0，四卡均有过渡帧；第四卡覆盖按下、松开间隔不到一帧。第一卡纸面红通道均值依次为 197.0、199.8、217.4、209.0、176.1；卡片下方有 792 个板面像素加深。日志 Saved/Logs/ArchiveCardTint-Editor.log。[参考](../evidence/2026-11-23-archive-card-interaction/color-reference.png)与[实测三态](../evidence/2026-11-23-archive-card-interaction/color-states.png)。手感及颜色待玩家复看。

同日继续 UI-ARCHIVE-001（DEMO-WRT-001 / DEMO-VIS-001）。用户反馈首版变色仍闪。当前试做改用独立的缓入缓出曲线，保留位移/阴影节奏，中断时以当前颜色重定向。目标变更首帧限制颜色步长，避免编辑器空闲间隔计入新渐变。DispatchEditor Development 构建成功，ArchiveCardSlowFade-Editor.log 记录 EventCardInteraction 通过、退出 0。四卡分别验证 16 毫秒首帧和 256 毫秒中间色，额外覆盖半途移出与短按。第一卡悬浮首帧红通道均值为 197.0（静止 197.0，完全悬浮 217.4），第四卡快速点击 76 毫秒由 218.6 渐至 214.4，再回选中色。手感待用户预览。

同日 UI-ARCHIVE-001 更新（DEMO-WRT-001 / DEMO-VIS-001）。用户明确替代早期点击保持上浮的方案。点击后当前纸卡退回默认高度、纸色与阴影；指针停留期间保持默认，重新移入恢复悬浮。原渐变时长保留。Development 构建成功；ArchiveCardReleaseRest-Editor.log 记录四张实卡分别通过停留归位、重新移入、固定命中区检查，包含快速点击。编辑器测试退出 0，用户手感待复看。

同日 UI-ARCHIVE-001 按压时长迭代。用户反馈按下像有延迟，改为 0.12 秒先快后慢地压暗，下沉加速，快点反馈最短约 0.05 秒。松开后 0.55 秒回到默认纸色。Development 构建成功，ArchiveCardFastPress-Editor.log 记录四卡 16 毫秒的可见压暗及下沉、48 毫秒的进一步压暗、长按与快速点击、归位和再次移入均通过，退出 0；手感待用户复看。

同日 UI-ARCHIVE-001（DEMO-WRT-001 / DEMO-VIS-001）。依据两张用户截图，撤回调色试验与后续按压提速，恢复原纸面和投影并保留点击归位。调色材质移入 Saved/CodexBackups/ArchiveCardPaperTint。四张 PNG 皆为 1024 × 416，按半透明阈值实测边界相差 1 至 2 个源像素。Development 构建成功；ArchiveCardOriginalWithRelease-Editor.log 记录 4/4 控件均为 290.08 × 118.12，悬浮、按压、停留归位和重新移入通过，离屏测试退出 0。

UI-ARCHIVE-001（DEMO-WRT-001 / DEMO-VIS-001）。用户反馈档案卡点击后抖动。松开时卡片的悬浮与按压偏移此前以不同速率衰减，导致向默认位置移动之前先重新抬起。归位阶段统一两项衰减，短按保留已有位移后再归位。Development 构建及 ArchiveCardSmoothRelease-Editor.log 离屏测试通过，四卡松开后 20 帧逐帧检查通过。实际手感待用户复看。

UI-ARCHIVE-001（DEMO-WRT-001 / DEMO-VIS-001）。按用户最新指示改用记录本委托纸卡的悬浮和按压曲线及 0.1 秒短按反馈。松开时纸面弹回悬浮高度，移出时归位，替代之前松开即归位。Development 构建通过。ArchiveCardNotebookMotion-Editor.log 记录四张卡 4/4 逐帧回弹、移出归位、再次移入和下沿投影检查通过，退出 0。手感待复看。

## 单事件临时交互预览

2026-11-28，UI-ARCHIVE-001（DEMO-WRT-001 / DEMO-VIS-001）已接入《北境来的钟》编辑器临时交互预览。第三日选择主体、行动、依据后逐段落笔，支持撤回及封存；第五日可从日期格回看旧页或用新报告续写。关闭窗口清空状态。Development 构建及 ArchiveDeskPreview、ArchiveDeskPreviewBellDraft 两项自动化通过，实际画面与手感待人工复看。右栏为按钮与文本草图，三类卡面、图钉连线、自由分枝和正式书页排版待实现。
2026-11-28 素材接入。已用既有三张模板替换上述整理区文字草图，接入图钉、问题和随选择显示的红线。Development 构建及 ArchiveDeskPreview、ArchiveDeskPreviewBellDraft 两项自动化通过。[编辑器实际画面](../evidence/2026-11-28-archive-bell-preview/desk.png)。卡片间距、文字可读性与操作手感待人工确认。
2026-11-28，UI-ARCHIVE-001（DEMO-WRT-001 / DEMO-VIS-001）。《北境来的钟》编辑器试玩以钟声见闻开局，点或拖接口选卡，允许并列两枝，点红线附依据或拆线，选一枝逐段落笔。第五日继承第三日分枝，可回看旧页。关闭窗口清空。Development 构建与 ArchiveDeskPreview、ArchiveDeskPreviewBellDraft 两项自动化通过；自动化覆盖点击路径，拖动手感及美术待人工试玩。[两枝实截图](../evidence/2026-11-28-archive-bell-preview/branches.png)。
2026-11-28，UI-ARCHIVE-001 / DEMO-WRT-001、DEMO-VIS-001。整理板已改用固定视口，右键拖动平移；连线选卡只更新浮层，自动测试验证弹出列表时保留原铜钉控件。实际鼠标拖动手感待复看。[固定视口实图](../evidence/2026-11-28-archive-bell-preview/viewport.png)。 Development 构建、两项 ArchiveDeskPreview 自动化通过，日志 BellPanPreview.log。
2026-11-29，UI-ARCHIVE-001（DEMO-WRT-001 / DEMO-VIS-001）。《北境来的钟》在编辑器整理板接入用户提供的透明纸卡，红签呈现见闻、灰褐签呈现待核经过、绿签呈现对象。本轮用原有双分枝摆出五张卡，验证桌面上的比例、文字、投影与连线。固定视口、选卡、附依据、写入及按日封存沿用上轮流程。Development 构建和两个 ArchiveDeskPreview 测试通过，配色及实际操作待用户复看。[实际预览截图](../evidence/2026-11-29-archive-card-preview/desk.png)。 源图位于 Content/Editor/Slate/ArchiveCompilation 下的 Fact.png、Event.png 和 Object.png，与用户附件逐一比对哈希一致。验证日志为 Saved/Logs/ArchiveBellPaperPreview.log。

2026-11-30，UI-ARCHIVE-001。WBP_ArchiveDesk 的左右操作区归入 Layer_WorkArea，沿用各自 Canvas 布局。父层围绕 (0.5, 0.08) 等比缩放到 1.075，装饰层跳过命中测试。自动化日志 Saved/Logs/ArchiveBoardScalePreview.log 中 EventCardInteraction、ArchiveDeskPreview、ArchiveDeskPreviewBellDraft 均通过，退出码 0。备份位于 Saved/CodexBackups/ArchiveBoardScale-20261130。实际比例待用户复看。[桌面截图](../evidence/2026-11-30-archive-board-scale/desk.png)。


### 2026-12-02 材料卡拖拽

UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。用户要求左栏直接拖出卡片，停用旧连线交互。按编辑器预览实施，保留两端、右键平移和撰写入口；同一材料再次拖入移动其已有卡。正式数据、关系机制及游戏内接入在本轮范围外。Development 编辑器构建通过。ArchiveDeskPreview 2/2 通过，其中预览窗口用模拟鼠标事件验证从材料栏落卡到画布、在画布外释放取消；另验证重复拖卡、封存、跨日工作副本。实图见 [本轮截图](../evidence/2026-12-02-material-drag/desk.png)，完整日志为 Saved/Logs/ArchiveMaterialDrag.log，人工手感待验。


### 2026-12-02 整理板分类签头

UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。从已生成的并排素材图导出三张含透明边缘的分类卡面，固定端点另标起点和终点。卡片尺寸沿用已缩小的工作区设定，拖放交互保持。Development 编译通过，ArchiveDeskPreview 2/2，日志 Saved/Logs/ArchiveBoardLabels.log。[UE 实图](../evidence/2026-12-02-board-labels/desk.png)可核对事实及事件签，未截图对象卡。人工视觉待复看。

### 2026-12-02 卡片比例和正文

UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。画布三类卡宽高比上版各加 20%，端点中心保持原位置。正文基准字号 20，标题在可用区按需缩小并保留明确断行。Development 编译通过，ArchiveDeskPreview 2/2。实际预览已核对守夜人标题单行，人工视觉待复看。[实图](../evidence/2026-12-02-card-scale/desk.png)，日志 Saved/Logs/ArchiveBoardCardTypography.log。

UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。2026-12-02 默认两槽已摆放，用户提供的框图配 Slate 虚线箭头。实图见 [默认画面](../evidence/2026-12-02-default-slots/desk.png)。Development 编译通过，ArchiveDefaultSlots.log 两项通过，手感及吸附另验。

UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。2026-12-02 紧凑默认布局将画布卡和槽位放大约 20%，相邻项使用 48 画布单位间距，箭头按边缘定位。新增内容触发动态缩放是后续设计。Development 编译和两项 ArchiveDeskPreview 通过，日志 Saved/Logs/ArchiveCompactLayout.log。[默认画面](../evidence/2026-12-02-compact-layout/desk.png)。

UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。默认主线三项宽 258，各相隔 300 画布单位，画布卡片再放大约 12%，后续发展贴近右缘。Development 编译及 ArchiveDeskPreview 2/2 通过，日志 Saved/Logs/ArchiveEvenLayout.log。[默认画面](../evidence/2026-12-02-even-layout/desk.png)。

UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。参考用户 2026-12-02 提供的控件截图试排。起点卡框 244×240，终点卡框 224×228，端点中心距画布左缘约 17% 和 77%，中段空槽取两者中点。Development 构建及 ArchiveDeskPreview 2/2 通过，日志 Saved/Logs/ArchiveReferenceProportions.log。[UE 实图](../evidence/2026-12-02-reference-proportions/desk.png)。

UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。用户澄清参考图仅用于卡片大小和空间占比，以上近方形试排已被等比尺寸替代。代码沿用 258×234 的端点宽高比，起点宽 244，终点宽 224，横向落位沿用参考试排。构建及两项 ArchiveDeskPreview 通过，日志 Saved/Logs/ArchiveCardSpace.log。[实图](../evidence/2026-12-02-card-space/desk.png)。

UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。端点与中段空槽在原中心等比放大约 10%。Development 构建和 ArchiveDeskPreview 2/2 通过。[实图](../evidence/2026-12-02-larger-mainline/desk.png)。

UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。四个主线图片控件已保存到 WBP_ArchiveWorkspaceOrganizing 的 Canvas_MainlineLayout，运行预览读取各自 Canvas Slot 并绘制正文和箭头。两张现有 PNG 导入 Board 目录供 Designer 显示。Development 构建、资产应用及独立预览 2/2 通过。日志 ArchiveMainlineDesignerApply.log、ArchiveMainlineDesignerPreview.log。[预览](../evidence/2026-12-02-mainline-designer/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。保持保存的主线卡片尺寸，预览起点左侧留白，右侧可见区增加 24 单位，蓝图后续框右移 18 单位。Development 构建及 ArchiveDeskPreview 2/2 通过，应用日志 ArchiveEdgeApply.log、预览日志 ArchiveEdgePreview.log。[实图](../evidence/2026-12-03-board-edges/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。用户认可本人手调的第一张截图位置。以其桌面区域为坐标参考，换算四个控件的位置与占位，替代此前只右移末框的做法。只调整四个主线槽位与对应预览默认值。
Development 构建及独立预览 2/2 通过。应用日志 ArchiveReferenceApply.log，预览日志 ArchiveUserLayoutPreview.log。[实图](../evidence/2026-12-03-user-mainline-layout/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。运行预览两个框采用同一组线段长度与圆角半径，按周长均匀分布。Designer 图片作位置占位。Development 构建、独立预览 2/2 通过，日志 ArchiveUniformDashesVerified.log。[实图](../evidence/2026-12-03-uniform-dashes/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。中段虚线框沿端点卡内缘居中，蓝图已保存。Development 构建及独立预览 2/2 通过。日志 ArchiveCenterMainlinePreview.log。[实图](../evidence/2026-12-03-centered-middle/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。后续发展框右移 26 单位，给末段连线留空间。用户随后确认直虚线及对称居中的箭头尖，替代弧形试排。Development 构建、独立预览 2/2 通过，日志 ArchiveStraightArrows.log。[实图](../evidence/2026-12-03-straight-arrows/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。用户反馈直线试排的箭头尖仍难辨。箭头尖放大提亮并与目标边缘分开。Development 构建和独立预览 2/2 通过。日志 ArchiveClearArrowheads.log。[局部](../evidence/2026-12-03-clear-arrowheads/arrow-detail.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。按用户参考绘制框内铜色实线箭头，框外虚线通过短实线接上箭头尖。Development 构建及独立预览 2/2 通过，日志 ArchiveReferenceArrowStyle.log。[局部](../evidence/2026-12-03-reference-arrow-style/arrow-detail.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。采用用户提供的 copper-arrow-short.png 和 copper-arrow-preview.png，分别替换卡间虚线箭头和框内铜箭头。Development 构建、独立预览 2/2 通过。日志 ArchiveCopperArrowArtwork.log。[局部](../evidence/2026-12-03-copper-arrow-artwork/arrow-detail.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。用户确认短箭头仅替换箭头尖，恢复其后的铜色虚线。Development 构建、独立预览 2/2 通过。日志 ArchiveDashedCopperArrows.log。[实图](../evidence/2026-12-03-dashed-copper-arrows/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。卡间连接段延长 9 画布单位，较宽间距用三截虚线。取短箭头 PNG 主色统一箭杆颜色，框内长箭头通过 Slate 着色对齐。Development 构建、独立预览 2/2 通过。日志 ArchiveLongCopperArrows.log。[实图](../evidence/2026-12-03-long-copper-arrows/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。按旧版参考恢复固定虚线长度和间距，短箭头右移，左端多出的虚线由卡面覆盖。Development 构建及 ArchiveDeskPreview 2/2 通过。日志 ArchiveFixedDashPitch.log。[实图](../evidence/2026-12-03-fixed-dash-pitch/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。按旧版数值恢复线段 7、间隔 5，维持箭头靠右，透明中段框内留空。Development 构建及 ArchiveDeskPreview 2/2 通过。日志 ArchiveClassicDashPitchVerified.log。[局部](../evidence/2026-12-03-classic-dash-pitch/detail.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。最左连线限定三截，短箭头减弱红感。Development 构建及 ArchiveDeskPreview 2/2 通过。日志 ArchiveThreeLeftDashes.log。[局部](../evidence/2026-12-03-three-left-dashes/detail.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。后续发展标签改用卡面中文字体，字号从 17 调至 14。Development 构建和 ArchiveDeskPreview 2/2 通过。日志 ArchiveFutureLabelFont.log。[局部](../evidence/2026-12-03-future-label-font/detail.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。WBP_ArchiveDesk 记录本按钮及投影等比缩小 15% 并向右上移动。应用日志 ArchiveBookPlacementApply.log、验证日志 ArchiveBookPlacementPreview.log。Development 构建及 ArchiveDeskPreview 2/2 通过。[实图](../evidence/2026-12-03-book-placement/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。整理板顶部新增固定时间轴「起点 → 事件经过 → 终点」，端点卡移除两块小标签。Development 构建及 ArchiveDeskPreview 2/2 通过。日志 ArchiveBoardTimeline.log。[实图](../evidence/2026-12-03-board-timeline/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。时间轴展示用户提供的透明 PNG 和图内字样，按原宽高比缩放。Development 构建及 ArchiveDeskPreview 2/2 通过。日志 ArchiveBrassTimelineArtwork.log。[实图](../evidence/2026-12-03-brass-timeline-artwork/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。铜牌时间轴按参考右移并上提，视觉中心对齐中段空槽。Development 构建及 ArchiveDeskPreview 2/2 通过。日志 ArchiveBrassTimelineCentered.log。[实图](../evidence/2026-12-03-brass-timeline-alignment/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。中段虚线框居中显示用户提供的铜色纸张加号。Development 构建、ArchiveDeskPreview 2/2 通过。日志 ArchiveMiddleAddPaper.log。[局部](../evidence/2026-12-03-middle-add-paper/detail.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。用户授权 MVP 拖卡落槽首段。原自由落卡改为事件卡专用中段槽，实际鼠标流程覆盖进入槽位、拒绝对象和框外。逻辑测试覆盖替换及跨日沿用。Development 构建、ArchiveDeskPreview 2/2 通过，日志 ArchiveMiddleSlotDrop.log。[实图](../evidence/2026-12-03-middle-slot-drop/desk.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。用户要求保留原图颜色，项目采用 444×42 原 PNG 的 3× 升采样，继续保持原图字形、版式和相同比例的显示尺寸。Development 构建及 ArchiveDeskPreview 2/2 通过，日志 ArchiveOriginalColorTimeline.log。[局部](../evidence/2026-12-03-original-color-timeline/detail.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。试用用户最新提供的 444×42 时间轴 PNG，引用 brass-event-timeline-supplied.png。Development 构建及 ArchiveDeskPreview 2/2 通过，日志 ArchiveSuppliedTimeline.log。[局部](../evidence/2026-12-03-supplied-timeline/detail.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。试用用户的 timeline-engraved-decorated.png，原比例显示并顶栏微调以匹配旧铜牌高度。Development 构建及 ArchiveDeskPreview 2/2 通过，日志 ArchiveEngravedTimeline.log。[局部](../evidence/2026-12-03-engraved-timeline/detail.png)。

2026-12-03 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。对 2548×172 装饰铜牌 PNG 做预滤缩采样，界面引用 889×60 派生纹理，减轻起点书本细线锯齿。Development 构建及 ArchiveDeskPreview 2/2 通过，日志 ArchiveTimelineAntialias.log。[局部](../evidence/2026-12-03-timeline-antialias/detail.png)。

2026-12-04 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）。材料卡拖影改用 Slate 窗口内渲染，覆盖跟随、命中透明及落槽。Development 构建和 ArchiveDeskPreview 2/2 通过。日志 ArchiveTransparentDragVerified.log。离屏截图未捕获拖影，拖动外观待人工复看。
\nUI-ARCHIVE-001 材料纸条向右拖动时绕左侧倾斜，位移达到行宽约 32% 后直接切换桌面卡；拖动期间原行显示用户提供的空槽，松手恢复。Development 编译及 ArchiveDeskPreview 两项通过，牵引力度、空槽观感待人工复看。 验证日志 Saved/Logs/ArchivePullFeedback.log。
牵引中的纸条现绘制在窗口拖拽层，按原行屏幕尺寸显示，向右牵拉同时上抬，最大倾角 7°。Development 编译与两项 ArchiveDeskPreview 通过，边界观感待人工确认。 Saved/Logs/ArchiveLiftOverlay.log
最大倾角调至 2°，整体上移减小，随牵引拉开向右下的纸形投影。Development 编译与两项 ArchiveDeskPreview 通过，抬起效果待人工复看。 Saved/Logs/ArchiveLiftShadow.log
UI-ARCHIVE-001 材料列表悬停时单行纸面提亮、铜金细边和抓手指针，开始拖动后收起悬停提示。Development 编译与两项 ArchiveDeskPreview 通过，悬停亮度待人工复看。 Saved/Logs/ArchiveMaterialHover.log
UI-ARCHIVE-001 材料条目悬停底图换为用户提供的金边纸面，显示时收掉上下透明留白。Development 编译与两项 ArchiveDeskPreview 回归通过，实际悬停观感待人工复看。 Saved/Logs/ArchiveMaterialHoverArt.log
UI-ARCHIVE-001 牵引拖影复制原材料文字控件，沿用蓝图的双行排版。Development 编译和两项 ArchiveDeskPreview 通过，拖动瞬间的文字观感待复看。 Saved/Logs/ArchiveDragCaption.log
UI-ARCHIVE-001 单行和双行统一使用原纸面的轻微提亮悬停。牵引层读取原行已排好的文字与图标坐标，并沿用原行布局缩放。Development 编译和两项 ArchiveDeskPreview 通过，拖起帧的视觉差异待人工确认。 Saved/Logs/ArchiveDragRowLayout.log
UI-ARCHIVE-001 恢复来图金边作为两种行高的统一悬停贴图。Development 编译通过，两项 ArchiveDeskPreview 通过，并用鼠标事件分别进入单行和双行悬停、核对资源名及截图。 Saved/Logs/ArchiveHoverComparison.log、ArchiveHoverSingle-detail.png、ArchiveHoverDouble-detail.png。
UI-ARCHIVE-001 材料悬停改用原金边素材的 UI 尺寸九宫格，固定四角和边缘厚度。Development 编译、两项 ArchiveDeskPreview 均通过，分别核对单行和双行的离屏悬停截图。 Saved/Logs/ArchiveHoverFixedEdges.log、ArchiveHoverFixedSingle.png、ArchiveHoverFixedDouble.png。
UI-ARCHIVE-001 牵引时按材料条目的布局比例一次绘制纸底、图标和文字，拖影移动整张纹理。Development 编译与两项 ArchiveDeskPreview 通过，慢拖指针测试覆盖单行和双行的纹理阶段及脱开，首帧清晰度待实机对照。 Saved/Logs/ArchiveLiftRaster.log
UI-ARCHIVE-001 牵引改为移动原列表按钮，脱开恢复裁切并切换桌面卡。取代离屏复制拖影，原拖影附带的独立投影移除。单行、双行慢拖及落槽通过；对照见 Saved/Logs/OriginalRowComparison.png。

UI-ARCHIVE-001 材料牵引时保留原列表占位，在整理桌顶层用原按钮及原绘制样式显示纸条。随拉距逐渐上抬、倾斜（最大 2°）并拉开纸形投影，越过滚动条仍可见完整右缘。达到原脱开阈值后切换桌面卡。Development 编译及两项 ArchiveDeskPreview 通过；近脱开截图 Saved/Logs/LiftEdgeDouble.png，手感待体验。 验证日志 Saved/Logs/ArchiveLiftEdge.log。

UI-ARCHIVE-001 修复纸条拖离后松手归位仍保留悬浮高亮。脱开后的空缺不参与指针命中，归位时清除拖拽源的悬浮状态。UE Development 编译通过，两项 ArchiveDeskPreview 通过。回归覆盖连续拖放、普通纸面恢复及重新移入后点亮，日志见 Saved/Logs/ArchiveHoverResetAfter.log。 修复前的复现见 Saved/Logs/ArchiveHoverResetBefore.log。

UI-ARCHIVE-001 横向纸条试做已接入编辑器预览。牵引脱开后原纸条在 120 毫秒内回正，按原抓取点跟随鼠标，左栏显示空缺。合法槽位松手后生成桌面卡，槽外取消后恢复列表。Development 编译和两项 ArchiveDeskPreview 通过，UE 截图见 Saved/Logs/ArchiveHorizontalStrip.png，测试日志见 Saved/Logs/ArchiveHorizontalStripVerified.log，回正手感待人工体验。

UI-ARCHIVE-001 中段试做已接入半透明卡面预览。合法事件纸条进入槽位时提亮虚线框，预览沿用正式卡面的分类签和落卡尺寸。框外收起预览，松手按原规则落位或归位。UE Development 编译及两项整理桌预览通过，覆盖进入合法槽、移出、无效材料与松手恢复。截图见 Saved/Logs/ArchiveMiddleSlotPreview.png，日志见 Saved/Logs/ArchiveMiddleSlotPreviewVerified.log，视觉效果待人工复看。

UI-ARCHIVE-001 合法槽位落卡试做 180 毫秒渐显，卡纸从预览透明度过渡到实色，标题和投影淡入，虚线框淡出。Development 编译与两项整理桌预览通过。首尾对照见 Saved/Logs/ArchiveLandingComparison.png，验证日志见 Saved/Logs/ArchiveLanding.log，节奏待人工体验。

UI-ARCHIVE-001 整理桌卡面已切换到用户最新素材表的三类纸底、分类签及铜钉，槽位预览读取同一事件卡面。Development 编译与两项整理桌预览通过。UE 离屏截图核对了事实卡端点与中段事件卡，见 Saved/Logs/ArchiveSmoothCards.png。对象卡核对了透明切图，桌上摆放待后续对象槽。日志见 Saved/Logs/ArchiveSmoothCards.log。

UI-ARCHIVE-001 将三类卡的分类签按原比例放大约 20%。UE 两项整理桌测试通过，事实卡与事件卡的实际显示见 Saved/Logs/ArchiveLargerRibbons.png，对象卡已更新素材。 日志见 Saved/Logs/ArchiveLargerRibbons.log。

UI-ARCHIVE-001 编辑器已接入拖拽落点引导。拿起可放事件纸条时压暗桌面，保留纸条及中段槽亮度；进槽时虚线框提高亮度并显示卡面预览。Development 编译及两项整理桌测试通过。已核对拿起与进槽的两档亮度和预览截图，见 Saved/Logs/ArchiveDropGuidance.png，日志见 Saved/Logs/ArchiveDropGuidance.log。压暗力度待人工体验。

UI-ARCHIVE-001 事实卡端点按新纸底原始比例修正高度，保留原宽及中心。三类分类签较上一版加宽约 14%、加高约 34%，同时提高图标及文字的可读性。Development 编译通过，最新素材的两项整理桌测试通过。事实卡与事件卡的离屏画面见 Saved/Logs/ArchiveCardLabelsRatio.png，日志见 Saved/Logs/ArchiveCardLabelsRatio.log。

UI-ARCHIVE-001 三类卡面铜钉压低集中高光以保留较柔和的铜色与锤纹，红色事件分类签等比收小约 10%。两项整理桌测试通过，UE 画面见 Saved/Logs/ArchiveMattePins.png，日志见 Saved/Logs/ArchiveMattePins.log。

UI-ARCHIVE-001 端点卡改用嵌入式窄铜框试做，顶部时间轴保留角色文字。事件卡保留小分类签及原亮度铜钉。Development 编译及两项整理桌自动测试通过。UE 画面见 Saved/Logs/ArchiveEndpointFrameUE.png，验证日志见 Saved/Logs/ArchiveEndpointFrame.log，实际视觉待人工复看。

UI-ARCHIVE-001 起点与终点事实卡高度收低约 9%，使用约 1.12∶1 的宽高比。铜框角部、分类签及卡片中心位置沿用前版。Development 编译与两项整理桌测试通过，UE 截图见 Saved/Logs/ArchiveEndpointWideUE.png，日志见 Saved/Logs/ArchiveEndpointWide.log。

UI-ARCHIVE-001 中段半透明卡面在进出合法槽时以约 380 毫秒平滑显隐。返回槽位从当前透明度接续，合法松手从同一透明度进入原落卡动画。虚线框仍即时提示。Development 编译及两项整理桌自动测试通过，UE 画面见 Saved/Logs/ArchiveMiddleFade.png，日志见 Saved/Logs/ArchiveMiddleFade.log；节奏待人工体验。

UI-ARCHIVE-001 材料列表空位的图标改为独立透明图片，圆角虚线按行的实际尺寸绘制，单行与双行共用线长和间距设定。Development 编译与两项整理桌测试通过，UE 截图见 Saved/Logs/ArchiveVacancyDash.png，日志见 Saved/Logs/ArchiveVacancyDash.log。

UI-ARCHIVE-001 材料空位换成基于原图生成的一体透明贴图，UE 按比例居中适配行高。此版本接替独立图标与实时虚线方案。Development 编译及两项整理桌测试通过，单行与双行的画面见 Saved/Logs/ArchiveVacancyTextureUE.png，日志见 Saved/Logs/ArchiveVacancyTexture.log。

UI-ARCHIVE-001 槽位预览浮现按用户试值调至 280 毫秒，移出淡出为 380 毫秒，动画从当前透明度接续。Development 编译及两项整理桌测试通过，验证日志见 Saved/Logs/ArchiveMiddleFade280.log，手感待体验。

UI-ARCHIVE-001 拖拽压暗已移动至档案窗口客户区顶层，保留中段落点与手中纸条的亮度。Development 编译与两项整理桌测试通过。已对照拖拽前后的左栏、顶部和外框亮度，并核对纸条与槽位突出效果。截图见 Saved/Logs/ArchiveFullWindowDim.png，日志见 Saved/Logs/ArchiveFullWindowDim.log。

UI-ARCHIVE-001 槽位预览浮现和淡出均为 280 毫秒，移入移出时从当前透明度接续。Development 编译及两项整理桌测试通过，日志见 Saved/Logs/ArchiveFadeOut280.log，手感待体验。

UI-ARCHIVE-001 首张事件卡落稳后主线在 300 毫秒内展开，两端事实卡等比收至 84% 并向外让位，箭头跟随端点，中段两侧浮现插入提示。此轮提示属于视觉试做。Development 编译及两项整理桌测试通过，核对了提示出现顺序及落位回归。UE 对照见 Saved/Logs/ArchiveMainlineExpansion.png，日志见 Saved/Logs/ArchiveMainlineExpansion.log。

UI-ARCHIVE-001 按新草图试做落卡后主线三张卡一起缩小，中段右移，左侧主线和上下分枝浮现完整虚线槽。Development 编译及两项整理桌测试通过。UE 画面见 Saved/Logs/ArchiveBranchLayoutUE.png，日志见 Saved/Logs/ArchiveBranchLayoutVerified.log。三个槽位本轮只展示布局。

UI-ARCHIVE-001 第二阶段三张主线卡缩至 62%，以相邻主线卡的间隙自动计算两个完整事件候选框，近期落卡上下按卡的位置生成对象及见闻槽。四处均使用第一阶段的铜色虚线框和加号。Development 编译与两项整理桌测试通过。UE 画面见 Saved/Logs/ArchiveFullBranchSlotsUE.png，日志见 Saved/Logs/ArchiveFullBranchSlots.log。新槽的实际落位和关系写入仍待实施。

UI-ARCHIVE-001 第二阶段扩大相邻卡槽的横向间距，拉开上下分枝与中段的距离，并为两个主线候选槽的前后各补回一支向右箭头。Development 编译与两项整理桌测试通过。UE 画面见 Saved/Logs/ArchiveBranchSpacingUE.png，日志见 Saved/Logs/ArchiveBranchSpacing.log。

UI-ARCHIVE-001 第二阶段四个候选槽统一采用首阶段中段槽的逻辑宽高，主线沿用首阶段相邻卡片的间隔，分枝采用同组间距。画布整体按可用空间缩放。Development 编译及两项整理桌测试通过，已校验四个候选槽与首阶段槽的逻辑尺寸一致，并完整显示在整理区域。UE 图片见 Saved/Logs/ArchiveUnifiedSlotsUE.png，日志见 Saved/Logs/ArchiveUnifiedSlots.log。
