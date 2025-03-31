# # # Installation Script for Linux

To install FooocusPlus on a Linux platform:

1. Save this script (installer.sh) to the empty folder where you wish to install FooocusPlus
2. Make it executable as follows: chmod +x installer.sh
3. Run installer.sh to install FooocusPlus to that location

> #!/bin/bash
> branch="main"
> venv="python_embedded"
> code="core_dev"
> entry="run_fooocus_plus.sh"

> clear
> echo "================================================="
> echo
> echo "            FooocusPlus Installer for Linux"
> echo "            Branch: $branch"
> echo "            Platform: CUDA 12.1
> echo
> echo "================================================="
> echo
> git clone https://github.com/DavidDragonsage/FooocusPlus.git -b $branch $code
> python -m venv $venv
> source $venv/bin/activate
> pip install -U pip 'setuptools<70' wheel packaging
> pip install -r $code/pip_modules.txt --extra-index-url https://download.pytorch.org/whl/cu121
> pip install -r $code/requirements_versions.txt 
> pip install -r $code/requirements_patch.txt
> deactivate
> cat <<EOF > $entry
> !#/bin/bash
> source $venv/bin/activate
> cd $code
> python entry_with_update.py
> EOF
> chmod +x $entry
> echo
> echo "Running FooocusPlus for the first time..."
> ./$entry
