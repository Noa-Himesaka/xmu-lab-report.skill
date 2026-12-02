# 新增课程说明（add_course）

> **目标**：把一门新课程接入 `XMU-lab-report.skill`，使 Skill 在该课程任务中自动加载对的补充文档；**不改主工作流 `SKILL.md`**。
> **前提**：不改动任何已登记课程的现有内容，不删除三条底线（不虚报数据、不编造院系规定、教师当次要求优先）。

---

## 0. 五分钟概览

新增一门课，只做两件事：

1. 在 `references/` 下新增一个 `{course-slug}.md`（内容骨架由 `references/_course-template.md` 复制而来）；
2. 在 `references/course-router.md` 第 1 节路由表登记一行。

`SKILL.md` 里没有任何课程名、格式参数或小节名，因此**不需要**、也**不允许**为新增课程改它。改完同步到 DSH 安装副本即生效，无需重启。

---

## 1. 文件角色（改谁、不改谁）

| 文件 | 角色 | 新增课程时是否改 |
|---|---|---|
| `SKILL.md` | 主工作流：路由 → 抽取 → 格式决策 → 生成/验收。不硬编码课程与小节名 | **不改** |
| `references/course-router.md` | 注册表：课程 → 补充文档；未登记课程的处理；第 3 节实验级反查 | **改**（第 1 节加一行，必要时第 3 节加行） |
| `references/_course-template.md` | 空骨架，7 段带字段说明 | **不改**（只复制） |
| `references/{course-slug}.md` | 该课程的补充文档，7 段 | **新建** |
| `references/default-format.md` | 默认格式规范 + 默认小节名与顺序 | 不改（与课程无关） |
| `references/writing-patterns.md` | 写法范式第 1–5 节 | 不改（被课程文档引用） |
| `references/figure-evidence.md` | 图片证据细则 | 不改 |
| `readme.md` | 分发说明（不被工作流读取） | 可选：第 2 节课程表补一行，给人看 |

**数据流向**：任务开始 → 读 `course-router.md` → 命中课程 → 加载 `{course-slug}.md` → 与 `default-format.md`、`figure-evidence.md`、`writing-patterns.md` 一起构成该次任务的规则集。所以只要路由能命中、文件能打开，新课程就已接入，`SKILL.md` 无需知情。

---

## 2. 两个副本：先确认你在改哪一份

