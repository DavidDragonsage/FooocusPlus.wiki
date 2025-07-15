
![FooocusPlus1 0 0-Default Startup](https://github.com/user-attachments/assets/594bd869-06a6-46c4-818b-3bc65838add5)

# Installing FooocusPlus

For Linux users, please use the [Installation Script for Linux](https://github.com/DavidDragonsage/FooocusPlus/wiki/Installation-Script-for-Linux) in the FooocusPlus Wiki.

If you were using a pre-release or Beta version of FooocusPlus, please be sure to delete or at least rename it first, it is not compatible with the release version. Ideally FooocusPlus should be installed in the root of a high speed internal drive such an NVMe solid state drive (SSD). However it will work fine on standard SATA hard drive, just a bit more slowly. 

## First, Download the Following Archives

- The _latest_ version of [7-Zip](https://7-zip.org/). The installation may fail if the version is not current.
- The [FooocusPlus](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/FooocusPlus.7z) program archive.
- If you are using Windows, the [Python library](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/python_embedded.7z) files.
- The FooocusPlus [Support Pack](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/SupportPack.7z). The Support Pack is optional but will save you a lot of time later.
- The FooocusPlus [Tiny Pack](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/TinyPack.7z). The Tiny Pack is designed for those with graphics cards that have less than 6GB of video RAM (VRAM). The Tiny Pack is completely optional. If not installed now, its files will be downloaded later if needed by a preset.
- The FooocusPlus [Schnell Pack](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/SchnellPack.7z). Another completely optional pack, it contains four basic Flux1 Schnell models. Schnell models provide high speed - 4 sampling steps per image generation - with reasonably good quality.

## The Procedure

1. After your downloads are complete, first install 7-Zip.

2. Next, extract the _program archive_ to create a FooocusPlus folder in the root of the drive, E:\ for example. The FooocusPlus folder will contain the FooocusPlusAI folder, the UserDir folder and two batch files, as shown below.

![FooocusPlus Folder Structure](https://github.com/user-attachments/assets/11806178-37d8-4f18-8918-9a624342d49d)

3. Next, extract the _python_embedded_ library archive into the FooocusPlus folder.

4. Next, extract the _Support Pack_ to the FooocusPlus folder. These files will be added to the UserDir\models subfolder, as shown below.

![Extracting the Support Pack](https://github.com/user-attachments/assets/e13ff5b4-4702-4ae9-a0c3-363a2b43760c)

5. If you decided to download the _Tiny Pack_ or _Schnell Pack_, extract them to the FooocusPlus folder. Their contents will be added to the UserDir\models subfolder.

6. Now double-click on the _run_FooocusPlus.bat_ file to load FooocusPlus for the first time. It will download some additional components automatically on the first run.

## Language and Preset Startup Files

Language and optional preset startup files are available in the FooocusPlus\UserDir\batch_startups folder. Please copy whatever you need to the FooocusPlus folder before using them.

The last attachment shows the installation of the customized Torch files the first time that _run_FooocusPlus.bat_ is executed. There will be a delay of at least a minute between the "Installing collected packages: torch, torchvision, torchaudio" and the "Successfully installed" console messages.

![Successful Install Torch 2 7 1cu128](https://github.com/user-attachments/assets/766d9c4b-89ad-478f-b993-784d073b5e29)

