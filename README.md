# Python Series | Python Tutorial in Hinglish

Welcome! Is repository mein YouTube Python tutorial ke saath use hone wala lesson-wise code milega. Har lesson ka code `Basics of python/` jaise topic folders mein rakha jayega.

> **Abhi available code:** [Basics of python/hello.py](Basics%20of%20python/hello.py) — aapka pehla `Hello, World!` program.

## Contents

- [Python install karein](#1-python-install-karein)
- [Visual Studio Code install karein](#2-visual-studio-code-install-karein)
- [uv install karein](#3-uv-install-karein)
- [Project setup aur virtual environment](#4-project-setup-aur-virtual-environment)
- [VS Code mein Python interpreter select karein](#5-vs-code-mein-python-interpreter-select-karein)
- [Pehla program run karein](#6-pehla-program-run-karein)
- [Useful commands](#7-useful-commands)
- [Course roadmap](#course-roadmap)

## 1. Python install karein

Python 3 install karne ke liye apne operating system ke hisaab se official download page kholein:

**[python.org/downloads](https://www.python.org/downloads/)**

### Windows

1. Python 3 installer download karke run karein.
2. Installer mein **Add python.exe to PATH** option select karein, phir **Install Now** par click karein.
3. Installation ke baad naya PowerShell ya Command Prompt khol kar check karein:

```powershell
python --version
```

Agar `python` command available na ho, Windows Python Launcher check karein:

```powershell
py --version
```

### macOS

Python 3 installer ko python.org se install karein. Terminal mein verify karein:

```bash
python3 --version
```

### Linux

Apne Linux distribution ke package manager se Python 3 install karein. Ubuntu/Debian par, example:

```bash
sudo apt update
sudo apt install python3
python3 --version
```

## 2. Visual Studio Code install karein

**[code.visualstudio.com](https://code.visualstudio.com/)** se VS Code download karke install karein. VS Code mein **Extensions** (`Ctrl+Shift+X`) kholein, phir Microsoft ki **Python** extension install karein. Ye extension interpreter selection aur Python editing/debugging features deti hai.

## 3. uv install karein

`uv` Python packages aur virtual environments manage karne ka tool hai. Install instructions ki official detail: **[docs.astral.sh/uv](https://docs.astral.sh/uv/)**.

### Windows PowerShell

```powershell
irm https://astral.sh/uv/install.ps1 | iex
```

### macOS / Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Installer ke baad naya terminal kholein aur verify karein:

```bash
uv --version
```

## 4. Project setup aur virtual environment

### Repository ko VS Code mein kholein

Repository ke root folder mein terminal kholein. VS Code mein **File > Open Folder...** se repository folder select kiya ja sakta hai; built-in terminal `Ctrl+\`` se khulta hai.

### (Optional) uv se Python install karein

Agar Python install nahi hai ya uv-managed Python use karna hai, ek version install karein:

```bash
uv python install 3.13
```

### Virtual environment banayein

Repository ke root folder mein chalayein:

```bash
uv venv
```

Ya Python 3.13 ko specifically use karne ke liye:

```bash
uv venv --python 3.13
```

Isse `.venv` naam ka environment banega. Is project mein `.venv` Git se ignore hota hai; ise repository mein commit nahi karna hota.

### Virtual environment activate karein

Apne terminal ke mutabiq **ek** command chalayein:

| Terminal | Activation command |
| --- | --- |
| Windows PowerShell | `.\.venv\Scripts\Activate.ps1` |
| Windows Command Prompt | `.venv\Scripts\activate.bat` |
| Windows Git Bash | `source .venv/Scripts/activate` |
| macOS / Linux (bash/zsh) | `source .venv/bin/activate` |

Activate hone par terminal prompt mein aam taur par `(.venv)` dikhega. Agar PowerShell script execution policy ki wajah se activate na ho, policy ko machine-wide badalne ki zaroorat nahi: neeche diye gaye commands mein `.venv` ke Python executable ka direct path use karein. Policy ke baare mein [Microsoft ki documentation](https://learn.microsoft.com/powershell/module/microsoft.powershell.security/set-executionpolicy) dekhein.

Kaam khatam hone par environment se bahar aane ke liye:

```bash
deactivate
```

## 5. VS Code mein Python interpreter select karein

1. VS Code mein repository folder kholein.
2. `Ctrl+Shift+P` dabakar **Python: Select Interpreter** search karein.
3. Workspace ke `.venv` interpreter ko select karein. Aam taur par path `.venv` ke andar hoga.
4. Agar list mein na aaye, **Enter interpreter path** choose karke `.venv` ke Python executable ko select karein:
   - Windows: `.venv\Scripts\python.exe`
   - macOS / Linux: `.venv/bin/python`

## 6. Pehla program run karein

Repository mein pehle se maujood file hai: [Basics of python/hello.py](Basics%20of%20python/hello.py).

Environment activate karne ke baad repository root se:

```bash
python "Basics of python/hello.py"
```

Ya activation ke bina virtual environment ka Python executable seedha run karein:

```powershell
# Windows PowerShell / Command Prompt
.\.venv\Scripts\python.exe "Basics of python/hello.py"
```

```bash
# macOS / Linux
./.venv/bin/python "Basics of python/hello.py"
```

Expected output:

```text
hello world!
```

## 7. Useful commands

### Virtual environment ke andar package install karein

Environment activate karke:

```bash
uv pip install requests
```

Activation ke bina environment ka Python path `uv` ko dein:

```powershell
# Windows PowerShell / Command Prompt
uv pip install --python .venv\Scripts\python.exe requests
```

```bash
# macOS / Linux
uv pip install --python .venv/bin/python requests
```

Installed packages dekhne ke liye:

```powershell
# Windows PowerShell / Command Prompt
uv pip list --python .venv\Scripts\python.exe
```

```bash
# macOS / Linux
uv pip list --python .venv/bin/python
```

### Python file run karein

Activate kiye hue environment ke saath:

```bash
python "Basics of python/hello.py"
```

Activation ke bina:

```powershell
# Windows PowerShell / Command Prompt
.\.venv\Scripts\python.exe "Basics of python/hello.py"
```

```bash
# macOS / Linux
./.venv/bin/python "Basics of python/hello.py"
```

## Course roadmap

Is series mein code aur lessons dheere-dheere add honge:

1. Python setup, VS Code aur `Hello, World!`
2. Variables aur data types
3. Input/output aur type conversion
4. Operators
5. Conditions (`if`, `elif`, `else`)
6. Loops (`for`, `while`)
7. Strings aur collections (list, tuple, set, dictionary)
8. Functions
9. Modules, packages aur exceptions
10. Files aur chhote practice projects

Har lesson ka runnable code repository ke relevant topic folder mein add kiya jayega.

## Contributing / practice

Code ko apne computer par try karein, examples modify karein, aur har topic ke baad khud ek chhota program likhein. Naye lesson files ko topic ke folder mein rakhein aur unhe README ke **Course roadmap** ya code index mein link karein.
