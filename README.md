# Web calculator comparison

This repository is a small **AI tooling lab**: the same natural-language prompt was used to build a **single-file web calculator** (HTML, CSS, and JavaScript) in four different environments. The goal is to compare how each tool interprets the request and what it produces on the **first try**, without follow-up refinements.

The **root** page (`index.html`) is a dark comparison shell that embeds all four implementations side by side in iframes so layout and behavior match opening each file on its own. That hub page was built in **Cursor**.

## The four technologies

Each folder holds one self-contained calculator. They are not four different programming languages; they are **four products** used as the “agent” or assistant while building the same kind of app.

### [Cursor](https://cursor.com)

**Cursor** is a code editor built around AI: chat and inline edits are first-class, and the product is aimed at working *in* the repo with the model. The implementation lives in `web-calculator-cursor/index.html`. In this project it also produced the main comparison `index.html`.

### [Visual Studio Code](https://code.visualstudio.com) (VS Code)

**VS Code** is Microsoft’s extensible editor. AI features typically come through extensions (for example **GitHub Copilot** and Copilot Chat), so the experience depends on which extensions and models you use. The VS Code–assisted build is in `web-calculator-vscode/index.html`.

### [Claude](https://www.anthropic.com/claude) (Anthropic)

**Claude** is Anthropic’s family of large language models, often used in a **chat** or app context rather than only inside an IDE. The calculator produced with Claude is in `web-calculator-claude/calculator.html` (note the different filename from the other folders).

### [WebStorm](https://www.jetbrains.com/webstorm/)

**WebStorm** is JetBrains’ **IDE for JavaScript and web** (refactoring, navigation, and deep framework support). Like other JetBrains products, it can be paired with **JetBrains AI Assistant** or similar features for code generation. The WebStorm-oriented build is in `web-calculator-webstorm/CalculatorApp.html`.

## How to view

Open the project root `index.html` in a browser (double-click or use a static file server) to see all four calculators in one view. You can also open any of the per-tool HTML files directly for a single full-page app.

## Methodology (as stated on the comparison page)

- One **identical prompt** for all four.
- Each result is the **first** generated version, with **no** later polish pass.

That keeps the comparison focused on *initial* output: structure, UI choices, and code style from each environment.
