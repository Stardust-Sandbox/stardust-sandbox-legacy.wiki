This document outlines the platforms currently supported by Stardust Sandbox and provides additional details for each.

### Supported Platforms

#### DesktopGL

**Supported Systems**: Windows, macOS, Linux (64-bit only)

DesktopGL leverages SDL for windowing, OpenGL for graphics, and OpenAL-Soft for audio. It offers a versatile solution for building and running the game on multiple platforms from a single codebase.

---

#### WindowsDX

**Supported Systems**: Windows (64-bit only)

WindowsDX uses WinForms for managing the game window, DirectX (9.0c or newer) for graphics, and XAudio for audio. It is tailored specifically for Windows environments and ensures performance optimization for this platform.

- **Requirements**:
    - DirectX June 2010 runtime must be installed (for both building and running the game).
    - Supported operating systems:
        - Windows 8.1 and later
