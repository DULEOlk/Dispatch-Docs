# 《北境来的钟》规则试玩

## 2026-12-11 阶段停点与资产整理

用户要求现阶段停止 UI 微调，先归拢当前文件夹内的贴图。父项 DEMO-WRT-001 与 DEMO-VIS-001，涉及 UI-ARCHIVE-001 和 UI-ARCHIVE-002。

- 界面基线是编辑器中的《北境来的钟》，可自由放卡、展开方向、拖动七档缩放并复位。既有编译和两项整理桌测试属于原型验证。
- `SArchiveBellPreview` 使用固定样例和内存中的草稿。正式卡片资产引用、节点 ID、关系统一存储、保存读档和跨日完整恢复待实现。现有书页与第五日演示仅覆盖固定原型内容。
- 后续先接通真实事件、材料与整理结果。验证同一组材料的两个拼接结果可还原，同时分别生成可撰写内容。模块化句式、关系判断、后续剧情权重与多事件归档仍需设计验证和实施。
- 资产整理通过 UE AssetTools 完成，更新并保存了一个引用控件。五个 WBP 继续使用原路径，目录仅剩这五个控件。贴图归入 `/Game/UI/ArchiveCompilation` 的现有分类。

| 原贴图 | 现位置（相对 /Game/UI/ArchiveCompilation） |
| --- | --- |
| bottom-status-panel | Board/T_ArchiveFooter_StatusPanel |
| ChatGPT_图像_2026年11月30日_13_28_29 | Board/T_ArchivePanel_LeatherFrame |
| ChatGPT_图像_2026年11月30日_15_11_09 | Board/T_ArchivePanel_DarkInset |
| copper-divider | Dividers/T_ArchiveDivider_Copper |
| materials-box-clean-42 | MaterialEntries/T_ArchiveMaterials_BoxIcon |
| title-accent-clean-288 | Labels/T_ArchiveHeading_Accent |

Slate 的原始 PNG 继续放在 Content/Editor/Slate/ArchiveCompilation。整理前备份位于 Saved/ArchiveDeskArt-BeforeOrganization。Development 编译通过。命令 `-run=ArchiveCompilationSkeleton -OrganizeArchiveDeskArt` 移动六张贴图，日志 Saved/Logs/ArchiveDeskArtOrganization.log。独立进程以 `-VerifyArchiveParts` 重载编译 5/5，日志 Saved/Logs/ArchiveDeskArtVerify.log。离屏整理桌测试 2/2，日志 Saved/Logs/ArchiveDeskArtPreview.log，实图 Saved/Logs/ArchiveDeskArtAfterOrganization.png。正式数据、写作及剧情流程未验证。


2026-12-10 UI-ARCHIVE-001。选中未封存的中段事件卡后，卡面正上方淡入问号、正下方淡入感叹号，短竖线连接卡边。已使用用户提供的六张三态素材。本轮验证按钮反馈，点击后的材料用途待定。Development 编译及两项整理桌测试通过，实图 Saved/Logs/ArchiveBellEventBranches.bmp，待人工体验。

2026-12-10 支点间距修正。按用户标注，上下支点等距外移；竖向连接复用横向主线的铜色虚线，每段 15、间隔 8、线宽 2.2（画布单位）。Development 编译与两项整理桌测试通过。已核对实图 Saved/Logs/ArchiveBellBranchDash.png，待人工体验。

2026-12-10 支点分布调整。选中起点显示上问号和下感叹号，选中中段只显示上问号，选中终点只显示下感叹号。沿用主线虚线规格，卡边到按钮外框的间隔由 98 调为 75 画布单位。Development 编译与两项整理桌测试通过，覆盖三张卡的支点切换。已核对起点和中段实图，待人工体验。

2026-12-10 支点开槽。点击问号、感叹号或任一主线加号打开相应空槽；一个展开状态管理切换。支线展开后以铜色虚线弧连接来源卡与空槽，叉号收起。弧线与主线共享虚线规格。Development 编译和两项整理桌测试通过，覆盖问号、感叹号、主线加号及关闭操作。已核对实图 Saved/Logs/ArchiveBellCurvedSlot.png。新增空槽为交互预览，材料接收规则待定。

