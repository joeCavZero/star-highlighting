<div align="center">
  <img src="docs/images/star-logo.png" width="300" />
</div>

<h1 align="center">Star Highlighting</h1>

Syntax highlighting extension for the **Star Assembly Language**, a 16-bit educational virtual machine and assembler.

This extension provides accurate and semantic syntax highlighting for **Star ASM**, covering instructions, pseudo-instructions, directives, processors, registers, labels, numbers, strings, and comments.

---

## Features

This extension highlights:

- **Native instructions** (`add`, `sub`, `mcall`, `j`, etc.)
- **Pseudo-instructions** (`li`, `la`, `move`, `inc`, `dec`, `beqa`, etc.)
- **Processors / preprocessors**
  - `@include`
  - `@define`
  - `@once`
- **Directives**
  - Sections: `.data`, `.instr`
  - Data directives: `.byte`, `.word`, `.space`, `.string`, `.stringz`, `.checkpoint`
- **Registers**
  - `$zero`, `$a`, `$b`, `$aux1`, `$ra`, `$sp`, etc.
- **Macro parameters** (`%a`, `%b`, …)
- **Labels** (`label:`)
- **Numeric literals**
  - Decimal (`42`)
  - Hexadecimal (`0x2A`)
  - Binary (`0b101010`)
- **Strings** with escape support
- **Comments** using `#`

The grammar follows the official Star language documentation and mirrors how the assembler processes code internally.

---

## Installation

### From VS Code Marketplace
*(when published)*

1. Open VS Code
2. Go to **Extensions**
3. Search for **Star Assembly**
4. Install and reload

### Manual installation
1. Clone or download this repository
2. Copy it into your VS Code extensions folder:
   - Linux/macOS:
     ```
     ~/.vscode/extensions/
     ```
   - Windows:
     ```
     %USERPROFILE%\.vscode\extensions\
     ```
3. Reload VS Code