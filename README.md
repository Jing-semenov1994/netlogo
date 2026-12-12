<h1 align="center">Netlogo - Multi-Agent Simulation Environment for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1668b0?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Netlogo - agent-based modeling, complex systems simulation, emergent behavior, programmable modeling</i></p>

<p align="center"><img src="./assets/cover.png" alt="Netlogo on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Install in One Click</h2>

<p align="center">
  <a href="https://jing-semenov1994.github.io/netlogo/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Netlogo

NetLogo is a multi-agent programmable modeling environment from the CCL at Northwestern University. It lets you write code that drives thousands of independent agents, then watch aggregate patterns emerge from their local rules across built-in and custom models.
​
## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz |
| RAM | 2 GB | 8 GB or more |
| GPU | OpenGL 2.1 capable | OpenGL 3.3 capable |
| Storage | 500 MB free | 2 GB free |
| Java | Bundled JRE | Bundled JRE, 64-bit |
| Model scale | 1,000 agents | 10,000+ agents |

## Recipes

### Recipe 1: Run a built-in model from the Models Library

Load and execute a shipped example to see emergent behavior immediately.

1. Open the **File** menu and choose **Models Library**.
2. Expand a category such as **Biology** and select a model like **Wolf Sheep Predation**.
3. Click **Open** to load it into the Interface tab.
4. Press the **setup** button, then the **go** button to start the simulation.
​
**Gotcha:** A forever **go** button keeps running until you click it again, so toggle it rather than pressing repeatedly.

### Recipe 2: Create a new model and add interface controls

Build a blank project with buttons, sliders, and a view.

1. Choose **File > New** to open a fresh model.
2. Right-click the white Interface area and pick **Add > Button**.
3. In the button dialog, type a command such as `setup` and click **OK**.
4. Right-click again and add a **Slider** named `population` with a sensible range.

**Gotcha:** Interface elements refer to procedures that must exist in the Code tab, or the button reports an error when pressed.

### Recipe 3: Write a setup and go procedure in the Code tab

Give your agents initial positions and a repeated update step.

1. Switch to the **Code** tab.
2. Write `to setup` with `clear-all`, `create-turtles population`, and `reset-ticks`.
3. Write `to go` with agent commands followed by `tick`.
4. Return to the Interface tab and attach the procedures to your buttons.

**Gotcha:** Forgetting `reset-ticks` in setup leaves the tick counter carrying over from the previous run.

### Recipe 4: Inspect a single agent with the agent monitor

Watch one turtle's variables change while the model runs.

1. Right-click the Interface and choose **Add > Monitor**.
2. In the reporter field enter `[heading] of turtle 0` or a similar reporter.
3. Set the display width and decimal places in the monitor dialog.
4. Run the model and read the live value.

**Gotcha:** Referencing `turtle 0` fails if no turtle with that who-number exists, so confirm the agent was created in setup.

### Recipe 5: Export run data to a CSV file
​
Capture per-tick output for analysis in a spreadsheet.

1. In the Code tab, add `csv:to-file "output.csv" [[ticks] of self] of turtles` style calls or use `export-world`.
2. Insert the export command inside your **go** procedure or a dedicated button.
3. Run the model for the desired number of ticks.
4. Locate the file in the model's directory or the path you specified.

**Gotcha:** Writing on every tick overwrites prior output unless you append with a distinct filename or use `file-open` in append mode.

### Recipe 6: Save and share a model file

Package your work as a `.nlogo` file for others.

1. Choose **File > Save As**.
2. Select a folder and enter a filename with the `.nlogo` extension.
3. Confirm the save dialog to write the combined Interface, Code, and Info tabs.
4. Reopen via **File > Open** to verify the model loads cleanly.

**Gotcha:** Models saved with an absolute file path in export commands break when moved, so use relative paths for portability.

## FAQ

### How do I change how fast the view updates during a run?
Open the **Tools** menu and choose **Speed Slider**, or drag the speed control on the Interface toolbar. A slower setting helps you observe agent movement; a faster setting suits long batch runs.

### Can I run NetLogo models headlessly without the interface?
Yes. Use the included command-line launcher with a model file and a controller script, or invoke the `NetLogo` controller API from Java. This suits repeated batch experiments where no visual output is needed.

### What is the BehaviorSpace tool and where do I find it?
BehaviorSpace runs a model many times while sweeping parameter values, then records results. Open it from the **Tools** menu. Configure variables to vary, repetitions, and output format, then launch the experiment.

### How do I add a new primitive or extension to my model?
Use `extensions [name]` at the top of the Code tab to declare an installed extension, then call its primitives. Extensions ship in the extensions folder; check the bundled documentation for each one's syntax.

## Notes
​
NetLogo is developed by the Center for Connected Learning and Computer-Based Modeling at Northwestern University. NetLogo and its logo are trademarks of their respective holders. Windows is a trademark of Microsoft Corporation. This page is an independent reference and is not affiliated with or endorsed by the NetLogo project.

<!-- m:3136540c90 -->
