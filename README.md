# Personal Writing Style

一个可继续校准的中文写作 skill，支持文章起草、轻度润色、按文风重写，以及按需生成文章配图。

通用文章采用自然、温和、简洁连贯的表达。行业分析优先写业务判断和依据，实操教程、复盘与技术方案按稿件用途选用不同写法。长文章默认用中文数字分章，小节用阿拉伯数字编号。文风画像可以按使用者自己的文章继续调整。

## 安装

将仓库克隆或下载到个人 skills 目录，并将文件夹命名为 `personal-writing-style`。Codex 通常使用 `$CODEX_HOME/skills`；未设置时使用用户目录下的 `.codex/skills`。

确保最终目录结构为：

```text
personal-writing-style/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── style-profile.md
    ├── examples.md
    ├── industry-analysis.md
    ├── practical-writing.md
    └── article-images.md
```

`README.md` 和 `LICENSE` 为仓库说明与许可文件，可以一并保留。

## 使用

```text
用 $personal-writing-style 润色下面这篇文章，保留原意和主要结构。
```

```text
用 $personal-writing-style 根据下面的素材起草文章，读者是初学者。
```

```text
用 $personal-writing-style 写这份技术方案，交代推荐设计、关键取舍和验收条件。
```

```text
用 $personal-writing-style 为这篇文章生成一张配图。
```

文章配图默认横向 16:9、简洁浅色系；模块和层级关系使用架构图，步骤与决策过程使用流程图。用户当次指定的尺寸、风格或输出格式优先。仅写文章不会自动触发生图。

文字编辑不需要额外 API 或脚本。实际生图需要宿主环境提供图像生成能力，默认衔接可用的 `imagegen` skill 与内置 `image_gen` 工具。工具不可用时会说明情况，不自动调用其他外部付费服务；需要 Mermaid 等指定格式时按当次要求处理。

## 调整为自己的文风

编辑 `references/style-profile.md` 记录已确认的偏好，使用 `references/examples.md` 中的对照方式添加简短示例。区分长期习惯与单篇要求，保留尚未确认的选项，不把一次修改扩大为普遍禁令。

公开版只包含通用规则和虚构样文，不包含个人身份、联系方式、本机绝对路径或私人对话记录。添加自己的文章、反馈和配置后，再次公开前需检查新增内容与 Git 历史。

## 许可

[MIT License](LICENSE)。
