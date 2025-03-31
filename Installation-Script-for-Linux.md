# Installation Script for Linux

To install the beta version of FooocusPlus on Linux:

1. Save the script below (installer.sh) to the empty folder where you wish to install FooocusPlus
2. Make it executable as follows: `chmod +x installer.sh`
3. Run installer.sh to install FooocusPlus to that location
4. Wait while FooocusPlus is installed and the Starter Pack models are downloaded

The script has been tested on Ubuntu 22.04 with an NVIDIA video card.

> NOTE: The script is currently being tested and will become active when version 0.9.8 is released.

```bash
#!/bin/bash
branch="main"
venv="python_embedded"
code="core_dev"
data="UserDir"
entry="run_fooocus_plus.sh"

clear
echo "================================================="
echo
echo "            FooocusPlus Installer for Linux"
echo "            Branch: $branch"
echo "            Platform: CUDA 12.1
echo
echo "================================================="
echo
git clone https://github.com/DavidDragonsage/FooocusPlus.git -b $branch $code
python -m venv $venv
source $venv/bin/activate
pip install -U pip 'setuptools<70' wheel packaging
pip install -r $code/pip_modules.txt --extra-index-url https://download.pytorch.org/whl/cu121
pip install -r $code/requirements_versions.txt 
pip install -r $code/requirements_patch.txt
if [[ ! -e $data ]]; then
    pip install py7zr huggingface-hub
    mkdir -p $data
    huggingface-cli download --local-dir $data DavidDragonsage/FooocusPlus StarterPack.7z
    py7zr x $data/StarterPack.7z $data
fi
deactivate
cat <<EOF > $entry
!#/bin/bash
source $venv/bin/activate
cd $code
python entry_with_update.py
EOF
chmod +x $entry
echo
echo "Running FooocusPlus for the first time..."
./$entry
```