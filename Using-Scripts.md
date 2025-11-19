Scripts are small files designed to perform specific functions in the project. They are located in the `src/Scripts` directory. Below, you will find details about all the scripts available in the project.

## Scripts

### Publish All

#### Location

- [publish.ps1](https://github.com/Starciad/StardustSandbox/blob/main/src/Scripts/publish.ps1 "publish.ps1").

#### Requirements

Before using this script, ensure that the following prerequisites are met:

- Have the **.NET 8 SDK** installed on your machine;

#### Usage

Run the script with the following command in **PowerShell**:

```bash
./publish_all.ps1
```

#### Description

The **`publish.ps1`** script is designed to automate the process of publishing the game's source code to multiple supported platforms. Its main features include:

1. Compiling the project using the **dotnet CLI** for all supported platforms;
2. Publishing the project's required **assets** in a systematic and organized manner.

The script's execution time may vary depending on factors such as the project's complexity and the resources available on your machine.