2026-12-10 支线弧度修正。按聊天标注 74cb6286-d34b-410b-9a91-5d15265bd546，支线从卡边起笔后斜向槽位，落点沿切线绘制主线铜箭头。线段、间隔、线宽和箭头规格共用。Development 编译和两项整理桌测试通过。已核对实图 Saved/Logs/ArchiveBellArcArrow.png，待人工体验。

2026-12-10 空槽展开缩放统一。新增支线与两侧加号采用中央槽同款 0.28 秒缓动；支线按画布可用高度整体缩放，两侧加号按中央槽比例展开并横向让位，缩到主线末端可见。切换从当前缩放和间距起步。Development 编译与两项整理桌测试通过，覆盖开场上方支线槽的可视边界、横向让位、切换与关闭后恢复比例。已核对 Saved/Logs/ArchiveBellOpeningBranchFit.png 和 Saved/Logs/ArchiveBellInlineSlotFit.png。

2026-12-11 自由放卡试玩。中央槽、两侧加号槽及问号与感叹号槽接收三类材料；已落卡保留连接和布局，空槽仍互斥。仅实现拖放反馈和显示，关系判断及撰写对接待后续。Development 编译和两项整理桌测试通过。鼠标回归覆盖事实进中央槽、对象进两侧加号槽之一、事件进支线槽，以及多张落卡保留。实图 Saved/Logs/ArchiveBellFreePlacement.png，手感待人工体验。

2026-12-11 支线统一向右。终点下方空槽和落卡随弧线向画布右侧展开，右边界纳入整板缩放。Development 编译和两项整理桌测试通过，覆盖终点槽朝向、画布右边界及落卡。已核对实图 Saved/Logs/ArchiveBellForwardBranches.png。

2026-12-11 按可用方向显示加号试玩。开场中央加号常显，其余入口在选中来源卡后显示，统一使用铜质加号。支线向右，入口检查展开卡面和连线是否撞上已有卡；已占方向显示现有连接。支线卡可向同层右边或外侧第三层续接，跨层的弧线上不另排入口。Development 编译和两项整理桌测试通过，覆盖开场与选中可见性、占位只阻挡冲突方向、第二层向第三层鼠标落卡。已核对实图 Saved/Logs/ArchiveBellThirdLayer.png。本版扩展止于第三层，动效和信息密度待人工体验。

2026-12-11 主线间距与中段四向入口。首张材料落位后，两段没有展开入口的空白连线收紧，选中中段时左右均可展开已有主线间隙，并显示可用的上下支线入口。本轮复用同一间隙的加号及落槽规则。Development 编译与两项整理桌测试通过，覆核两侧间距变化及四向加号。已核对实图 Saved/Logs/ArchiveBellCompactMainline.png 与 Saved/Logs/ArchiveBellMiddleFourWays.png。

2026-12-11 终点入口与起点镜像。终点选中时可用入口为上、左、下，左入口复用终点之前的经过槽，终点与后续发展直接连接。开场使用原有中央加号。Development 编译和两项整理桌测试通过，覆盖终点选中时的上左下入口及左加号打开终点前的槽位。已核对实图 Saved/Logs/ArchiveBellEndThreeWays.png。

2026-12-11 按截图反馈移除中央加号的白色悬浮提示，并以无障碍名称保留按钮用途。Development 编译和两项整理桌测试通过，覆盖加号开槽和关闭。

2026-12-11 底栏缩放。查看与撰写记录之间加入可拖动缩放轴与缩小、放大、复位按钮。手动缩放以画布可视中心为锚，开槽落卡保持倍率，复位清除平移和手动倍率，恢复当前布局的自动适配。Development 编译和两项整理桌测试通过，覆盖放大按钮、点击缩放轴和复位。已核对实图 Saved/Logs/ArchiveBellZoomFooter.png，动效手感待人工体验。

2026-12-11 缩放素材修正。用户确认使用上传的缩放轴与复位图。以原图区域分别显示放大镜、轴线和复位按钮。Development 编译与两项整理桌测试通过，核对实图 Saved/Logs/ArchiveBellZoomReferenceArt.png。

2026-12-11 缩放轴换成最新的空心菱形透明原图（附件 f7da0689-c49d-48e7-888e-7aef90187d56）。使用统一比例裁切显示轴和两端放大镜。Development 编译和两项整理桌测试通过，已核对实图 Saved/Logs/ArchiveBellZoomHollow.png。

