# Cache-Optimized Document Handling / 缓存优化文档处理

**English / 中文：**

This guide describes how to structure skill content so repeated use stays cache-friendly.
本指南说明如何构建技能内容，让重复使用时更利于缓存。

## Key Principles / 关键原则

1. **Stable Prefix / 稳定前缀**
   - Put stable content first / 将稳定内容放在前面
   - Skill metadata / 技能元数据
   - Core principles / 核心原则
   - Execution flow / 执行流程

2. **Variable Suffix / 可变后缀**
   - Put variable content last / 将可变内容放在后面
   - Project-specific details / 项目特定细节
   - Task specifics / 任务细节
   - Dynamic inputs / 动态输入

3. **Consistent Format / 一致格式**
   - Reuse the same section names / 复用相同的 section 名称
   - Keep bilingual pairs in the same order / 保持双语顺序一致
   - Avoid duplicating the same rule in multiple files / 避免在多个文件重复同一条规则

## Cache Hit Optimization / 缓存命中优化

**English:**
1. Keep skill description, role, conflict rules, and execution flow stable.
2. Put project-specific task details and file paths in the handoff docs.
3. Keep template headings consistent across `SKILL.md`, `worker-handoff.md`, and execution templates.
4. Prefer short, reusable wording over long paraphrases.

**中文：**
1. 保持技能描述、角色、冲突规则和执行流程稳定。
2. 把项目特定任务细节和文件路径放在交接文档里。
3. 让 `SKILL.md`、`worker-handoff.md` 和执行模板的标题保持一致。
4. 优先使用短而可复用的表述，少用长篇改写。

## Cache Monitoring / 缓存监控

Monitor these metrics:
- `cache_creation_input_tokens`
- `cache_read_input_tokens`
- `hit_rate = cache_read / (cache_read + input_tokens)`

Target for this skill bundle: 60-85%.
本 skill 组合的目标：60-85%。

## Troubleshooting Low Hit Rate / 缓存命中率偏低排查

If hit rate falls below 60%, check in order:

**English:**
1. **Is the SKILL.md stable?** Even small wording changes invalidate the entire cached prefix. Avoid frequent edits to stable sections.
2. **Are project-specific details leaking into SKILL.md?** File paths, task specifics, and dynamic content belong in handoff docs — not in the skill definition.
3. **Are section headings consistent across files?** If `SKILL.md`, `worker-handoff.md`, and templates use different heading names, the cache cannot reuse across them.
4. **Is the reading order stable?** If the worker reads files in a different order each run, the prefix changes and cache misses.
5. **Is the stable prefix long enough?** If the stable portion is too short relative to the variable portion, the hit rate will be low regardless of structure.

**中文：**
1. **SKILL.md 是否稳定？** 即使是措辞的小改动也会使整个缓存前缀失效。避免频繁编辑稳定部分。
2. **项目特定细节是否泄漏到 SKILL.md？** 文件路径、任务细节和动态内容应该放在交接文档里，而不是技能定义里。
3. **各文件的 section 标题是否一致？** 如果 `SKILL.md`、`worker-handoff.md` 和模板使用不同的标题名，缓存无法跨文件复用。
4. **阅读顺序是否稳定？** 如果每次运行时 worker 以不同顺序读文件，前缀会变化导致缓存未命中。
5. **稳定前缀是否足够长？** 如果稳定部分相对于可变部分太短，无论结构如何优化，命中率都会偏低。

## Best Practices / 最佳实践

1. **Keep stable content stable / 保持稳定内容稳定**
   - Do not change the skill description frequently / 不要频繁更改技能描述
   - Use consistent terminology / 使用一致术语

2. **Separate concerns / 分离关注点**
   - Stable vs variable / 稳定与可变
   - Global vs project-specific / 全局与项目特定

3. **Use templates / 使用模板**
   - Standardize common patterns / 标准化常见模式
   - Reduce unique content / 减少独特内容

4. **Monitor and adjust / 监控和调整**
   - Track cache hit rates / 跟踪缓存命中率
   - Optimize based on data / 基于数据优化

## Token Savings / Token 节省

**English:**
With proper cache optimization:
- 60-85% cache hit rate for repeated skill use
- Reduced token costs
- Lower latency
- Faster response times

**中文：**
通过适当的缓存优化：
- 重复使用 skill 时可达到 60-85% 缓存命中率
- 降低 token 成本
- 减少延迟
- 更快响应时间
