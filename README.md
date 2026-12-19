# TutorOS Education Skills

老师说「再出一道类似的题」，相似的是题材、解法，还是学生必须作出的那一步判断？这两个中文技能帮助教师把区别说清楚。

| 手头材料 | 技能 | 预期输出 |
| --- | --- | --- |
| 一句出题要求或一份错例 | [命题设计助手](paper-designer/SKILL.md) | 供教师确认的任务设计，说明要观察什么、怎样从答案看出来 |
| 好题、反例或自己的教学经验 | [教育技能生成器](education-skill-creator/SKILL.md) | 可编辑的方法草稿，说明适用条件、判断依据和反例 |

## 用一个例子试试

把所需目录连同 SKILL.md 复制到支持 Agent Skills 的客户端，按客户端方式启用。也可以直接阅读方法，手动试用。

**第一步，设计一次诊断。** 向 paper-designer 提出下面的要求。

> 七年级数学，课上只有五分钟。想区分学生是看不懂折扣，还是找错了计算百分比的基数。请先设计任务，说明哪一步需要学生写出来。

检查设计能否让你看到学生选了哪个量作基数。只得到一个错误的最终数字，还不能判定错因。

**第二步，沉淀教学经验。** 把自己认可和退回的设计去敏后交给 education-skill-creator。

> 从这两份设计中提炼一条可复用的方法。保留能区分错因的关键步骤，说明什么时候不该用它。请换一个情境演示。

再拿涨价问题试一次。如果草稿只会换商品名称，却说不清涨价前后的基数，就退回修改。教师确认后再用于课堂。

## 资料与边界

从 TutorOS Paper 的 1e5c29a 快照独立整理，不含桌面应用。请勿提供学生姓名、联系方式或原始档案。格式校验不能判断教学质量。

安装 PyYAML 后，可在仓库根目录运行以下检查。

~~~shell
python vendor/quick_validate.py paper-designer
python vendor/quick_validate.py education-skill-creator
~~~

[来源与集成说明](SOURCES.md) 中的界面操作仅适用于原应用。[分层教学](vendor/differentiated-instruction/SKILL.md)和[测验生成](vendor/quiz-generator/SKILL.md)来自 SkillMedev，见[许可](vendor/LICENSE-toolkit)。校验脚本的许可见 [LICENSE-openai](vendor/LICENSE-openai)。本项目自有内容采用 [MIT 许可证](LICENSE)。第三方组件和资料沿用各自随附的许可。