2026-12-11 缩放轴清晰度修正。高分辨率图片在底栏尺寸下细笔画不足一个像素，复刻参考中的铜色放大镜、带箭头刻度和实心菱形滑块为按实际尺寸绘制的 Slate 控件。沿用原滑块输入范围、复位图标和底栏位置。Development 编译和两项整理桌测试通过，覆盖缩放和复位。已核对实图 Saved/Logs/ArchiveBellZoomCrisp.png。

2026-12-11 使用用户提供的小尺寸透明素材（附件 ad2614ef-b385-4e38-94f8-3672bc0ee610）绘制底栏缩放轴、放大镜与复位图标，参考 e4c65e20-3332-4e4a-9891-33dddfb5837f 摆放。菱形滑块随倍率移动。Development 编译及两项整理桌测试通过。已核对底栏实图 Saved/Logs/ArchiveBellZoomCompactArt.png。

2026-12-11 缩放轴改为七档。轴上点击及拖动吸附到最近刻度，放大和缩小按钮逐档切换，复位恢复自动适配。Development 编译与两项整理桌测试通过，覆盖相邻位置吸附同档、逐档放大缩小以及复位。

2026-12-06 Asia/Shanghai。UI-ARCHIVE-002，父级 DEMO-WRT-001、DEMO-VIS-001。用户授权使用附件所示编辑器桌面完成单案试玩。main，起始 HEAD 24646d04。现有八张材料和桌面满足开工条件。退出条件为错误反馈、主线落位、佐证、撰写封存可验证。正式 DataAsset、存档、后续日期新增内容在范围之外。

