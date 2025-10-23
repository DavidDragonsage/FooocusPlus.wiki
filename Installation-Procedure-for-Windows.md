<img width="890" height="659" alt="FooocusPlus1 0 0-Default Startup" src="https://github.com/user-attachments/assets/c76def90-b933-475f-b717-e37c7516b12f" />

# Installing FooocusPlus

For Linux users, please use the [Installation Script for Linux](https://github.com/DavidDragonsage/FooocusPlus/wiki/Installation-Script-for-Linux) in the FooocusPlus Wiki.

If you were using a pre-release or Beta version of FooocusPlus, please be sure to delete or at least rename it first, it is not compatible with the release version. Ideally FooocusPlus should be installed in the root of a high speed internal drive such an NVMe solid state drive (SSD). However it will work fine on standard SATA hard drive, just a bit more slowly. 

## First, Download the Following Archives

- The _latest_ version of [7-Zip](https://7-zip.org/). The installation may fail if the version is not current.
- The [FooocusPlus](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/FooocusPlus.7z) program archive. For East Asian users, try the [FooocusPlus mirror](https://hf-mirror.com/DavidDragonsage/FooocusPlus/resolve/main/FooocusPlus.7z)
- If you are using Windows, the [Python library](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/python_embedded.7z) files. Or in [East Asia](https://hf-mirror.com/DavidDragonsage/FooocusPlus/resolve/main/python_embedded.7z)(https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/python_embedded.7z)
- The FooocusPlus [Support Pack](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/SupportPack.7z). Or in [East Asia](https://hf-mirror.com/DavidDragonsage/FooocusPlus/resolve/main/SupportPack.7z). The Support Pack is optional but will save you a lot of time later.
- The FooocusPlus [Tiny Pack](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/TinyPack.7z). Or in [East Asia](https://hf-mirror.com/DavidDragonsage/FooocusPlus/resolve/main/TinyPack.7z). The Tiny Pack is designed for those with graphics cards that have less than 6GB of video RAM (VRAM). The Tiny Pack is completely optional. If not installed now, its files will be downloaded later if needed by a preset.
- The FooocusPlus [Schnell Pack](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/SchnellPack.7z). Or in [East Asia](https://hf-mirror.com/DavidDragonsage/FooocusPlus/resolve/main/SchnellPack.7z). Another completely optional pack, it contains four basic Flux1 Schnell models. Schnell models provide high speed - 4 sampling steps per image generation - with reasonably good quality.

## The Procedure

1. After your downloads are complete, first install 7-Zip.

2. Next, extract the _program archive_ to create a FooocusPlus folder in the root of the drive, E:\ for example. The FooocusPlus folder will contain the FooocusPlusAI folder, the UserDir folder and two batch files, as shown below.

<img width="890" height="285" alt="FooocusPlus Folder Structure" src="https://github.com/user-attachments/assets/ed38919d-0d3e-43b0-89bb-d9240969c531" />

3. Next, extract the _python_embedded_ library archive into the FooocusPlus folder.

4. Next, extract the _Support Pack_ to the FooocusPlus folder. These files will be added to the UserDir\models subfolder, as shown below.

<img width="890" height="677" alt="Extracting the Support Pack" src="https://github.com/user-attachments/assets/1f3e7a5b-7d3c-4b06-a011-dc48b56889bd" />

5. If you decided to download the _Tiny Pack_ or _Schnell Pack_, extract them to the FooocusPlus folder. Their contents will be added to the UserDir\models subfolder.

6. Now double-click on the _run_FooocusPlus.bat_ file to load FooocusPlus for the first time. It will download some additional components automatically on the first run.

## Language and Preset Startup Files

Language and optional preset startup files are available in the FooocusPlus\UserDir\batch_startups folder. Please copy whatever you need to the FooocusPlus folder before using them.

The last attachment shows the installation of the customized Torch files the first time that _run_FooocusPlus.bat_ is executed. There will be a delay of at least a minute between the "Installing collected packages: torch, torchvision, torchaudio" and the "Successfully installed" console messages.

<img width="890" height="528" alt="Installing Torch" src="https://github.com/user-attachments/assets/f92a8fb0-fcb2-41b3-8b83-303e4eb0aee1" />
