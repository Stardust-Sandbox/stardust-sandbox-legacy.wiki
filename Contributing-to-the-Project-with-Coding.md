## Introduction

This section covers contributions involving coding for the project.

## Version Tag Selection

When contributing to this project, it is essential to base your work on a specific version tag instead of using the `main` branch. This approach ensures stability and compatibility with the necessary assets. Here's how to proceed:

### Selecting a Version Tag

Contributors should always download a specific version of the project from the [Releases](https://github.com/Starciad/StardustSandbox/releases/) section of the GitHub repository. Each release includes:

- A snapshot of the source code for that version.
- The corresponding assets required for building and running the game.

By working with a release tag, you can ensure your contributions are based on a tested and stable version of the project.

### Why Not Use the `main` Branch?

While the `main` branch contains the latest updates, it is not recommended for contributions because:

- **Instability**: The `main` branch may contain experimental or incomplete features.
- **Missing Assets**: Assets required for the game are only included with official releases and not guaranteed to match the code in `main`.

If you attempt to work with the `main` branch, be prepared to encounter potential inconsistencies and missing resources. Using a release tag eliminates these risks and ensures a smoother development process.

### Staying Updated and Engaged

To contribute effectively and stay informed about the project's progress, you should:

1. **Review Open Issues**: Visit the [Issues](https://github.com/Starciad/StardustSandbox/issues) section to see the current tasks, bugs, and feature requests. This will help you identify areas where your contributions are most needed.
   
2. **Check the Planning Board**: The [Planning Board](https://github.com/Starciad/StardustSandbox/projects) provides an overview of ongoing work, priorities, and project milestones. Use it to understand the project's direction and align your contributions accordingly.

By adhering to this workflow and actively engaging with the project, you can ensure your contributions are meaningful, relevant, and aligned with the project's goals.

## Versioning

We follow [Semantic Versioning (SemVer)](https://semver.org/). Prioritize PRs that involve `patch` or `minor` changes. Major changes should be discussed beforehand to be scheduled for the next major release. Mark any removal of public properties or methods as `Obsolete` in the latest release branch.

## Code Style

You can find relevant information about the coding style used in the project by checking the [CODE_STYLE](Contributing-Code-Style) page available on the wiki.

## Good Practices

It is essential for you as a developer to write efficient and functional code that adheres to the project's standards. For that reason, a dedicated document has been created with detailed information about restrictions and resource usage in the project. See [GOOD_PRACTICES](Contributing-Good-Practices) for more details.