[规则与确认范围](<../../总策划文档/02 游戏设计/UI/ARCHIVE_COMPILATION_DESIGN.md#bell-rule-trial>)。本轮关系与必填项为试配，人工验收待试玩。保留既有地图、过场、Story Workspace 及素材改动。

## 实施与验证

编辑器 `SArchiveBellPreview` 已接入按类型显示槽、松手核对材料、自动连线、主线与见闻齐备判定，以及将采用材料传入书页。已调整现有 ArchiveDeskPreview 两项回归以检查新流程。启动 DispatchEditor Win64 Development 构建，随后在独立进程检查鼠标落位与截图。

首次构建报局部 Size 名称遮蔽，修正后 Development 通过。首次 UE 测试中书页与规则用例通过，指针用例在收缩动画完成前对见闻槽试放失败。随后将分枝提示延至缩放结束并等待实际布局后测试。

最终 DispatchEditor Win64 Development 构建为 Succeeded。独立 UE 5.6 进程使用 `-ExecCmds="Automation RunTests Dispatch.Editor.StoryWorkspace.Editor.ArchiveDeskPreview" -CheckBellEndpoints -CaptureArchiveBell -RenderOffscreen -DDC-ForceMemoryCache`，两项 Test Completed 均成功，进程状态 0。证据为 Saved/Logs/ArchiveBellRuleTrialVerified.log、ArchiveBellRuleTrial.png。源码 SHA256 前缀依次为 cpp 6E4E7F044A94、h 476A1ED4F551、测试 FDE2F2EB6720。

实际画面可见完整三段主线、起点下方见闻与中段上方地点，状态为「本段已整理」。状态反馈位于撰写按钮下方，随卡片带来的缺项更新。已验证本次预览退出条件中的自动行为，正式数据及人工游戏体验验收待后续。

同日布局修正。用户截图显示落卡后主线缩向左侧，右边留白集中。将缩放与按主线实际宽度横向居中合为同一变换，拖放命中沿用其逆变换。该局部布局需要在新版本重验，上一张实图为历史对照。

居中版通过同一 Development 构建与两项 ArchiveDeskPreview 回归，进程状态 0。日志 Saved/Logs/ArchiveBellCenteredVerified.log，实图 Saved/Logs/ArchiveBellCentered.png。板上五张卡及后续框完整，左右留白已重新分配。有效源码 SHA256 前缀为 cpp CA9FE3B720E7、测试 049C1FA6D889。人工布局复看待确认。

用户随后要求按附件恢复旧预定槽逻辑。UI-ARCHIVE-002 试配暂停，UI-ARCHIVE-001 原型恢复常驻的前后经过、上方对象与下方见闻四槽，动态横向展开和虚线箭头恢复。中段接受事件卡且可替换，四槽目前作为引导。Development 编译首次发现槽位参数遮蔽，改名后通过。同一 UE 5.6 离屏命令执行两项 ArchiveDeskPreview 均成功，进程状态 0。验证了四槽无需拖动即显示、同尺寸且在视口内。日志 Saved/Logs/ArchiveBellPresetSlotsRestored.log，实图 Saved/Logs/ArchiveBellPresetSlotsRestored.png。源文件 SHA256 前缀 2BDC1D2AB645、CC4672E55AED、42945E0744A3。

端点外框局部迭代。按本轮附件第一张的细铜线与斜切护角，使用内置 ImageGen 从现有端点图派生 BoardFactEndpointCopper.png。以 396×354 导入编辑器纸卡加载路径。Development 构建成功，同一独立 UE 5.6 离屏命令 ArchiveDeskPreview 两项通过，进程状态 0。日志 Saved/Logs/ArchiveBellCopperFrame.log，实图 Saved/Logs/ArchiveBellCopperFrame.png。已核对两端护角、文字可读性和四个预定槽完整显示。素材与源码 SHA256 前缀分别为 0F86CA91815A、AD58E5019802。

## 2026-12-07 点击式整理桌试玩

用户要求把分镜接入实际 UE 操作。当前工作区中段默认显示问号；按下打开单槽，松手提交或框外取消。选主线卡可补见闻、地点，终点有两个用途时出现选择。商人、离岗见闻、门锁划痕和大门锁着按来源各自记载。钟楼作为预置巡查来源提供的地点。撰写页读取实际采用材料，第三日封存后可以模拟第四日取得巡查补录并向右续接。

DispatchEditor Win64 Development 通过。离屏 UE 运行 Dispatch.Editor.StoryWorkspace.Editor.ArchiveDeskPreview 两项通过，进程状态 0。覆盖鼠标拖放主线、错误材料、选择用途、见闻与对象归位、撰写封存及第四日续接；分枝规则测试直接调用落位。日志 Saved/Logs/ArchiveBellInteractiveTrial.log，主线截图 Saved/Logs/ArchiveBellInteractiveTrial.bmp。保持旧四槽版为对照，人工操作与视觉验收待复看。

同日试玩反馈：中段落卡以后用户看不到后续。加号现在在有候选时直接显示于所属卡旁。初始可接钟声见闻及门锁细节，中段落卡后新增出发见闻。多用途仍先选用途，再开一个槽。Development 编译、ArchiveDeskPreview 两项、落卡后实际截图均复验通过。新增测试验证落卡后无需选卡就能找到并点击入口，日志 Saved/Logs/ArchiveBellVisibleNextActions.log，实图 Saved/Logs/ArchiveBellVisibleNextActions.png，人工待复看。


同日用户按两张旧版实图要求恢复预定槽版本。回退点击式原型与追加材料，使用图二的斜角铜框，图三的开桌中段和后续发展框。旧源码未纳入 Git，按实图与交接恢复布局及拖放流程。Development 通过，ArchiveDeskPreview 2/2 通过，含真实指针拖入、取消、布局与书页。开桌和落卡实图分别为 Saved/Logs/ArchiveBellRestoredInitial.png 与 Saved/Logs/ArchiveBellRestoredLayout.png，日志 ArchiveBellRestoredLayout.log。四个后续槽在该版本是引导展示，待用户实机复看。


用户再次微调开桌：对照红线把起点和终点卡按中心缩至 85%，铜色虚线接可点问号。点击后才展开中段；中段落卡后使用旧四槽布局。Development 和 ArchiveDeskPreview 2/2 通过，含鼠标点问号再拖卡和四槽尺寸范围。UE 实图 Saved/Logs/ArchiveBellOpeningQuestion.png，日志 Saved/Logs/ArchiveBellOpeningQuestion.log。人工待复看。


用户指出开场问号两侧缺箭头且两段过长。开场统一三段铜色虚线及箭头，并调整卡和后续框的水平位置使三段距离接近。Development 和 ArchiveDeskPreview 2/2 通过。实图 Saved/Logs/ArchiveBellOpeningArrows.png，日志 Saved/Logs/ArchiveBellOpeningArrows.log。


根据用户标注加长三条开场连线的每个虚线段并放大箭头。Development 和 ArchiveDeskPreview 两项通过。核对 UE 实图 Saved/Logs/ArchiveBellLongerDashes.png，日志 ArchiveBellLongerDashes.log。


开场问号先换为居中的文字加号，两项预览测试通过。随后用户提供铜质按钮三态原图，已按默认、悬停与按下接入编辑器 Slate 素材。点击打开原预定中段槽。Development 和 ArchiveDeskPreview 2/2 通过，含三态资源绑定和鼠标点击展开。默认态 UE 实图 Saved/Logs/ArchiveBellCopperAddButton.png，日志 ArchiveBellCopperAddButton.log。


第二步中段槽等比缩至原宽高 68%，放置命中与预览共用槽尺寸，三个连接间隙等距，使用第一步箭头及虚线。Development 与 ArchiveDeskPreview 2/2 通过，含鼠标点开、拖放及落卡后四槽。核对第二步实图 Saved/Logs/ArchiveBellCompactOpenedSlot.png；日志 ArchiveBellCompactOpenedSlot.log。


用户澄清第二步缩小整组画布并拉大间距，取代单缩中段槽的版本。已使用画布层级 80% 缩放，并重新均分三处间距，槽位自身维持原尺寸。Development 和 ArchiveDeskPreview 2/2 通过，含变换后的真实鼠标拖放及后续四槽。已核对 Saved/Logs/ArchiveBellOpenedBoardScale.png，日志 ArchiveBellOpenedBoardScale.log。


用户标注第二步终点与后续框距离过远。仅收近第二步后续框，间距取第一步对应距离的约九成。Development 和 ArchiveDeskPreview 2/2 通过，实图 Saved/Logs/ArchiveBellCloserContinuation.png，日志 ArchiveBellCloserContinuation.log。


第二步按用户标注由整组 80% 调至 90%，向两侧伸展并保留画布内边距。Development 编译与 ArchiveDeskPreview 2/2 通过。核对加号点击后的实图 Saved/Logs/ArchiveBellLargerOpenedBoard.png；日志 ArchiveBellLargerOpenedBoard.log。


2026-12-08 用户要求落卡后的三张卡直接以铜色实线连接，暂去左右补经过、上方对象、下方见闻四槽。后续发展框仍以虚线接续。Development 与 ArchiveDeskPreview 2/2 通过，含四槽缺席与拖放回归。实图 Saved/Logs/ArchiveBellSolidMainline.png，日志 ArchiveBellSolidMainline.log。


2026-12-08 用户澄清横线应为虚线。已用铜色虚线箭头直连落卡后的三张卡，之前的实线图为历史。Development 和 ArchiveDeskPreview 2/2 通过，实图 Saved/Logs/ArchiveBellDashedMainline.png，日志 ArchiveBellDashedMainline.log。


先前误将新加号放在钟声卡下方。用户随后标注确定两处均在落卡后的横向主线中点。现撤回见闻入口及其临时规则，复用初始铜质加号做两处静态预览，未添加新槽。Development 和 ArchiveDeskPreview 两项通过，并核对实图 Saved/Logs/ArchiveBellMainlinePlusPair.png，日志 ArchiveBellMainlinePlusPair.log。


2026-12-08 用户确认按开场附件 53246272-85f2-44ed-8c05-29fa28a554ba 的比例。UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）现从开场首段推导落卡后五段连接间距，统一铜质加号、虚线节距与箭头尺寸，整个主线共用同一画布变换。上一轮反向补偿图标大小的实现已替换。Development 编译及 ArchiveDeskPreview 2/2 通过，鼠标回归验证两枚落卡加号的画布尺寸一致且等比缩小。已核对开场 BellEndpointPins.png、展开 ArchiveBellOpenedBoardScale.png、落卡 ArchiveBellScaledMainline.png，均在 Saved/Logs，日志 ArchiveBellScaledMainline.log。人工视觉待复看。


2026-12-08 按用户附件 365b3678-4393-417d-bf7d-26ac2432442d 在 UI-ARCHIVE-001（DEMO-WRT-001、DEMO-VIS-001）单点试做。落事件后在钟声卡上方画弧形铜色虚线与圆形问号。点击展开见闻槽，只接商人证言。落卡后显示见闻卡，在撰写页列出该条来源。Development 编译与 ArchiveDeskPreview 2/2 通过。自动验证模拟点击、收录、拒绝无关事实及重复收录。UE 实图 Saved/Logs/ArchiveBellWitnessQuestion.png、日志 Saved/Logs/ArchiveBellWitnessQuestion.log。对象、冲突入口与正式剧情数据未纳入，人工视觉及鼠标手感待复看。

2026-12-08 问号配色修正。问号、虚线圆、支线弧线共用主线的 ArrowCopper（sRGB 201/124/63）。Development 编译与两项 ArchiveDeskPreview 复验通过。核对截图 Saved/Logs/ArchiveBellQuestionCopper.png，日志 ArchiveBellQuestionCopper.log。人工配色待复看。

2026-12-08。整理桌底栏已换成无字深褐三栏底图，采用铜色切角边框。Development 编译与两项 ArchiveDeskPreview 通过，已核对 UE 截图。全局待核对计数及选卡查看依据处于设计讨论阶段。 截图 Saved/Logs/ArchiveBellReviewStrip.png，日志 ArchiveBellReviewStrip.log。人工视觉待复看。

2026-12-08 底栏修正。上一轮矢量框已被原底图替代，保留原纹理和铜边两端，在贴图局部取样调整两道竖线至约 23% 和 77%，保持无字。Development 编译与 ArchiveDeskPreview 2/2 通过，UE 实图 Saved/Logs/ArchiveBellOriginalStrip.png，日志 ArchiveBellOriginalStrip.log。

2026-12-08 整理桌底栏按用户要求四等分，原贴图分隔线移到 25%、50%、75%，撰写记录按钮居中放入最右格。Development 编译与 ArchiveDeskPreview 2/2 通过。截图 Saved/Logs/ArchiveBellQuarterStrip.png，日志 ArchiveBellQuarterStrip.log。

2026-12-08 底栏前三格已按参考图填入状态、说明与查看依据入口。守夜人前往钟楼显示脉络连贯，未落卡显示尚未整理，其余事件显示待核对。Development 编译与 ArchiveDeskPreview 2/2 通过，截图 Saved/Logs/ArchiveBellFooterContents.png，日志 ArchiveBellFooterContents.log。

2026-12-08。底栏改为 20%／39%／17%／24%，加宽说明栏，三种状态使用简短通用文案、统一中文字体和用户提供的状态图标。冲突图标已归档，等待实际冲突状态。Development 编译和整理桌面 2/2 通过，已核对初始和连贯状态的 UE 实图。 截图 Saved/Logs/ArchiveBellWideStatusFinal.png 和 ArchiveBellWideStatusFinalEmpty.png，日志 ArchiveBellWideStatus.log。

2026-12-08 按用户要求将底栏四格及查看依据正文统一为项目卡片使用的 ZiXinFangAnHeiGeTeTi-2。Development 编译与 ArchiveDeskPreview 2/2 通过，核对底栏说明完整显示。截图 Saved/Logs/ArchiveBellProjectFont.png，日志 ArchiveBellProjectFont.log。

2026-12-08 底栏「查看」更换文档放大镜图标。查看与左侧状态字均以项目字体实时绘制亮色字面、铜边及短阴影。Development 编译与 ArchiveDeskPreview 2/2 通过，截图 Saved/Logs/ArchiveBellRaisedView.png，日志 ArchiveBellRaisedView.log。

2026-12-08 底栏固定句式使用项目原字体生成透明字图，按用户反馈减轻浮雕深度和高光。当前版本 ArchiveDeskPreview 2/2 通过，截图 Saved/Logs/ArchiveBellSoftGoldFooter.png 与 ArchiveBellSoftGoldFooterEmpty.png，日志 ArchiveBellSoftGoldFooter.log。

2026-12-08 中间说明改回 17 号实时字体，移除结尾句号。状态及两个操作入口的字图做预过滤抗锯齿。Development 编译与 ArchiveDeskPreview 2/2 通过。截图 Saved/Logs/ArchiveBellFooterAntialias.png 与 ArchiveBellFooterAntialiasEmpty.png，日志 ArchiveBellFooterAntialias.log。

2026-12-08 按参考图分配状态文字颜色，放大查看图标至 35 布局单位。Development 编译与 ArchiveDeskPreview 2/2 通过，已核对连贯及尚未形成的截图 Saved/Logs/ArchiveBellFooterStatusColors.png 和 ArchiveBellFooterStatusColorsEmpty.png，日志 ArchiveBellFooterStatusColors.log。

2026-12-08 未放中段事件时将「尚未形成」改为动态「待处理事件 N 件」，从未封存条目计数。Development 编译与 ArchiveDeskPreview 2/2 通过。截图 Saved/Logs/ArchiveBellPendingEvents.png，日志 ArchiveBellPendingEvents.log。

2026-12-08 动态待处理事件改为「待处理事件：N」。Development 编译及 ArchiveDeskPreview 2/2 通过，截图 Saved/Logs/ArchiveBellPendingLabel.png。

2026-12-08 中段空槽加暖铜色叉号，点击收起并恢复中央加号。Development 编译与 ArchiveDeskPreview 2/2 通过，鼠标回归覆盖收起、重开及继续落卡。截图 Saved/Logs/ArchiveBellCloseSlot.png，日志 ArchiveBellCloseSlot.log。

2026-12-08 叉号取消悬停提示，中段事件拖出后恢复原空槽，拖回原槽保留。Development 编译与 ArchiveDeskPreview 2/2 通过。鼠标回归核对了两个释放路径，截图 Saved/Logs/ArchiveBellSlotAfterRemoval.png，日志 ArchiveBellRemovePlacedCard.log。

2026-12-08 主线画布增加加号与空槽之间 0.28 秒双向缓动。拖走事件卡反向播放落卡时 0.30 秒的布局缓动。Development 编译、ArchiveDeskPreview 2/2 通过，测试含展开起始比例及鼠标收起、重开、落卡、移除。日志 Saved/Logs/ArchiveBellSmoothStages.log，动效体感待人工复看。

2026-12-08 拿起中段卡时原位槽框和纸张图标 0.28 秒淡入，释放到槽外沿用已播放的透明度，回放原槽则淡退。Development 编译及 ArchiveDeskPreview 2/2 通过，松手前 UE 截图 Saved/Logs/ArchiveBellLiftedSlotFade.png，日志 ArchiveBellLiftedSlotFade.log。

2026-12-08 暂隐藏钟声卡见闻问号与弧线，更新用户提供的四个状态图标。现有三种状态图标显示尺寸 35，待处理数用 17 号字体。红色疑点素材已更新，状态待接入。Development 编译及 ArchiveDeskPreview 2/2 通过。截图 Saved/Logs/ArchiveBellNewStatusIconsPending.png 与 ArchiveBellNewStatusIconsPlaced.png，日志 ArchiveBellNewStatusIcons.log。

2026-12-08 主线角标试做，空槽时两端红，落卡后红、黄、黄。两端事实卡角标 78，事件卡角标 56，事件卡右上内边距 5。Development 编译与 ArchiveDeskPreview 2/2 通过，实图 Saved/Logs/ArchiveBellBadgeSizingOpen.png 与 ArchiveBellBadgeSizingPlaced.png。

2026-12-09 主线三张卡加入选中四角、按压及回弹。Development 编译与 ArchiveDeskPreview 2/2 通过，鼠标回归覆盖按压尺寸、回弹、选卡切换、空白清选及中段拖放。截图 Saved/Logs/ArchiveBellCardSelection.png，日志 ArchiveBellCardSelection.log。

2026-12-09 用用户素材替换主线四角并改为悬浮反馈。按压幅度从 3.5% 收至 1.5%，松手回弹。Development 编译与 ArchiveDeskPreview 2/2 通过，核对悬浮、移开、点击和拖放。截图 Saved/Logs/ArchiveBellHoverCorners.png，日志 ArchiveBellHoverCorners.log。

2026-12-09 按用户参考外扩悬浮铜角，显示边长由 42 调至 52，外扩定位由 12 调至 19。Development 编译与 ArchiveDeskPreview 2/2 通过，UE 实图 Saved/Logs/ArchiveBellSpacedCorners.png，日志 ArchiveBellSpacedCorners.log。

2026-12-09 底栏随选卡显示当前角标对应状态，点击空白时回到主线红标计数。鼠标回归覆盖初始 2、落卡后 1、红标疑点、黄标缺依据。Development 编译及 ArchiveDeskPreview 2/2 通过。截图 Saved/Logs/ArchiveBellSelectedStatusCard.png 和 ArchiveBellSelectedStatusPending.png，日志 ArchiveBellSelectedStatus.log。

2026-12-09 悬浮四角淡入放慢至 0.15 秒，淡出约 0.08 秒。Development 编译与 ArchiveDeskPreview 2/2 通过，日志 ArchiveBellCornerFadeIn.log。