| 位置 | 作用 |
|---|---|
| `F:\Deepseek Harness Workplace\XMU-lab-report.skill\` | 工作区原件（可发布到 GitHub 的那份） |
| `C:\Users\MistA\.dsh\skills\xmu-lab-report\` | DSH 实际加载的安装副本 |

规范做法：**先改工作区原件，再同步安装副本**。只改安装副本会在重新发布时丢失；只改原件则 DSH 里仍是旧版。

```bash
cd "F:/Deepseek Harness Workplace/XMU-lab-report.skill"
D="C:/Users/MistA/.dsh/skills/xmu-lab-report"
cp references/*.md "$D/references/" && cp SKILL.md readme.md "$D/"
```

---

## 3. 步骤 1：确定 slug

规则（写入即定，后续改名要同步路由表）：

- 全小写；只用字母、数字、连字符；**不得**用下划线、空格、中文、大写。
- 形式为 `{学科或课程简称}-{层级}`，与现有命名对齐：`env-ecology-basic`、`ocean-earth-basic`、`chem-basic`、`geo-basic`。
- 不要与已有名冲突（`ls references/` 先看一眼）。
- `_course-template.md` 是模板，**不是**课程文档，任何路由都不得指向它。

---

## 4. 步骤 2：复制模板

```bash
cd "F:/Deepseek Harness Workplace/XMU-lab-report.skill/references"
cp _course-template.md chem-basic.md
```

不要直接编辑 `_course-template.md`；它是所有课程的共同源头，被改坏会影响后续接入。

---

## 5. 步骤 3：填写 7 段

规则：**7 段全部保留，顺序不变**。填不出的写“待补”，不得删段、不得改段号——路由加载与 review 检查都按段号定位。

### 5.1 第 1 段 课程概况

表格 6 行：开课学院、课程名、课程性质（基础/专业基础、学时、是否独立设课）、覆盖模块、教材或指导书特征、报告形式（纸质/电子、是否需预习报告、命名规则）。

判定：只写能核实的。教师当次课表决定实验项目时，不写具体项目清单。

### 5.2 第 2 段 模块或实验类型的报告侧重

表格 4 列：`模块/实验类型 | 报告必须体现 | 常见表格 | 常见图`。一行一个模块，按本课程自己的叫法命名，不合并、不改名。

判定：每行的“必须体现”要能对应到报告的某一节；“常见表格”给出表名而非“一些表格”。

### 5.3 第 3 段 报告结构偏好

必答 5 项（模板已列）：

1. 默认结构用 `default-format.md` 第 10 节，教师 7 节模板按第 11 节映射；
2. 本课程要额外体现的内容（方法依据、质控、安全等）**并入已有小节**，不得新增小节；并写明落到哪个语义槽位（①目的与要求／②器材、试剂与对象／③内容与操作步骤／④数据、分析与结果／⑤讨论与心得）；
3. “实验原理 / 注意事项 / 思考题”是否独立成节；
4. 统计检验、拟合、误差分析首次出现在哪一节；
5. 是否必须有“参考文献”及其体例。

判定：这一段**禁止写具体小节名当规则**（如“第五节写讨论”），只能写语义槽位——小节名由用户或 `default-format.md` 决定。

### 5.4 第 4 段 特有格式与内容要求

逐条写成 **“必须/禁止 + 对象 + 判据”**，例如：

- “结果表必须含实测值、判据或限值、判定三列；限值须注明标准号与类别。”
- “单位写法全文择一（`mg/L` 或 `mg·L⁻¹`），禁止混排。”

判定：每一条都能被 review 模式直接勾选“符合/偏离”。写成“注意规范”“尽量准确”这类不可判定的句子视为无效。

### 5.5 第 5 段 教师特别规定

逐条列，每条注明来源文件与日期；没有就写“暂无”。本段只搬运教师规定，**不得**代替教师发布新规定。

### 5.6 第 6 段 写法范式索引

表格 3 列：`实验类型 | 取用范式 | 要点`，范式只能指向 `writing-patterns.md` 的节：

| 节 | 覆盖 |
|---|---|
| 第 1 节 | 图文排版（分组、版式、编号与图题、间距防断裂、图文对应） |
| 第 2 节 | 公式与分层表格（2.1 公式排版、2.2 三层表、2.3 判定表、2.4 拟合与曲线） |
| 第 3 节 | 观察记录（显微、标本、绘图） |
| 第 4 节 | 多测点分组叙述 |
| 第 5 节 | 从 PPT / 指导书抽取内容 |

判定：**本段禁止出现任何外部文件路径或文件名**（`D:\…`、`学科基础实验（生物）/`、`` `xxx.docx` ``）。Skill 必须能单独分发，不依赖示例报告、PPT、PDF 原件。目录里若要提带课程的约定，写成文字而非路径。

### 5.7 第 7 段 常见缺失项与提醒

按“最常被扣分”排序，每条一句可直接对照的话（“有曲线图无方程与 R²”优于“注意曲线规范”）。

---

## 6. 步骤 4：登记路由

打开 `references/course-router.md`，在第 1 节路由表末尾加一行，**四列，顺序不变**：

```markdown
| 课程名称（用户可能的说法） | 学院 | 补充文档 | 状态 |
|---|---|---|---|
| 分析化学基础实验；分析化学实验；化学化工学院基础实验课 | 化学化工学院 | `references/chem-basic.md` | 已登记 |
```

要点：

- 第一列写**用户可能的各种叫法**，用中文分号 `；` 分隔（课名简称、全称、学院口径都写进去）。这直接决定模糊输入能否命中。
- 第三列必须是反引号包裹的 `references/{slug}.md`，与文件名逐字一致。
- 第四列写“已登记”。

可选：若该课程有明确的实验项目，在第 3 节“实验项目 → 课程反查”加行，**三列**：

```markdown
| 实验项目 | 归口 | 报告侧重（写法范式见 `writing-patterns.md`） |
|---|---|---|
| {实验名} | {学院}（{模块}） | {该实验的报告侧重与范式节号} |
```

两处表格的列数不同（第 1 节 4 列、第 3 节 3 列），加行时不要串列。

---

## 7. 步骤 5：验收（必做，跑脚本）

把下面脚本存为 `verify_course.py`（`references` 的同级或任意位置均可），在 skill 根目录运行：

```bash
python verify_course.py . chem-basic      # 带 slug：校验新课程
python verify_course.py .                 # 不带 slug：只校验全库一致性
```

```python
# -*- coding: utf-8 -*-
"""课程接入校验：python verify_course.py <skill根> [course-slug]；退出码 0 = 通过。只读。"""
import io, os, re, sys

root = sys.argv[1] if len(sys.argv) > 1 else '.'
slug = sys.argv[2] if len(sys.argv) > 2 else None
refs = os.path.join(root, 'references')
fail, warn = [], []

def read(p):
    return io.open(p, encoding='utf-8').read()

# 1) slug 与文件
if slug:
    if not re.fullmatch(r'[a-z0-9]+(-[a-z0-9]+)*', slug):
        fail.append('slug 不合规（只允许小写字母/数字/连字符）：%r' % slug)
    target = os.path.join(refs, slug + '.md')
    if not os.path.isfile(target):
        fail.append('缺少课程文档：references/%s.md' % slug)

# 2) 课程文档：7 段齐全且顺序正确；第 6 段无外部路径
    if os.path.isfile(target):
        s = read(target)
        heads = re.findall(r'^##\s+(\d)\.', s, re.M)
        if heads != ['1', '2', '3', '4', '5', '6', '7']:
            fail.append('二级标题应为 ## 1.…## 7.，实际：%s' % (heads or '无'))
        if '待补' in s:
            warn.append('仍有“待补”字段（允许，交付前建议补齐）')
        m = re.search(r'^## 6\..*?(?=^## |\Z)', s, re.M | re.S)
        if m:
            for pat in (r'[A-Za-z]:[\\/]', r'学科基础实验', r'`[^`]*\.(?:docx|pptx|xlsx|pdf)`'):
                if re.search(pat, m.group(0)):
                    fail.append('第 6 段出现外部路径/文件名：%s' % pat)

# 3) 路由表：第 1 节 4 列；指向的文件存在；新课程已登记
router = os.path.join(refs, 'course-router.md')
if not os.path.isfile(router):
    fail.append('缺少 references/course-router.md')
else:
    rl = read(router).split('\n')
    start = next((i for i, l in enumerate(rl) if l.startswith('## 1.')), 0)
    end = next((i for i, l in enumerate(rl) if i > start and l.startswith('## ')), len(rl))
    for r in rl[start:end]:
        if r.strip().startswith('|') and len([c for c in r.strip().strip('|').split('|')]) != 4:
            fail.append('第 1 节路由表列数不是 4：%s' % r[:50])
    if slug and not any('references/%s.md' % slug in l for l in rl):
        fail.append('路由表未登记 references/%s.md' % slug)
    for m in re.finditer(r'`references/([A-Za-z0-9_-]+\.md)`', read(router)):
        if not os.path.isfile(os.path.join(refs, m.group(1))):
            fail.append('路由指向的文件不存在：references/%s' % m.group(1))

# 4) 全库表格列数一致、代码围栏配对
for name in sorted(os.listdir(refs)):
    if not name.endswith('.md'):
        continue
    lines = read(os.path.join(refs, name)).split('\n')
    i = 0
    while i < len(lines):
        if lines[i].strip().startswith('|'):
            j = i
            while j < len(lines) and lines[j].strip().startswith('|'):
                j += 1
            cols = {lines[k].strip().strip('|').count('|') + 1 for k in range(i, j)}
            if len(cols) > 1:
                fail.append('%s 第 %d-%d 行表格列数不一致：%s' % (name, i + 1, j, sorted(cols)))
            i = j
        else:
            i += 1
    if read(os.path.join(refs, name)).count('\n' + chr(96) * 3) % 2:
        fail.append('%s 代码围栏未配对' % name)

# 5) 主工作流未被塞进课程专属内容
skill = os.path.join(root, 'SKILL.md')
if os.path.isfile(skill):
    for bad in ('env-ecology', 'ocean-earth', 'chem-basic'):
        if re.search(r'^## .*%s' % bad, read(skill), re.M):
            fail.append('SKILL.md 出现课程专属小节，主工作流不应改动')

print('— 验收结果 —')
for w in warn:
    print('  WARN  ' + w)
for f in fail:
    print('  FAIL  ' + f)
print('  通过' if not fail else '  共 %d 项失败' % len(fail))
sys.exit(1 if fail else 0)
```

脚本判定的 6 件事：slug 合规且文件存在 → 7 段齐全有序 → 第 6 段无外部依赖 → 路由表列数正确且已登记 → 路由指向的文件都存在 → 全库表格与围栏未被改坏 → 主工作流没被塞入课程内容。

人工再确认两条脚本查不出的：

1. 第 4 段每条是否**可判定**（能被 review 勾“符合/偏离”）；
2. 第一列的“用户可能叫法”是否覆盖了真实说法（问一句：学生会怎么称呼这门课？）。

---

## 8. 步骤 6：同步与生效

```bash
cd "F:/Deepseek Harness Workplace/XMU-lab-report.skill"
D="C:/Users/MistA/.dsh/skills/xmu-lab-report"
cp references/*.md "$D/references/" && cp SKILL.md readme.md "$D/"
diff -rq references "$D/references" && echo SYNC-OK
```

生效方式：DSH 每次任务重读 skill 文件，**无需重启**。下次任务用 `/xmu-lab-report` 或自然语言触发时，路由即命中新课程。

自检一句话：随便发一个该课程的任务，看交付说明里是否回显“加载了 `references/{slug}.md`”。回显了就算接通。

---

## 9. 回滚

```bash
cd "F:/Deepseek Harness Workplace/XMU-lab-report.skill"
git checkout -- references/course-router.md      # 若有版本控制
rm references/chem-basic.md                        # 删课程文档
cp references/course-router.md "C:/Users/MistA/.dsh/skills/xmu-lab-report/references/"
```

回滚只需两步：删掉课程文档 + 删掉路由表那一行。因为 `SKILL.md` 从未改动，回滚不会留下半接入状态。

---

## 10. 禁止事项（违反即视为接入失败）

1. 在 `SKILL.md` 里写课程名、课程专属小节名、课程专属格式参数。
2. 在课程文档里写具体小节名当规则（只能写语义槽位）。
3. 在 `references/` 里放示例报告、PPT、PDF 或任何指向它们的路径。
4. 让路由表指向 `_course-template.md` 或指向不存在的文件。
5. 删段、调段序、改段号；把模板的 7 段压成 3 段。
6. 代教师发布规定；把“听说”“大概”写成学院要求。
7. 修改已登记课程的文件来“适配”新课程。

---

## 11. 错误对照表

| 现象 | 原因 | 修法 |
|---|---|---|
| 任务里该课程走了通用逻辑，没加载补充文档 | 路由表没登记，或第一列没有用户实际用的叫法 | 第 1 节加行；补全近义说法 |
| 日志报 `skill file ... ignored: frontmatter requires name and description` | 改坏了 `SKILL.md` frontmatter | 从安装副本或版本控制恢复；新增课程不需要动 frontmatter |
| `/xmu-lab-report` 无反应 | 目录层级不是 `<skills 根>/xmu-lab-report/SKILL.md` | 检查目录形状；`name` 必须小写连字符 |
| 校验脚本报“第 6 段出现外部路径” | 把 `/学科基础实验（生物）/xx.docx` 写进了范式索引 | 改成文字描述＋`writing-patterns.md` 节号 |
| 校验脚本报“表格列数不一致” | 加行时漏了竖线或多了列 | 对照原表列数重写该行 |
| 改完 DSH 里仍是旧行为 | 只改了工作区原件 | 执行第 8 节同步 |
| review 无法判定某条格式要求 | 第 4 段写成了“注意规范”这类软话 | 改成“必须/禁止 + 对象 + 判据” |

---

## 12. 一份填好的最小示例（示意，不是真实院系规定）

下面只示范**格式**，所有内容都是占位，接入真实课程时必须替换为用户/教师提供的材料：

```markdown
# 化学化工学院 分析化学基础实验 补充文档

## 1. 课程概况

| 项目 | 内容 |
|---|---|
| 开课学院 | {学院} |
| 课程名 | 分析化学基础实验 |
| 课程性质 | {基础实验 / 学时 / 是否独立设课} |
| 覆盖模块 | 滴定分析、重量分析、分光光度法 |
| 教材或指导书特征 | {待补} |
| 报告形式 | {纸质 / 电子；预习报告要求} |

## 4. 特有格式与内容要求

- 每个滴定结果必须给出初读、终读、消耗体积三列，并附相对偏差；平行测定次数写在表注。
- 浓度计算须逐式编号，参数名与表列名一致。
- 单位全文择一（`mol/L` 或 `mol·L⁻¹`），禁止混排。

## 6. 写法范式索引（不依赖任何外部文件）

| 实验类型 | 取用范式 | 要点 |
|---|---|---|
| 滴定与浓度计算 | 第 2 节（公式与分层表格） | 三层表：原始读数→计算→结果与偏差；公式逐式编号 |
| 分光光度法标准曲线 | 第 2.4 节（拟合与曲线） | 方程＋R²＋点数＋浓度范围四项齐全 |
```

---

## 13. 完成判据

接入完成 = 下列全部成立：

- [ ] `references/{slug}.md` 存在，7 段齐全有序，slug 合规；
- [ ] 第 6 段无外部路径；第 4 段每条可判定；第 3 段只用语义槽位；
- [ ] `course-router.md` 第 1 节已登记，第一列覆盖真实叫法；
- [ ] `verify_course.py . {slug}` 退出码 0；
- [ ] 工作区原件与 `~/.dsh/skills/xmu-lab-report/` 内容一致；
- [ ] `SKILL.md` 未被修改（`git diff` 或 `cmp` 可证）；
- [ ] 一次真实任务能回显加载了该课程文档。
