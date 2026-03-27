# MEMORY.md - Long-Term Memory

> Curated knowledge, decisions, and preferences. Updated periodically from daily logs.

---

## User Profile

<!-- User's name, preferences, background -->

## Key Decisions

<!-- Important decisions and their context -->

## Lessons Learned

<!-- Lessons from past interactions -->

### 2026-03-15 蜜蜂漫画创作经验

**问题**：直接按用户需求生成内容，没有遵循 comic-mp 技能规范，导致流程混乱、反复修改。

**核心经验（必须遵守）**：

1. **创作流程**：每次创作漫画公众号，必须先读取 comic-mp/SKILL.md，按"阶段一→阶段二→阶段三"执行

2. **蜜蜂角色特征**：
   - ❌ 禁止：双腿、双脚、任何形态的腿
   - ✅ 必须：悬浮在空中（hovering/floating）
   - 特征：圆胖黄身体 + 深色横条纹 + 豆豆眼 + 粉色腮黄 + 小角 + 白圆形翅膀

3. **漫画对比公式**：
   - Top Panel：美好幻想 → 极致华丽、梦幻、粉/金色、笑容
   - Bottom Panel：残酷真相 → 极致破败、灰/黑色、哭泣
   - 上下对比必须极端：一边天堂，一边地狱

4. **提示词强化**：
   - 基础提示词容易被忽略细节
   - 强化版格式：`STRICT: bee has NO legs, always hovering` + `EXTREME happy/luxury scene` vs `EXTREME dark/contrast scene`

5. **检查清单**：
   - [ ] 读取 comic-mp/SKILL.md
   - [ ] 蜜蜂无脚
   - [ ] 上下对比极端
   - [ ] 用 V7.0 排版模板

**触发词**：易小蜂漫画、蜜蜂漫画、趣味漫画、公众号漫画、讽刺漫画、创作漫画

### 2026-03-15 邮箱定时任务问题

**问题**：定时任务执行时报错 "message 工具需要 to 参数但未暴露该参数"

**根因**：
1. 旧任务配置让 subagent 调用 message 工具发送 QQ 消息
2. message 工具对 qqbot 渠道的 `to` 参数有 bug（无法识别）
3. 任务删除后调度已排好，仍执行了一次

**解决方案**：
- ✅ 不让 subagent 调用 message 工具
- ✅ 使用 cron 的 `--announce` + `--channel qqbot` + `--to` 配置
- ✅ 让 cron 的 delivery 机制（announce 模式）发送结果

**正确配置示例**：
```bash
openclaw cron add \
  --name "邮箱检查" \
  --cron "0 0 8,12,18 * * *" \
  --tz "Asia/Shanghai" \
  --session isolated \
  --message "检查邮件，直接输出结果（不要调用 message 工具）" \
  --model minimax-m2.5-highspeed \
  --channel qqbot \
  --to "用户ID" \
  --announce
```

**教训**：不要在 subagent prompt 中调用 message 工具发 QQ，使用 cron 的 announce 机制代替。

### 2026-03-25 Gemini 提示词生成错误（必须遵守）

**问题**：用户确认 Phase 1 创意后，要求输出提示词时，我只发了一句简短指令，没把用户确认的完整6个故事内容发给 Gemini。导致 Gemini 生成了自己的创意版本，与用户原意不符。

**根因**：
1. SKILL.md 没有明确要求"把确认的 Phase 1 内容完整发给 Gemini"
2. 我误以为 Gemini 能记住之前的对话内容

**必须遵守的规则（已更新到 SKILL.md）**：
1. 用户确认 Phase 1 创意后 → 立即创建项目文件夹，保存 creative_report.md
2. 用户要求输出提示词时 → 必须把完整的 6 个故事内容发给 Gemini
3. 发送格式：必须包含每个故事的完整上格/下格描述、道具文字
4. 如果 Gemini 分段输出要求确认 → 直接回复"继续输出全部，不要分段确认"

**教训**：Gemini 的上下文窗口有限，每次都要显式传递确认的内容，不能依赖"它应该记得"。

### 2026-03-25 提示词审查规范

**问题**：Gemini 输出多个故事时用"（同上..."省略画风，导致生图质量不稳定。

**规范**（已写入 SKILL.md）：
1. 审查只补全三个部分：全局画风与材质、主角设定、负面要求
2. 其他所有内容（上下格描述、可见文字、讽刺证据等）必须**严格从 Gemini 返回复制，不做任何修改**
3. 补全 = 把省略的补充完整，不是重写

**教训**：生图效果取决于提示词完整性，但也不能因为"补全"而改写了故事特定的内容。

### 2026-03-25 易小蜂参考图缺失问题

**问题**：生成的角色与易小蜂不一致，因为没有使用参考图。

**参考图路径**：`~/Desktop/漫画/CK.png`

**SKILL.md 已更新**：在"4）生图输出规则"中增加了"必须使用参考图"的要求。

**教训**：易小蜂是固定形象，生图时必须传入参考图 `--image-file ~/Desktop/漫画/CK.png`，否则角色会变形。

**问题**：
1. 今早 8 点 cron 定时发布，视频号没发但显示"成功"；抖音发了两条重复
2. 之后多次测试视频号一直报"图片超过 512KB"

**根因分析**：

1. **蚁小二 API 撒谎问题**：`publish-flow` 返回"成功"只表示任务**已提交到队列**，不代表真的在平台发布成功。API 无法区分"排队中"、"发布中"、"发布成功"、"发布失败"。

2. **图片大小问题**：项目中"压缩.jpg"命名的图实际是 730-780KB，仍超过视频号 512KB 限制。需要：
   - 压缩到真正 500KB 以下（用 `_压500.jpg` 命名）
   - 如果压缩到极限仍超，需要缩小尺寸（如宽度从 3584→2000）再压质量

3. **抖音重复发布**：看 session 日志发现 cron 在 00:00 触发了两次（间隔15秒），导致发布两次。可能是 cron 的 `deleteAfterRun` 在上一个任务还在跑时没生效。

**解决方案**：
- 发布前：检查图片大小，确保视频号用 ≤500KB 的图
- 发布后：用 `get-publish-records` API 验证实际发布状态
- 脚本中 `throw e` 让 cron 知道失败，而不是吞掉错误

**SKILL.md 已更新**：增加了"8.2）发布验证机制"章节，说明蚁小二 API 的局限性和验证方法。

## Projects

<!-- Ongoing projects and their status -->

## Preferences

<!-- User preferences, communication style -->

---

*Updated: 2026-03-13*
*Architecture: Three-layer (NOW → Journal → Wisdom)*
