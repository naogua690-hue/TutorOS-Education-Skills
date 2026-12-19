# 教学方法与命题设计

两个独立的 Agent Skills 在 paper-designer 和 education-skill-creator 中。可以单独复制任一目录到兼容的技能客户端。Paper 读取正文，在 backend/design.py 附加应用所需的结构化返回格式。老师生成的技能只包含文字，不加载脚本。导出 ZIP 内含「技能名/SKILL.md」。导出格式校验不等于教学质量审核。

## 使用与试验

在 Paper 的教学方法库，输入去敏案例及希望保留的思维步骤，提炼后对照教学目标修改。先用一条陌生教师需求测试，确认没有照搬原题或发明学情，再决定是否长期采用。勾选审核并保存后，需要再点「用于本次」。换卷默认不带入。浏览器本地保存与桌面服务地址和用户配置文件有关，跨设备请导出。当前没有整包导入功能，可手动填入已有技能内容。保存同名条目会提示替换。

## 外部组成和来源

- [SkillMedev educators-toolkit](https://github.com/SkillMedev/educators-toolkit/tree/82b4a73c6b4347cc1ce71dc6a6a050a9a6c37504)，MIT，原文位于 vendor/quiz-generator 与 vendor/differentiated-instruction，许可 vendor/LICENSE-toolkit。明确选基础补弱时读取第六步中撤除辅助的方法，其余设计参考出题技能第四步的题干与干扰项设计。通用方法只作条件参考，未引入外部程序、托管服务或整份固定卷型。
- [OpenAI skill-creator](https://github.com/openai/skills/tree/main/skills/.system/skill-creator)，本机安装副本的 quick_validate.py 原样保留，SHA-256 d5f7765b4453b98cee2f32e40f1019a55c5208547d73408ed97adb6c034cc608。Apache 2.0，许可 vendor/LICENSE-openai，依赖 PyYAML。用于打包前校验，未引入其他代理执行环境。
- 调研了 [QuizWeaver](https://github.com/Robyn-Collie/QuizWeaver)、[exam-paper-skill](https://github.com/haitanghuaweimianTom/exam-paper-skill)、[Anthropic skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) 和 [skills-ref](https://github.com/agentskills/agentskills/tree/main/skills-ref)。前两个侧重整套测验平台或从资料制作成品，后两个分别面向通用技能迭代和示例校验。此次没有引入这些项目的代码。
