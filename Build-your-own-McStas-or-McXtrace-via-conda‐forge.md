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
1. Get Visual Studio (e.g. the Community edition) via the Windows store <br><img width="750" alt="Windows-store-get-VS" src="https://github.com/user-attachments/assets/ecd13ec7-8283-46f7-8f57-6dfdf544b124" /><br>and run the "Visual Studio Installer".
2. Within the installer, select and install "Desktop development with C++" and select `C++/CLI support`, `MSVC v142 - VS 2019` and later build tools for x64/x86 <br><img width="750" alt="MSVC-selection" src="https://github.com/user-attachments/assets/66a35f85-555a-4e70-8f19-7718ff3653ca" />
3. Enable "Developer Mode" in Windows: <br><img width="750" alt="Developer-mode" src="https://github.com/user-attachments/assets/df1cecf5-be04-4c12-bda2-4d531be9a58a" />
4. Start `cmd.exe` and get a `conda` system (we recommend using micromamba):<br>`curl -L -o micromamba.exe https://github.com/mamba-org/micromamba-releases/releases/latest/download/micromamba-win-64`
5. Set up to initialise cmd.exe for micromamba:<br>`micromamba.exe shell init --shell cmd.exe`<br>(If prompted, our recommendation is to enable long path support)
6. Activate the base environment and install `git` and `python`:<br>`micromamba activate base` followed by `micromamba install git python`
### Bootstrap conda development environment
7. Clone the McCode repo (or your personal fork of it), allowing symlink-creation in the process: <br>`git clone -c core.symlinks=true https://github.com/mccode-dev/McCode`
8. Change directory to the git clone `cd McCode`
9. Use the in-repo python script to create a YaML file including build- and runtime-dependencies: <br>`python .\devel\bin\mccode-create-conda-yml -n mcstas-dev > mcstas-dev.yml`<br>(Defaults are for `McStas`, use --help for `McXtrace` settings)
10. Create and activate the environment:<br>`micromamba create -f mcstas-dev.yml` followed by `micromamba activate mcstas-dev` (For some conda variants you may need `conda env create...`)
### Build McStas
11. Use the in-repo python script to build `McStas` from your current checkout: <br>`python .\devel\bin\mccode-build-conda`<br>(Defaults are for `McStas`, use --help for `McXtrace` settings)

