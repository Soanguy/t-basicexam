# t-basicexam Project

> **Chinese Version**: [README_CN.md](doc/context/third/basicexam/README_CN.md)

---

## Modules Overview

| Module | Type | Description |
|--------|------|-------------|
| **t-basicexam** | Exam Generation | Multiple choice, fill-in-the-blank, reading comprehension, essay questions, cloze tests, etc. |

---

## t-basicexam - Exam Generation Module

<img style="box-shadow: 0 0 10px rgba(0, 0, 0, 0.5);" src="https://files.seeusercontent.com/2026/05/02/icF6/260502200738.png">

### Features

- **Multiple Choice Questions** - Support for single and multiple selections with automatic grading
- **Fill-in-the-Blank** - Flexible answer formats
- **True/False Questions** - Dedicated `truefalse` environment and `\titem[*]` marker
- **Option Cloze** - `optclose` environment and `\oitem` marker
- **Reading Comprehension** - Support for long text material references
- **Essay Questions** - Free response spaces
- **Cloze Tests** - Text gap-filling with answer matching
- **Answer Control** - Centralized answer management
- **Score Control** - Flexible point configuration
- **Grade Tables** - `\partio` collects scores, `\typegrade` renders them
- **Item Shuffling** - `\ORDER` shuffles with a seed and numbers automatically[experimental]
- **Question Header Control** - Custom question numbering and formatting
- **Symbols & Badges** - Drawn with MetaFun; no external symbol font required

### Usage Examples

#### Full Command Syntax

```tex
\usemodule[basicexam][mode=teacher]

\startquestion[point=4,showanswer=true,answer=B]
  This is the question stem.
  \startchoice
    \startcitem Option A \stopcitem
    \startcitem[*] Option B (Correct Answer) \stopcitem
    \startcitem Option C \stopcitem
    \startcitem Option D \stopcitem
  \stopchoice
  \startanswer
    This is the explanation.
  \stopanswer
\stopquestion
```

#### Quick Command Syntax

```tex
\question[point=4,showanswer=true]{Question stem.\choice{Option A,{[*]Option B},Option C,Option D}}
```

#### Fill-in-the-Blank

```tex
\startquestion
  The capital of China is \fillin{Beijing}.
\stopquestion
```

#### Cloze Test

```tex
\startclose[showanswer=true,point=10]
In spring, the season of \closechoice{flowers,leaves,birds,rain},
we \closechoice{walk,run,jump,fly} in the park.
\stopclose
```

#### True/False Questions

```tex
\starttruefalse[point=2,showanswer=true]
  \titem[*]{The Earth is a planet in the solar system.}
  \titem{The Sun rises in the west.}
\stoptruefalse
```

#### Option Cloze

```tex
\startoptclose[point=2,showanswer=true]
The latest \oitem[answer=engineering]{engineer} techniques are applied to create
this protective \oitem[answer=functional]{function} structure.
\stopoptclose
```

#### Grade Output

```tex
% Start a score-collection block (optional uid)
\partio[first]

% ... questions ...

% Render the grade table
\typegrade[partios=first, layout=cols, showanswer=true]

% Export the full answer tree
\UnlimitedExport{answers.tsv}
```

#### Shuffling and Symbols

```tex
\ORDER[seed=42,numbering=characters]{A,B,C,D,E}

\setupmark[style=handdrawn]     % hand-drawn symbols
\setupmark[style=normal]        % formal style (default)

\circledtext{1}
\DrawBadge[shape=square,radius=0pt,text=Right]{1}
```

All marking symbols are drawn with MetaFun; no external symbol font such as
NotoSansSymbols is required.

#### Essay Writing

```tex
\startwriting[point=20]
  Write an essay about environmental protection (at least 300 words).
  \startanswer
    Reference essay...
  \stopanswer
\stopwriting
```

---

## Installation

1. Download the project files
2. Copy the whole `tex/context/third/basicexam/` directory into the ConTeXt module tree, e.g. `tex/texmf-modules/tex/context/third/basicexam/`
3. Run `mtxrun --generate` to refresh the file index
4. Use modules in your TeX files:
   - `\usemodule[basicexam]`

---

## Documentation & Examples

- **[Chinese README](doc/context/third/basicexam/README_CN.md)** - Complete documentation in Chinese
- **[basicexam Manual](doc/context/third/basicexam/basicexam-manual.tex)** - Detailed usage guide
- **[Test Files](doc/context/third/basicexam/)**:
  - **[test-exam.tex](doc/context/third/basicexam/test-exam.tex)** - Exam generation tests
  - **[exam-luatest.tex](doc/context/third/basicexam/exam-luatest.tex)** - Lua interface and answer tree tests
