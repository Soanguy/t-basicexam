# t-basicexam 项目

> **English Version**: [README.md](../../README.md)

---

## 模块概览

| 模块 | 类型 | 描述 |
|------|------|------|
| **t-basicexam** | 试卷生成 | 选择题、填空题、材料题、问答题、完形填空等 |

---

## t-basicexam - 试卷生成模块

<img style="box-shadow: 0 0 10px rgba(0, 0, 0, 0.5);" src="https://files.seeusercontent.com/2026/05/02/icF6/260502200738.png">

### 功能特性

- **选择题** - 支持单选、多选，自动判分
- **填空题** - 灵活的答案格式
- **判断题** - 专用 `truefalse` 环境与 `\titem[*]` 标记
- **选词填空** - `optclose` 环境与 `\oitem` 标记
- **材料题** - 支持长文本材料引用
- **问答题** - 自由作答空间
- **完形填空** - 文本挖空与答案配对
- **答案控制** - 统一管理标准答案
- **分数控制** - 灵活的分值配置
- **成绩表** - `\partio` 收集分数，`\typegrade` 输出成绩表
- **选项乱序** - `\ORDER` 按种子打乱并自动编号[experimental]
- **题头控制** - 自定义题目编号和格式
- **符号与徽章** - 全部由 MetaFun 绘制，无需外部符号字体

### 使用示例

#### 完整命令语法

```tex
\usemodule[basicexam][mode=teacher]

\startquestion[point=4,showanswer=true,answer=B]
  这是题目题干内容。
  \startchoice
    \startcitem 选项 A \stopcitem
    \startcitem[*] 选项 B（正确答案）\stopcitem
    \startcitem 选项 C \stopcitem
    \startcitem 选项 D \stopcitem
  \stopchoice
  \startanswer
    这是答案解析。
  \stopanswer
\stopquestion
```

#### 快捷命令语法

```tex
\question[point=4,showanswer=true]{这是题目题干。\choice{选项A,{[*]选项B},选项C,选项D}}
```

#### 填空题

```tex
\startquestion
  李白，字\fillin{太白}，号\fillin{青莲居士}，唐代著名诗人。
\stopquestion
```

#### 材料题

```tex
\startmaterial[title={参考文献},author={作者},source={来源}]
  材料内容... \indicator{标记文本}
\stopmaterial

\startquestion
  \indicator{标记文本} 相关问题？
  \choice{答案A,答案B,答案C,答案D}
\stopquestion
```

#### 完形填空

```tex
\startclose[showanswer=true,point=10]
在春天，\closechoice{花开,叶绿,鸟鸣,雨落}的季节里，
我们\closechoice{漫步,奔跑,跳跃,飞翔}在公园里。
\stopclose
```

#### 问答题

```tex
\startwriting[point=20]
  请写一篇关于环保的作文，不少于300字。
  \startanswer
    参考范文...
  \stopanswer
\stopwriting
```

#### 试卷标题

```tex
\definepapertitle[myexam]
\setuppapertitle[myexam][
    list={secret,examtitle,subject,information,notice},
    secret={绝密 ★ 启用前},
    examtitle={2024年期末考试},
    subject={语文},
    information={总分:100分，考试时间:90分钟},
    notice={注意事项...},
]
\makepapertitle[myexam]
```

#### 答案与成绩输出

```tex
% 在试卷开头开启一个成绩收集分区（可选 uid）
\partio[first]

% ... 题目 ...

% 输出成绩表；partios 留空表示最新的 partio
\typegrade[partios=first, layout=cols, showanswer=true]

% 导出完整答案树到 TSV
\UnlimitedExport{answers.tsv}
```

#### 判断题

```tex
\starttruefalse[point=2,showanswer=true]
  \titem[*]{地球是太阳系的一颗行星。}
  \titem{太阳从西边升起。}
\stoptruefalse
```

#### 选词填空

```tex
\startoptclose[point=2,showanswer=true]
The latest \oitem[answer=engineering]{engineer} techniques are applied to create
this protective \oitem[answer=functional]{function} structure.
\stopoptclose
```

#### 选项乱序

```tex
\ORDER[seed=42,numbering=characters]{甲,乙,丙,丁,戊}
```

乱序后的答案可用 `\ctxlua{thirddata.basicexam.collectd_orderanswer()}` 输出。

#### 符号与徽章

```tex
\setupmark[style=handdrawn]     % 手绘风格符号
\setupmark[style=normal]        % 默认正式风格

\circledtext{1}                 % 圆圈文本
\DrawBadge[shape=square,radius=0pt,text=正确]{1}
```

所有标记符号均由 MetaFun 绘制，不需要安装 NotoSansSymbols 等外部符号字体。

---

## 安装说明

1. 下载项目文件
2. 将 `tex/context/third/basicexam/` 整个目录复制到 ConTeXt 的模块目录，例如 `tex/texmf-modules/tex/context/third/basicexam/`
3. 在终端运行：`mtxrun --generate` 刷新文件索引
4. 在 TeX 文件中使用相应模块：
   - `\usemodule[basicexam]`

---

## 文档与示例

- **[basicexam 手册](basicexam-manual.tex)**：详细的使用指南
- **[basicexam 手册（英文）](basicexam-manual-en.tex)**：详细的使用指南（英文版）
- **[试卷生成测试](test-exam.tex)**：basicexam 模块测试示例
