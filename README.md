# 文风锻造·无空格（dsh-prose-forge-tight）

![封面](assets/cover-wide.png)

这是 [dsh-prose-forge](https://github.com/LGD-Haichao/dsh-prose-forge) 的变体。

**唯一的行为差异**：汉字与英文之间的空格默认算排版错误。

| | 原版 | 这一版 |
| --- | --- | --- |
| `放在 Redis 里` | 不报，保留原样 | 报错，建议改成 `放在Redis里` |
| `typographySkip` 默认值 | `['cjk-latin-space']` | `[]` |
| 其余19项检查 | 一样 | 一样 |
| 文风规则、结构审计、判定口径 | 一样 | 一样 |

为什么会有两个版本：中英之间该不该留空格，中文技术圈里没有统一共识。原版选择不替用户定，需要时手动清；这一版直接把「不留空格」当成规矩。规则代码是同一份，只改默认值。

## 装

```sh
dsh plugin --profile desktop add github:LGD-Haichao/dsh-prose-forge-tight
```

装完重启DSH，或到插件页把开关关一次再开。确认装上的标志：扫描报告末尾带版本号（形如 `· v0.1.0`）。

## 和原版一起装

可以同时装，不会撞名：

| | 原版 | 这一版 |
| --- | --- | --- |
| 插件id | `prose-forge` | `prose-forge-tight` |
| 工具 | `prose_check` / `prose_fix` / `prose_rules` | `prose_check_tight` / `prose_fix_tight` / `prose_rules_tight` |
| 技能 | `prose-forge-write` / `prose-forge-doc` | `prose-forge-write-tight` / `prose-forge-doc-tight` |
| 提示词段名 | `prose-forge-contract` | `prose-forge-tight-contract` |

同时装两份会让每轮系统提示词多一份契约（约1150字）。只为对比两种口径时再这么干。

## 配置

profile的 `cordis.patch.yml` 里这一段：

```yaml
- id: prose-forge-tight
  name: dsh-prose-forge-tight
  config:
    typographySkip: []      # 想保留空格就填 ['cjk-latin-space']
  disabled: false
```

改完即时生效，不用重启。其余配置项和原版相同：`enabled`、`order`、`registerTools`、`registerSkills`、`extraBanned`、`customRules`、`typographySkip`。

## 工具

### `prose_check_tight`

扫文本或文件。`text` 扫一段，`path` 扫文件且全文不进上下文。返回文风命中、结构审计、中文排版体检三块。默认就检查中英空格。

`skip` 参数能临时跳过某条：传了就覆盖配置里的列表。

### `prose_fix_tight`

把可机械修正的问题改掉。给 `text` 返回改好的文本，给 `path` 就地改写文件，`dryRun` 只预览。默认只清中英空格；`kinds` 可以指定别的检查项。

代码块、行内代码、URL、frontmatter、HTML注释、数学块一律不动。一次调用会反复修到稳定，不会留下「再跑一遍还能改」的残留。

### `prose_rules_tight`

按需取回规则全文：`direct` 十条详解带改写示例、`doc` 文件写作规范、`slop` AI 腔词表、`workflow` 写作流程、`checkpoints` 改稿检查点、`examples` 改写样例库、`all` 全量。

## 技能

- `prose-forge-write-tight`：写长文的六步流程
- `prose-forge-doc-tight`：交付型文件的结构规范

## 可关的检查项

20条都能单独关。把名字填进 `typographySkip`（配置里）或 `skip`（单次调用），那条就不报了：

- `halfwidth-punct`
- `halfwidth-punct-mixed`
- `halfwidth-period`
- `ellipsis`
- `dash-double-hyphen`
- `dash-single`
- `ascii-quote-cn`
- `fullwidth-alnum`
- `repeat-punct`
- `punct-line-start`
- `space-before-punct`
- `fullwidth-space`
- `cjk-space`
- `invisible-char`
- `double-space`
- `trailing-space`
- `en-punct-cjk`
- `halfwidth-paren-cn`
- `cjk-latin-space`
- `unbalanced-mark`

这一版的默认值是空列表——一条都不跳过，包括 `cjk-latin-space`。

## 其余

检查项完整清单、20条规则详解、跨机器注意事项、受限网络下怎么推送——都和原版一致，见 [原版README](https://github.com/LGD-Haichao/dsh-prose-forge)。

代码同一份，本仓库只改默认值和命名。

## 不处理的情况

插件不区分文言文与白话文。文言段落按现代汉语规则扫描，残句与句长等指标可能误报。实际使用中，文言文本大多会被工具自动翻译成流畅的白话文，因此不做专门豁免。

## 点个Star

用着顺手的话，欢迎到GitHub给仓库点个Star，也就是收藏、星标：

- 原版：https://github.com/LGD-Haichao/dsh-prose-forge
- tight版：https://github.com/LGD-Haichao/dsh-prose-forge-tight

Star数多了，仓库更容易被搜到，也方便别人判断这个项目有没有在维护。

## 许可

MIT。
