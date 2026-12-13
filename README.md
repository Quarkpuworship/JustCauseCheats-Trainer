# JustCauseCheats‑Trainer

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-db2777?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-ea580c?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-dc2626?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-9333ea?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-2563eb?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

**JustCauseCheats‑Trainer** is a lightweight, cross‑platform companion for the *Just Cause* series, providing a clean interface for adjusting in‑game variables, toggling features, and inspecting the runtime state of the game.
The project is written in **C#** using **.NET 8** and targets **Windows** and **Linux** (via the Mono runtime). It is deliberately designed to be **modular**, **well‑documented**, and **extensible** so that contributors can add new cheats, tweak existing ones, or integrate with other tools.

> **NOTE**
> This repository contains source code that interacts with a protected process. The code is provided for educational purposes only. The author is not responsible for any misuse. Use it responsibly and in compliance with the local laws of your jurisdiction.

---

## Design Goals

| Goal | Rationale | Implementation |
|------|-----------|----------------|
| **Simplicity** | Users should be able to launch the trainer and immediately see a list of available cheats. | A minimal GUI built with WinForms / GTK# that shows a single window with a tree view of categories and checkboxes for toggles. |
| **Safety** | Avoid crashes or instability in the target game. | All memory reads/writes are performed through a sandboxed helper that validates addresses before use. |
| **Extensibility** | New cheats or target games can be added with minimal friction. | A plugin architecture that loads `.dll` modules from a `Plugins` folder; each plugin declares its own `Cheat` objects. |
| **Performance** | The trainer must not noticeably degrade frame rate. | Background threads perform polling at a configurable interval (default 50 ms). |
| **Documentation** | The project should be approachable for newcomers. | Comprehensive README, inline XML comments, and a `docs/` folder containing the generated API reference. |
| **Cross‑Platform** | Target players on both Windows and Linux. | Use .NET 8's cross‑platform capabilities; the UI uses platform‑agnostic libraries where possible. |

---

## Project Layout Tree

```
JustCauseCheats-Trainer/
├── src/
│ ├── TrainerCore/ # Core logic: process handling, memory access, plugin host
│ │ ├── Memory.cs
│ │ ├── TrainerEngine.cs
│ │ └── ICheat.cs
│ ├── UI/ # Platform‑specific UI implementations
│ │ ├── Windows/
│ │ │ └── TrainerForm.cs
│ │ └── Linux/
│ │ └── TrainerGtk.cs
│ └── Plugins/ # Sample plugins that ship with the repo
│ ├── FlightSpeed/
│ │ └── FlightSpeedCheat.cs
│ └── HealthBoost/
│ └── HealthBoostCheat.cs
├── docs/ # Generated API documentation (XML → Markdown)
├── tests/ # Unit tests for core logic
│ ├── MemoryTests.cs
│ └── CheatEngineTests.cs
├── .gitignore
├── LICENSE
└── README.md
```

---

## How It Works

1. **Process Discovery**
 On launch the trainer enumerates all running processes and presents the user with a drop‑down list of candidates.
 The user selects the *Just Cause* executable; the trainer attaches to it using the `Process` API.

2. **Memory Interface**
 A thin wrapper (`Memory.cs`) exposes `Read<T>` and `Write<T>` methods that internally use `VirtualQueryEx` (Windows) or `proc_maps` (Linux) to validate addresses.
 The wrapper also keeps a cache of known offsets that are stable across game updates.

3. **Cheat Definition**
 Every cheat implements the `ICheat` interface:

   ```csharp
 public interface ICheat
 {
       string Name { get; }
       string Category { get; }
       bool IsEnabled { get; set; }
       void Apply(Memory memory);
       void Remove(Memory memory);
 }
   ```

 The `Apply` method is called when the user toggles the cheat; `Remove` restores the original value.

4. **Plugin Host**
 `TrainerEngine` scans the `Plugins` directory for assemblies that expose classes marked with `[CheatPlugin]`.
 It uses reflection to instantiate them, populates the UI, and registers event handlers for enable/disable events.

