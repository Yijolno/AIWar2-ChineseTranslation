# 补充 Forge of Titans (FOT) 资料片汉化译文（移植自 6.012 汉化包，已对齐 6.015）

你好，感谢你的汉化项目！我在 6.015 上用你的包时发现 **Forge of Titans（第 4 资料片）仍是英文**（例如 Executioner Frigate / Bracketing Cannon / 描述句、以及代码层 `+10% ramping damage...`），原因是 `zh_tm.tsv` 里该资料片是 0 条、`translation_gaps.tsv` 列出了 2933 条缺口（全在 `Expansions/4_Forge_Of_Titans/`）；另外 `DLLBin` 里没有 `AIWarExternalDeepProcessingCode.dll` 和 `AIWarExternalVisualizationCode.dll`（虽然词典里有）。

我手头有 6.012 汉化包（含 FOT 中文 XML 和 `程序提示/*.jsonl` 的代码译文），做了一次只读对齐移植：

- XML/TM：按元素路径+属性名把 6.012 中文 XML 对齐到 6.015 原版 XML，补齐 2933 条 gaps + 423 条短属性/侧栏名 + 1 条 6.015 新增戴森日志标题，共 **3043 条**追加进 `zh_tm.tsv`；`localize_xml.py build` 结果 `775 文件 / 31998 处 / 未命中 0 / 自检失败 0 / FOT 8508 处`。
- 代码层：对 3 个 `AIWarExternal*` DLL 的未译 `ldstr` 按 `类型::方法 + 精确英文` 从 6.012 `程序提示` 对齐（跳过 `key_strings.txt`/`xml_key_strings.txt` 保护键）：ExternalCode 1606 处、Deep 413 处、Vis 115 处；游戏内已验证英文消失。
- 交付文件见附件 zip：`zh_tm_additions.tsv`（可直接追加）、`manual_zh_additions/*.tsv`（可追加到 `tools/ilpatch/manual_zh.<asm>.tsv`，仅含上游缺失的唯一译文；已有译文不重复）、`code_literal_patches.jsonl`（2134 条逐位置清单）、`README_说明.md`（完整方法与统计）。
- 提醒：我本机没有 ilpatch.exe，二进制 DLL 是用 `text_heap.py` 改 #US 堆生成的；Deep/Vis 的 `ilcode.json` 代码补丁未套用（ExternalCode 已保留你原有 ilcode 补丁）。建议你用仓库自己的 `patch_external_dlls.py` 流程 rebuild。

译文来源说明：6.012 汉化包是 Steam 游戏评论区一位玩家分享的网盘资源（据称为该玩家用 AI 跑的汉化），原译者/许可信息我这边无法确认；如合并这些译文，请按你的仓库需要补充署名或说明来源。

说明：我只是在自己这边做了 `localize_xml.py build` 自检和游戏内单点验证，**没有做完整通关/全界面测试**，所以没有直接提 PR；请上游按需取用、验证后再决定是否合并。如果格式不方便合并，我可以再改字段或提 PR。谢谢！
