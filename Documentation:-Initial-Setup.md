## Installation: Download
* Go to [Release Page](https://github.com/lucoiso/UEProject_Elementus/releases) and download the **ProjectElementus.zip** from the latest released version, unzip in any folder and open the **ProjectElementus.uproject**.

## Installation: Clone
* Type ```git clone https://github.com/lucoiso/UEProject_Elementus.git``` in the CMD *(git bash)* to clone the repository in the current path *(type ```cd PATHNAME``` replacing PATHNAME with the destiny folder to change path)* and open the **ProjectElementus.uproject** when the clone process completes.

## Dependencies

* [AMD FidelityFX Super Resolution 1.0 - UE5 Adapted ver.](https://github.com/lucoiso/UEFSR/releases/tag/v1.0.1)
* [Modular Game Features - Extra Actions](https://unrealengine.com/marketplace/en-US/product/modular-game-features-extra-actions)
* [Elementus Inventory](https://github.com/lucoiso/UEElementusInventory)
* [EOS SDK Handler](https://github.com/lucoiso/UEEOSSDKHandler)
* [Git Large File Storage](https://git-lfs.github.com/) _(Only if you're cloning this repository)_

## If you're cloning this repository

All [dependencies](#dependencies) are included as Git Submodules. They will be installed automatically on clone.

> To check if the dependencies are installed, run the following command:
> ```
> git submodule status
> ```

> To update the dependencies, run the following command:
> ```
> git submodule update --init --recursive
> ```