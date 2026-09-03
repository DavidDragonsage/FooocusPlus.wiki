<img width="890" height="659" alt="FooocusPlus1 0 0-Default Startup" src="https://github.com/user-attachments/assets/c76def90-b933-475f-b717-e37c7516b12f" />

# Installing FooocusPlus

For Linux users, please use the [Installation Script for Linux](https://github.com/DavidDragonsage/FooocusPlus/wiki/Installation-Script-for-Linux) in the FooocusPlus Wiki.

If you were using a pre-release or Beta version of FooocusPlus, please be sure to delete or at least rename it first, it is not compatible with the release version. Ideally FooocusPlus should be installed in the root of a high speed internal drive such an NVMe solid state drive (SSD). However it will work fine on standard SATA hard drive, just a bit more slowly. 

## First, Download the Following Archives

- The _latest_ version of [7-Zip](https://7-zip.org/). The installation may fail if the version is not current.
- The startup batch files and [Python library](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/python_embedded.7z) files required for Windows. Or in [East Asia](https://hf-mirror.com/DavidDragonsage/FooocusPlus/resolve/main/python_embedded.7z).
- The [FooocusPlusAI](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/FooocusPlusAI.7z) program archive. For East Asian users, try the [FooocusPlusAI mirror](https://hf-mirror.com/DavidDragonsage/FooocusPlus/resolve/main/FooocusPlusAI.7z).
- The _optional_ FooocusPlus [Support Pack](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/SupportPack.7z). Or in [East Asia](https://hf-mirror.com/DavidDragonsage/FooocusPlus/resolve/main/SupportPack.7z). You may prefer not to install this pack (personally I wouldn't) and simply rely on the download-on-demand feature of FooocusPlus to install only the files you actually choose to use. If you are using a legacy graphics system (GPU) that probably does not support Comfy, I would definitely suggest not installing this archive because it contains Comfy files you will not be able to use.
- The FooocusPlus [Tiny Pack](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/TinyPack.7z). Or in [East Asia](https://hf-mirror.com/DavidDragonsage/FooocusPlus/resolve/main/TinyPack.7z). The Tiny Pack is designed for those with graphics cards that have less than 6GB of video RAM (VRAM). The Tiny Pack is completely optional. If not installed now, its files will be downloaded later if needed by a preset.


## The Procedure

1. After your downloads are complete, first install 7-Zip.

2. Next, extract the _python_embedded_ library archive to create the FooocusPlus folder with its contents python_embedded and the two startup batch files. For convenience, extract this archive to the root of the drive, E:\ for example.

3. Next, extract the FooocusPlusAI _program archive_ into the FooocusPlus folder, as shown below.

<img width="890" height="245" alt="FooocusPlus Folder Structure" src="https://github.com/user-attachments/assets/6f87ff2e-22f8-4f50-8858-d1b8f0620123" />

4. If you choose to use _Support Pack_ also extract it to the FooocusPlus folder, as shown below.

<img width="890" height="650" alt="Extracting the Support Pack" src="https://github.com/user-attachments/assets/3df05753-37b5-4eb4-bf43-899cfb7b8a2b" />

5. If you decided to download the _Tiny Pack_, also extract it to the FooocusPlus folder. Its contents will be added to the UserDir\models subfolder.

6. Now double-click on the _run_FooocusPlus.bat_ file to load FooocusPlus for the first time. It will download some additional components automatically on the first run.


## Language & Preset Startup Files

Language and optional preset startup files are available in the FooocusPlus\UserDir\batch_startups folder. __Please copy whatever you need to the FooocusPlus folder before using them.__

The last attachment shows the installation of the customized Torch files the first time that _run_FooocusPlus.bat_ is executed. There will be a delay of at least a minute between the "Installing collected packages: torch, torchvision, torchaudio" and the "Successfully installed" console messages.

<img width="890" height="528" alt="Installing Torch" src="https://github.com/user-attachments/assets/f92a8fb0-fcb2-41b3-8b83-303e4eb0aee1" />
