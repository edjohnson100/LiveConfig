# LiveConfig
**Version:** 1.3.0

**Author:** Ed Johnson (Making With An EdJ)

**The missing "Configuration Manager" for Autodesk Fusion.**

<img src="LiveConfigAppIcon.png" alt="LiveConfig App Icon" width="300">

## Introduction: The "Why" and "What"

We’ve all been there: you are tweaking a design for a 3D print. You open `Modify > Change Parameters`. You change a value. You hit Enter. The box closes. You rotate the model to check the fit. It’s wrong. You open the box again. You change the value. You hit Enter...

Fusion’s native parameter dialog is functional, but it’s **modal** (it blocks your view) and it doesn't let you save "states."

**LiveConfig** is a persistent, modeless dashboard designed to solve this. It sits quietly on the side of your screen, allowing you to drive your model's geometry in real-time while you orbit, zoom, and inspect your work.

* **Modeless Control:** Tweak user parameters using live input fields without locking up the viewport.
* **"Poor Man's" Configurations:** Save specific combinations of parameters and feature states (Suppressed/Unsuppressed) as named **Snapshots**. Switch between "Box_Small" and "Box_Large" with a single click.
* **Tracked Features (`CFG_`):** Toggle `CFG_`-prefixed timeline features and feature groups on or off directly from the palette.
* **Data Locality:** Your snapshots are stored as attributes *inside* the Fusion design file. If you share the file, the configurations travel with it.
* **Themes:** Includes Light, Dark, and Sepia built-in themes (plus sample themes in `resources/themes/`), Font Family and Base Font Size controls, and full `.theme.json` or `style.css` import/export.

---
## ✨ What's New in v1.3.0

* **Multi-Monitor Palette Fix:** Remaps saved floating palette coordinates onto Fusion's active display when Fusion opens on a different monitor (e.g., after undocking from an external monitor), preventing the palette from opening off-screen or invisible.
* **PaletteDisplayCheck Diagnostic Script:** Added a standalone troubleshooting script in `tools/PaletteDisplayCheck/` to inspect detected monitors, Fusion's window bounds, and the saved palette position.

*For older release notes, please see [CHANGELOG.md](CHANGELOG.md).*

## Installation

### Manual Installation Options

This add-in requires a quick manual installation. You can choose to install it in Fusion's default directory or a custom folder of your choice.

