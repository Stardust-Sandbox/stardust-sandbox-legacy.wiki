## Introduction

Compiling for Linux is a straightforward process that requires just a few steps. If you have already followed the instructions in [Compiling the Game](Compiling-the-Game) and [Development Setup](Development-Setup), you are ready to proceed.

## Preparation

First, select a stable release version. This is important because the `main` branch might contain changes that are incompatible with external assets required for the game. These assets are only available in official release versions.

Visit the [Releases](https://github.com/Starciad/StardustSandbox/releases/) page on the game's repository to choose a version. Download the source code and its corresponding assets. Once downloaded, extract the files to a directory of your choice.

Next, move the `assets` subdirectory (found in `StardustSandbox.v*.assets/`) to the following path:

```
{your chosen directory}/StardustSandbox/src/SS.ContentBundle/
```

This ensures the assets are correctly integrated into the project.

## Compiling

With everything prepared, you can start the compilation process using the terminal. Follow the steps below:

### Compiling via Terminal

After extracting the source code, navigate to the `src` directory. Locate the solution file you want to use. The solution files follow the naming pattern:

```bash
StardustSandbox.{platform}.sln
```

The `{platform}` suffix indicates the technology used by the project. For more information, refer to the [Game Platforms](Game-Platforms) article.

Open a Bash terminal in the directory and execute the following command to compile the project:

```bash
dotnet build "StardustSandbox.{platform}.sln"
```

To optimize and publish the game, use:

```bash
dotnet publish "StardustSandbox.{platform}.sln"
```

> Replace `{platform}` with the desired platform, such as `DesktopGL`.

The process will download the necessary libraries and build all project components. This might take a while, so please wait.

If everything completes without errors, the game will be successfully compiled.

## Running and Debugging

After compiling the project, the executable file will be available at:

```
StardustSandbox/src/SS.Game/bin/Debug/net6.0/StardustSandbox
```

or

```
StardustSandbox/src/SS.Game/bin/Release/net6.0/StardustSandbox
```

You can run the game using the following command:

```bash
./StardustSandbox
```

Before running the game, you need to grant execution permissions. Use the command below in the terminal:

```bash
chmod +rwx ./StardustSandbox
```

With this, you can test, experiment, or simply enjoy the game. If you want to contribute to the project, check out the [Contributing to the Project](Contributing-to-the-Project) article.
