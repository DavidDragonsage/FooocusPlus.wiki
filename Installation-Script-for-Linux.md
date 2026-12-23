<img width="890" height="498" alt="Installation Script for Linux 2026-09-04" src="https://github.com/user-attachments/assets/0eb810ea-e438-4c1e-b294-b73c9297ea72" />

# To install FooocusPlus on Linux

1. Ensure `git` and `curl` are installed on your system. On Ubuntu, Linux Mint, or Debian, you can install them if needed with:
   `sudo apt update && sudo apt install -y git curl`
2. Save the script below (`installer.sh`) to the empty folder where you wish to install FooocusPlus
3. Make it executable as follows: `chmod +x installer.sh`
4. Run `./installer.sh` to install FooocusPlus to that location
5. Please wait while FooocusPlus is installed and configured for your hardware

Generative models and related components are downloaded on demand, when required by a Generative cycle or other creative operation.

> **NOTE:** This script has been tested on Ubuntu 22.04 LTS and Linux Mint 22.3. If `python3.10` (`python3.10-venv`) is already available on your system, the installer uses it directly. On newer Ubuntu/Mint releases and other Linux distributions where Python 3.10 is not included, the script automatically uses [uv](https://docs.astral.sh/uv/) to download a standalone Python 3.10.11 environment—no Deadsnakes PPA is required.


`#!/bin/bash`
`set -e`

`branch="main"`
`venv="python_embedded"`
`code="core"`
`entry="run_fooocus_plus.sh"`

`clear`
`echo "======================================================"`
`echo`
`echo "            FooocusPlus Installer for Linux"`
`echo "            Installer Version: 1.5"`
`echo`
`echo "======================================================"`
`echo`

`if [ ! -d "$code" ]; then`
    `git clone https://github.com/DavidDragonsage/FooocusPlus.git -b "$branch" "$code"`
`fi`

`# Create Python 3.10 virtual environment:`
`# 1. Use system python3.10-venv if available (e.g. Ubuntu 22.04 or Deadsnakes)`
`# 2. Otherwise fall back to uv to install standalone Python 3.10.11`
`venv_created=false`
`if command -v python3.10 >/dev/null 2>&1; then`
    `if python3.10 -m venv "$venv" 2>/dev/null; then`
        `venv_created=true`
    `else`
        `rm -rf "$venv"`
    `fi`
`fi`

`if [ "$venv_created" = false ]; then`
    `echo "System python3.10-venv not found. Using uv to install Python 3.10.11..."`
    `if ! command -v uv >/dev/null 2>&1; then`
        `curl -LsSf https://astral.sh/uv/install.sh | sh`
        `export PATH="$HOME/.local/bin:$PATH"`
    `fi`
    `if ! uv python find 3.10.11 >/dev/null 2>&1; then`
        `uv python install 3.10.11`
    `fi`
    `"$(uv python find 3.10.11)" -m venv "$venv"`
`fi`

`source "$venv/bin/activate"`
`pip install -U pip 'setuptools<70' wheel packaging`
`pip install pygit2 torchruntime requests cmake`
`pip install -r "$code/requirements_linux.txt"`
`pip install -r "$code/requirements_versions.txt"`
`deactivate`

`cat <<EOF > "$entry"`
`#!/bin/bash`
`source "$venv/bin/activate"`
`cd "$code"`
`python entry_with_update.py`
`EOF`
`chmod +x "$entry"`

`echo`
`echo "Running FooocusPlus for the first time..."`
`./"$entry"```