#### Option 1: Install in the Default Fusion Directory
1. **Download:** Download the source code as a ZIP file and extract the `LiveConfig-main` folder. Rename the folder to `LiveConfig` (remove the `-main` suffix) — Fusion requires the folder name to match the add-in name exactly, so it won't run correctly if you skip this step.
Download the zip file using the green `Code` button above or simply click this link: [LiveConfig Main Branch](https://github.com/edjohnson100/LiveConfig/archive/refs/heads/main.zip)
*(Alternatively, grab the `LiveConfig-v1.3.0.zip` asset from the [latest Release](https://github.com/edjohnson100/LiveConfig/releases/latest) — its folder is already named `LiveConfig`, so you can skip the rename step.)*
2. **Move the Folder:** Move the entire `LiveConfig` folder into your native Fusion Add-Ins directory:
   * **Windows:** `%appdata%\Autodesk\Autodesk Fusion 360\API\AddIns`
     * *Note: This path is hidden by default in Windows. Copy and paste the entire path above into the File Explorer address bar to navigate there directly, bypassing the need to toggle hidden files/folders on.*
   * **Mac:** `~/Library/Application Support/Autodesk/Autodesk Fusion 360/API/AddIns`
     * *Note: `~/Library` is hidden by default on macOS as well. In Finder, press `Cmd+Shift+G` (Go to Folder), paste the path above, and press Enter to navigate there directly.*
3. **Open Fusion:** Press `Shift + S` to open the **Scripts and Add-Ins** dialog.
4. **Run the Add-in:** Make sure the **Add-Ins** filter checkbox is checked. You should see **LiveConfig** in the list of add-ins. You may want to check the **Run on startup** option so it automatically runs when Fusion starts. Click the **Run** icon to execute the add-in.

#### Option 2: Install in a Custom Directory
1. **Download:** Download the source code as a ZIP file and extract the `LiveConfig-main` folder. Rename the folder to `LiveConfig` (remove the `-main` suffix) — Fusion requires the folder name to match the add-in name exactly, so it won't run correctly if you skip this step.
Download the zip file using the green `Code` button above or simply click this link: [LiveConfig Main Branch](https://github.com/edjohnson100/LiveConfig/archive/refs/heads/main.zip)
*(Alternatively, grab the `LiveConfig-v1.3.0.zip` asset from the [latest Release](https://github.com/edjohnson100/LiveConfig/releases/latest) — its folder is already named `LiveConfig`, so you can skip the rename step.)*
2. **Organize:** Create a dedicated folder on your computer for your Fusion tools (e.g., `Documents\Fusion_Tools`) and move the `LiveConfig` folder inside it.
3. **Open Fusion:** Press `Shift + S` to open the **Scripts and Add-Ins** dialog.
4. **Add the Add-in:** Click the grey **"+"** icon next to the search box at the top of the dialog and select **Script or add-in from device**.
5. **Locate:** Navigate to your custom folder, select the `LiveConfig` folder, and click **Select Folder**.
6. **Run the Add-in:** Make sure the **Add-Ins** filter checkbox is checked. You should see **LiveConfig** in the list of add-ins. You may want to check the **Run on startup** option so it automatically runs when Fusion starts. Click the **Run** icon to execute the add-in.

## Using LiveConfig

### The Interface

Once running, you will find the **Live Configurator** button in the **Solid > Modify** panel (right next to *Change Parameters*). Click it to open the persistent sidecar palette, which features two tabs (**Configs** and **Themes**) and a quick theme selector in the header.

![LiveConfig Screenshot](resources/LiveConfigDashboard_blank.png)

### 1. Live Parameters

The add-in automatically scans your design for **User Parameters** in the **Configs** tab.

* **Real-Time Updates:** Type a new value into any box, and the model updates instantly. No "OK" or "Apply" buttons needed.
* **Favorites Only:** Use the **★ Favs** toggle in the **Live Parameters** header to filter the list to only your "Favorited" parameters, keeping the interface clean for complex models.
* **Rescan:** Click the **Rescan** (`↻`) button in the **Live Parameters** header after adding or renaming parameters or tracked features.
* **Dirty State:** If you modify a parameter manually, the interface will visually indicate that you are in an "unsaved" state (the active snapshot highlights turn off).

### 2. Tracked Features (The `CFG_` Magic)

Want to toggle features on and off like the Pro version of Fusion?

1. **Rename your Feature:** In the Fusion timeline, find any feature (Extrude, Fillet, Chamfer) or timeline group you want to control.
2. **Add Prefix:** Rename it to start with `CFG_` (e.g., `CFG_Holes`, `CFG_Flange`).
3. **Rescan:** Click the **Rescan** (`↻`) button in the **Live Parameters** header.
4. **Toggle:** You will now see a toggle switch for that feature under **Tracked Features (CFG_)**. Flip it to instantly Suppress or Unsuppress that geometry.

### 3. Snapshots (Configurations)

Once you have your parameters and toggles set exactly how you like them:

1. **Save:** Type a name (e.g., `Printer_A_Settings`) in the **New Config Name** box and click **Save State**.
2. **Activate:** A new button appears in the list. Click it anytime to restore that exact state.
3. **Manage:**
   * 💾 **Update:** Overwrite an existing snapshot with the current screen state.
   * 🗑️ **Delete:** Remove a snapshot permanently.

### 4. Themes

Pick a built-in theme (`Light`, `Dark`, or `Sepia`) from the dropdown in the header, or switch to the **Themes** tab to adjust **Font Family** and **Base Font Size**, import or export a single `.theme.json` theme (sample themes are included in `resources/themes/`) or a full `style.css` bundle, remove a custom theme, or run **Factory Reset Theme Cache**.

## Sample Fusion File

You can download a sample Fusion design file right from the repository:

* [Sink_Strainer_Live_Config_Demo.f3d](example/Sink_Strainer_Live_Config_Demo.f3d) — includes 4 saved snapshots, a `CFG_`-prefixed timeline feature group, and User Parameters ready to use for demo and testing.

## Screenshots

### Light Mode Example

**Kitchen Sink - No Knob** snapshot is selected with *CFG_KnobGroup* hidden (suppressed) on the timeline.

![Light mode example](resources/LiveConfigDashboard_example_light_mode.png)

### Dark Mode Example

**Kitchen Sink 3.25" x 15mm** snapshot is selected with *CFG_KnobGroup* visible (unsuppressed) on the timeline.

![Dark mode example](resources/LiveConfigDashboard_example_dark_mode.png)

## Tech Stack

For the fellow coders and makers out there, here is how LiveConfig was built:

* **Language:** Python (Fusion API)
* **Interface:** HTML/CSS/JavaScript (persistent `adsk.core.Palettes` palette)
* **Data Storage:** Snapshot payloads are stored as JSON in `Design.attributes` on the Root Component (travels with the `.f3d` file); palette window geometry lives in a gitignored `config.json`; imported custom themes live in a gitignored `imported_themes.json`.
* **State Management:** A custom "Dirty State" tracking system that compares live model data against saved JSON snapshots to ensure the UI always reflects the truth.

## Acknowledgements & Credits

* **Developer:** Ed Johnson ([Making With An EdJ](https://www.youtube.com/@makingwithanedj))
* **AI Assistance:** Co-authored with Google's Gemini 3 Pro model.
* **Lucy (The Cavachon Puppy):** ***Chief Wellness Officer & Director of Mandatory Breaks***
  * Still preventing Repetitive Strain Injury one fetch session at a time.
* **License:** [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](LICENSE).

---

## ❤️ Support the Maker (and Lucy!)

I develop these tools to improve my own workflows and love sharing them with the community. If you find LiveConfig useful and want to say thanks, feel free to **[buy Lucy a dog treat on Ko-fi](https://ko-fi.com/makingwithanedj)**! This is completely optional and supports my Chief Wellness Officer in maintaining mandatory play breaks. Your appreciation and feedback are more than enough.

***
*Happy Making!*
*— EdJ*
