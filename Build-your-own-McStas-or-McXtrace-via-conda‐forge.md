## Linux / macOS
### Preparation
1. Get yourself a conda-environment, we recommend `micromamba`: <br>`"${SHELL}" <(curl -L micro.mamba.pm/install.sh)`
2. Clone the McCode repo (or your personal fork of it): <br>`git clone https://github.com/mccode-dev/McCode/`
### Bootstrap conda development environment
3. Use the in-repo python script to create a YaML file including build- and runtime-dependencies: <br>`python ./devel/bin/mccode-create-conda-yml -n mcstas-dev > mcstas-dev.yml`<br>(Defaults are for `McStas`, use --help for `McXtrace` settings)
4. Create the environment: <br>`micromamba create -f mcstas-dev.yml` (For some conda variants you may need `conda env create...`)
5. Activate the environment: <br>`micromamba activate mcstas-dev`
### Build McStas
6. Use the in-repo python script to build `McStas` from your current checkout: <br>`python ./devel/bin/mccode-build-conda`<br>(Defaults are for `McStas`, use --help for `McXtrace` settings)

## Windows 10 and later
### Preparation
1. Use the McCode MSVC injector script [install_msvc_for_conda.bat](https://github.com/mccode-dev/McCode/blob/main/INSTALL-McStas/Windows/install_msvc_for_conda.bat) for setting up Visual Studio. (If installing fails, you may try manually using [this local guide](MSVC_manual_install))
2. Enable "Developer Mode" in Windows: <br><img width="750" alt="Developer-mode" src="https://github.com/user-attachments/assets/df1cecf5-be04-4c12-bda2-4d531be9a58a" />
3. Start `cmd.exe` and get a `conda` system (we recommend using micromamba):<br>`curl -L -o micromamba.exe https://github.com/mamba-org/micromamba-releases/releases/latest/download/micromamba-win-64`
4. Set up to initialise cmd.exe for micromamba:<br>`micromamba.exe shell init --shell cmd.exe`<br>(If prompted, our recommendation is to enable long path support)
5. Activate the base environment and install `git` and `python`:<br>`micromamba activate base` followed by `micromamba install git python`
### Bootstrap conda development environment
6. Clone the McCode repo (or your personal fork of it), allowing symlink-creation in the process: <br>`git clone -c core.symlinks=true https://github.com/mccode-dev/McCode`
7. Change directory to the git clone `cd McCode`
8. Use the in-repo python script to create a YaML file including build- and runtime-dependencies: <br>`python .\devel\bin\mccode-create-conda-yml -n mcstas-dev > mcstas-dev.yml`<br>(Defaults are for `McStas`, use --help for `McXtrace` settings)
9. Create and activate the environment:<br>`micromamba create -f mcstas-dev.yml` followed by `micromamba activate mcstas-dev` (For some conda variants you may need `conda env create...`)
### Build McStas
10. Use the in-repo python script to build `McStas` from your current checkout: <br>`python .\devel\bin\mccode-build-conda`<br>(Defaults are for `McStas`, use --help for `McXtrace` settings)