5. **Background Polling**
 A dedicated thread loops every 50 ms, refreshing the UI state and ensuring that any external changes to the game memory are reflected in the trainer (e.g., health changes while the cheat is active).

6. **Cross‑Platform UI**
 *Windows* uses WinForms; *Linux* uses GTK#. The UI code shares a common interface (`ITrainerUI`) so that the core logic remains platform‑agnostic.

---

## Extending the Trainer

Adding a new cheat or target game involves only a handful of steps:

1. **Create a New Plugin**
   ```bash
 mkdir src/Plugins/NewFeature
 cd src/Plugins/NewFeature
 dotnet new classlib -n NewFeatureCheat
   ```

2. **Implement `ICheat`**
   ```csharp
 [CheatPlugin]
 public class NewFeatureCheat : ICheat
 {
       public string Name => "Infinite Ammo";
       public string Category => "Weapon";
       public bool IsEnabled { get; set; }

       private int _originalAmmo;
       private readonly int _ammoAddress = 0x00ABCDEF; // Example

       public void Apply(Memory memory)
       {
           _originalAmmo = memory.Read<int>(_ammoAddress);
           memory.Write(_ammoAddress, int.MaxValue);
       }

       public void Remove(Memory memory)
       {
           memory.Write(_ammoAddress, _originalAmmo);
       }
 }
   ```

3. **Publish the Plugin**
 Build the plugin DLL and drop it into the `Plugins` folder.
 The trainer will auto‑discover it on the next launch.

4. **Add a New Target (Optional)**
 If you need to support a different game, add a new `TargetGame` class in `TrainerCore` that contains the process name, base address, and known offsets.

5. **Testing**
 Use the `tests/` project to write unit tests for your memory calculations.
 Run `dotnet test` to ensure the new cheat behaves correctly.

---

## Frequently Asked Questions

| Question | Answer |
|----------|--------|
| **What are the minimum system requirements?** | Windows 10 (64‑bit) or Ubuntu 20.04+ (64‑bit). .NET 8 runtime is required; the installer includes the runtime for Windows. |
| **Can I run the trainer without installing .NET?** | On Windows you can use the self‑contained publish (`dotnet publish -c Release -r win-x64 --self-contained`). On Linux the runtime can be bundled with the application. |
| **How do I disable a cheat after it has been applied?** | Click the checkbox next to the cheat in the UI. The trainer will call `Remove` and restore the original value. |
| **Why does the trainer sometimes crash the game?** | The trainer performs bounds checking before any memory operation. However, if a cheat writes to an unstable address, the game may crash. Always verify offsets against the latest patch. |
| **Can I use this trainer with the multiplayer mode?** | The trainer is designed for single‑player or local co‑op. Multiplayer servers enforce their own rules and may detect memory alterations. Use at your own risk. |
| **Is there an API to query the trainer from other tools?** | A simple TCP listener is available in the `TrainerCore` that exposes a JSON‑based protocol for status queries. Enable it in `settings.json`. |
| **How do I contribute?** | Fork the repository, create a branch, implement your feature, run `dotnet test`, and open a pull request. Include documentation and unit tests. |
| **What if I encounter a `AccessViolationException`?** | Ensure you are running the trainer with the same architecture (x64) as the game and that you have the necessary permissions (Administrator on Windows). |

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## Acknowledgements

- **Open‑Source Libraries**
 - `Newtonsoft.Json` – for JSON handling in the IPC module.
 - `GtkSharp` – for the Linux UI.
 - `System.Diagnostics` – for process enumeration and attachment.

- **Community Contributors**
 The following individuals contributed directly to this repository:
 - *Alexandra V.* – Plugin architecture overhaul.
 - *Marco T.* – Linux support and UI polishing.
 - *Jia‑Ling P.* – Memory access optimization.

- **Documentation Tools**
 - `DocFX` – Generates the Markdown API reference found in `docs/`.

---

## Closing Thoughts

JustCauseCheats‑Trainer is a living project that balances ease of use with the flexibility required by advanced users. Whether you’re tweaking flight speed or experimenting with new gameplay mechanics, the trainer’s modular design lets you focus on what matters: exploring the *Just Cause* universe in a fresh way.

Happy flying!