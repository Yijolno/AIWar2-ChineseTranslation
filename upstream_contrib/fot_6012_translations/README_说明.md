# 给上游作者的说明：用 6.012 汉化包补齐 6.015 缺失译文

## 背景
作者仓（AIWar2-ChineseTranslation-main）的 `zh_tm.tsv` 里 `Expansions/4_Forge_Of_Titans/` 完全没有译文，`translation_gaps.tsv` 有 2933 条未命中（全部在 Forge of Titans 资料片），导致游戏内该资料片仍显示英文（例如 Executioner Frigate / Bracketing Cannon / sturdy Frigate 描述、`%</color> ramping damage...` 等）。另外 `DLLBin/` 里没有 `AIWarExternalDeepProcessingCode.dll`、`AIWarExternalVisualizationCode.dll`（词典和 `external_base.json` 已有记录），这两个外部 DLL 也保持英文。

我手上有 6.012 汉化包（含 Forge of Titans 中文 XML 和 `维护基线/原文与译文/程序提示/*.jsonl` 的代码字面量译文），于是做了对齐移植，没有改动 6.012 项目本身。

## 做了什么
### 1) XML / 译文记忆（TM）
- 以部署前备份的 6.015 原版 XML 为英文源，6.012 中文 XML 为译文源；
- 按元素路径（祖先链 + name/id/key）与属性名对齐同一元素，忽略注释/内部标识，仅处理可见属性（SAFE/RISKY，跳过 NEVER_ATTRS）；
- 第一批补 `translation_gaps.tsv` 的 2933 条缺口（+1 条 6.015 新增戴森日志标题，共 2620 行）；第二批补短名字/侧栏名等未进 gaps 的可见属性 423 条；合计 `zh_tm.tsv` 追加 **3043 条**（见 `zh_tm_additions.tsv`）。
- 重新执行 `python tools\localize_xml.py build --from-zip _backup\game_20261214_225924.zip`：
  生成 775 个文件，替换 31998 处，未命中文本 0 处，自检失败 0（其中 FOT 8508 处）。
- 已部署 775 个 XML 到游戏并实测（单位提示里的英文已消失）。

### 2) 代码层字面量（3 个外部逻辑 DLL）
- 用 Mono.Cecil dump 当前 DLL 的全部 `ldstr`（type/method/rva/offset/字符串）；
- 用 6.012 `维护基线/原文与译文/程序提示/GameData/ModdableLogicDLLs/*.jsonl`（en→zh，带 method）对齐：
  - 先按 `类型::方法` 同名 + 精确英文匹配；无方法匹配时仅在“该英文在基线中只有唯一中文译文且为完整句子（长度≥12、含空格、≥2 个英文词）”时采用；
  - 跳过仓库安全闸保护键：`tools/key_strings.txt` + `tools/ilpatch/xml_key_strings.txt` 中的字符串（减去 `display_only_allow.txt` 白名单）；
- 补丁数量：`AIWarExternalCode` 1606 处（1313 个唯一英文）、`AIWarExternalDeepProcessingCode` 413 处（296 个）、`AIWarExternalVisualizationCode` 115 处（103 个）。
- 本机没有 .NET SDK / ilpatch.exe，因此二进制 DLL 是用 6.012 基线里的 `text_heap.py`（向 #US 堆追加中文字符串并改 ldstr operand，保留代码逻辑；对已由你 ilpatch 过的 AIWarExternalCode.dll 处理，保留了你已有的 ilcode 补丁）生成的；`AIWarExternalCode.dll` 为 7.3MB（metadata 追加），已用 Mono.Cecil 重新读取验证全部 39346 条 ldstr 且中文条数 12112（原 6178），游戏内验证正常。
- 注意：`AIWarExternalDeepProcessingCode` / `AIWarExternalVisualizationCode` 的 `ilcode.json`（displayToInternal / ldstr 代码补丁）**未**由我套用；建议上游用你们自己的 `tools\patch_external_dlls.py` + ilpatch.exe 流程重建这两个 DLL，以带上你们的 ilcode 修复。

## 附件内容
- `zh_tm_additions.tsv`：3043 条可直接追加进 `zh_tm.tsv` 的译文；
- `manual_zh_additions/<asm>.tsv`：可追加进 `tools/ilpatch/manual_zh.<asm>.tsv` 的代码译文覆盖层（只包含**唯一中文、且未被上游现有 external.json/manual_zh 覆盖**的条目：AIWarExternalCode 1307 条、Deep 144 条、Vis 7 条；上游已有的译文不重复给出）；
- `code_literal_patches.jsonl`：2134 条逐字面量补丁清单（含 asm/type/method/rva/offset/en/zh，供核对或写 ilcode；多译文歧义键只在此文件按出现位置保留，未放进全局覆盖层）；
- 未附带二进制 DLL（如需可以再上传）。建议上游直接把上述 TSV 合并后用原流程 rebuild。

## 备注 / 待上游确认
- 本移植只做了 `localize_xml.py build` 自检和游戏内单点验证，**未做完整通关/全界面测试**；未提 PR，建议上游自行验证后再决定是否合并；
- 译文来源：6.012 汉化包（`AIWar2_Chinese_Pack_6.012_Build27129303`，含维护基线）来自 Steam 游戏评论区一位玩家分享的网盘资源（据称为该玩家用 AI 生成的汉化）；原译者/许可信息无法确认，合并前请上游按需确认来源与署名；
- AIWarExternalCode 有 6 个英文键在 6.012 中存在多种中文译法（只在不同方法里），已从全局 `manual_zh` 覆盖层排除（`overkill`、`There `、`kills`、` by `、`Only the necromancer can hack`、`Bestiaries`），逐位置译文见 `code_literal_patches.jsonl`；
- `Executioner_Ships.xml` 里 5 条“Test ship: ...”（开发者测试实体，正常菜单不可见）不在 6.012 译文里，保持英文。
