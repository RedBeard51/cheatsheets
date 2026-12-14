# Markdown Cheat Sheet

GitHub Flavored Markdown, used in READMEs, cheat sheets, issues, and pull requests.

## Contents

- [Text](#text)
- [Headings](#headings)
- [Lists](#lists)
- [Links and Images](#links-and-images)
- [Code](#code)
- [Tables](#tables)
- [Quotes and Alerts](#quotes-and-alerts)
- [Other GitHub Features](#other-github-features)
- [Line Breaks and Spacing](#line-breaks-and-spacing)
- [Escaping Characters](#escaping-characters)
- [README Template](#readme-template)
- [Tips](#tips)

---

## Text

| Write | Result |
|---|---|
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `***bold italic***` | ***bold italic*** |
| `~~strikethrough~~` | ~~strikethrough~~ |
| `` `inline code` `` | `inline code` |
| `<kbd>Cmd</kbd>+<kbd>S</kbd>` | <kbd>Cmd</kbd>+<kbd>S</kbd> |

---

## Headings

```markdown
# Page title (use once, at the top)
## Section
### Subsection
#### Smaller subsection
```

Put a space after the `#`. GitHub builds a table of contents from headings automatically (the list icon at the top of the file view).

---

## Lists

```markdown
- Bulleted item
- Another item
  - Nested item (indent 2 spaces)

1. Numbered item
2. Next item
   1. Nested numbered item (indent 3 spaces)

- [ ] Task not done
- [x] Task done
```

Numbered lists can all use `1.` and GitHub still numbers them correctly, which makes reordering easier.

---

## Links and Images

```markdown
[Link text](https://example.com)
[Link to another file in the repo](java-cheatsheet.md)
[Link to a section on this page](#tables)
[Link to a section in another file](git-cheatsheet.md#branches)

![Alt text describing the image](images/screenshot.png)
```

**Section links:** lowercase the heading, replace spaces with `-`, and drop punctuation.
`## Merge Conflicts` becomes `#merge-conflicts`. `## .gitignore` becomes `#gitignore`.

Use relative paths (`images/screenshot.png`) for files in the repo so links still work if the repo is renamed or forked.

Image with a set width (GitHub allows this HTML):

```html
<img src="images/screenshot.png" alt="App window" width="400">
```

---

## Code

Inline: wrap in single backticks, `like this`.

Code block: three backticks, plus the language for color highlighting.

````markdown
```java
public static void main(String[] args) {
    System.out.println("Hello");
}
```
````

Common language tags: `java`, `bash`, `powershell`, `python`, `javascript`, `html`, `css`, `json`, `sql`, `xml`, `gitignore`, `text` (no highlighting).

To show a code block that itself contains three backticks, wrap it in four backticks (like the example above).

---

## Tables

```markdown
| Command | What it does |
|---|---|
| `git status` | shows changes |
| `git log` | shows history |
```

Column alignment:

```markdown
| Left | Center | Right |
|:---|:---:|---:|
| a | b | c |
```

| Left | Center | Right |
|:---|:---:|---:|
| a | b | c |

- Columns don't need to line up in the raw text.
- Use `\|` for a literal pipe character inside a cell.
- Use `<br>` for a line break inside a cell.

---

## Quotes and Alerts

```markdown
> A quoted line.
```

> A quoted line.

GitHub alert boxes:

```markdown
> [!NOTE]
> Useful information.

> [!TIP]
> A helpful suggestion.

> [!IMPORTANT]
> Something needed to succeed.

> [!WARNING]
> Something that could cause problems.

> [!CAUTION]
> Something with risky consequences.
```

> [!WARNING]
> `git reset --hard` deletes uncommitted changes.

---

## Other GitHub Features

**Collapsible section**

```html
<details>
<summary>Click to expand</summary>

Hidden content here. Leave a blank line after the summary so Markdown inside renders.

</details>
```

<details>
<summary>Click to expand</summary>

Hidden content here.

</details>

**Horizontal line:** `---` on its own line.

**Footnotes**

```markdown
JavaFX was removed from the JDK after Java 8.[^1]

[^1]: It became the separate OpenJFX project.
```

**Diagrams** (GitHub draws these from text)

````markdown
```mermaid
flowchart LR
    A[MenuApp] --> B[MainWindow]
    B --> C[BankAccount]
```
````

**Mentions and references** (in issues and pull requests): `@username`, `#12` links issue or PR 12.

**Emoji:** `:white_check_mark:` `:warning:` `:rocket:`

---

## Line Breaks and Spacing

- A blank line starts a new paragraph.
- In `.md` files, a single line break in the raw text is ignored and the lines join. (In GitHub issue and pull request comments, a single line break does show.)
- To force a line break without a new paragraph, end the line with a backslash `\` or use `<br>`.
- Leave a blank line before and after headings, lists, code blocks, and tables, or they may not render.

---

## Escaping Characters

Put a backslash before a character to show it literally:

```markdown
\*not italic\*
\# not a heading
1\. not a list item
```

Characters that may need escaping: `\` `` ` `` `*` `_` `{}` `[]` `()` `#` `+` `-` `.` `!` `|`

---

## README Template

````markdown
# Project Name

One or two sentences on what the project does.

![Screenshot](images/screenshot.png)

## Features

- Feature one
- Feature two

## Requirements

- Java 21 or newer

## Getting Started

```bash
git clone https://github.com/<user>/<repo>.git
cd <repo>
javac -d bin src/<package>/*.java
java -cp bin <package>.<MainClass>
```

## Usage

How to use the program once it's running.

## Project Structure

```text
src/
└── <package>/
    ├── <MainClass>.java
    └── ...
```

## License

MIT
````

Small projects can skip sections that don't apply. Requirements and Getting Started matter most, because they tell someone how to run it.

---

## Tips

- Preview in VS Code: `Cmd+Shift+V` (Mac) or `Ctrl+Shift+V` (Windows), or `Cmd+K V` / `Ctrl+K V` for side by side.
- On GitHub, the **Preview** tab shows the rendered version while editing in the browser.
- Name the main file `README.md`. GitHub shows it on the repo's front page automatically.
- In `.md` files, one sentence per line makes Git diffs easier to read, and it still renders as a normal paragraph.
- Folder trees: draw them inside a `text` code block (`├──`, `└──`, `│`).
