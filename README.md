

# Data-Science-Workspace-Cleanup-Guide

A quick and safe guide to freeing up disk space (C: Drive) after completing Data Science or Machine Learning projects on Windows.

> **Note:** These steps are designed to clean up **cache** and **temporary files** without deleting your actual code, datasets, or active project environments.

### 1. Clean Conda & Pip Cache

Every time you install a library, Conda and Pip save a copy of the installer. Over time, these accumulate to **Gigabytes** of hidden space. Deleting them is 100% safe—it removes the *installers*, not the tools you have currently installed.

**Step A: Clean Conda (The biggest space hog)**

1. Open your **Anaconda Prompt**.
2. Run the following command:
```bash
conda clean --all

```


3. Type `y` and hit **Enter** when asked to confirm.

**Step B: Clean Pip**

1. In the same terminal, run:
```bash
pip cache purge

```



### 2. Windows Storage Settings (System Cleanup)

If standard tools don't find much space, Windows often hides massive files (like old Windows Updates) in the system settings. This is often the easiest way to reclaim 5GB–10GB.

**Step A: Open Storage Settings**

1. Press the **Windows Key** and type **"Storage settings"**.
2. Click to open the settings menu.

**Step B: Scan for Junk**

1. Click on the **Temporary files** section (it usually shows a bar graph representing usage).
2. **Wait** for the system to finish "Scanning..." (this may take a minute).

**Step C: Remove Files**

1. Look for large items in the list, specifically:
* **Windows Update Cleanup**
* **Previous Windows installation(s)**
* **Delivery Optimization Files**


2. Check the boxes for these items.
3. Click the **Remove files** button.

### 3. Remove "Ghost" Environments

It is common to create temporary test environments that are eventually abandoned. These unused environments can take up 2GB–5GB each.

**Step A: Check what you have**

1. Open your **Anaconda Prompt**.
2. List all existing environments:
```bash
conda env list

```



**Step B: Identify what to keep**

* `base`: **NEVER** delete this.
* `your_current_project`: Keep the environment you are actively using (e.g., `tf_project`).

**Step C: Delete the junk**
If you see an old test environment (e.g., `test_env`) that you no longer need, remove it:

```bash
conda env remove --name NAME_OF_ENV

```

*(Replace `NAME_OF_ENV` with the actual name from the list).*

### 4. Project-Specific Cleanup (Optional)

If you are archiving a project, check for these generated folders inside your project directory which can be safely deleted:

* `__pycache__`: Safe to delete (Python regenerates these automatically).
* `.ipynb_checkpoints`: Safe to delete (auto-backups of Jupyter Notebooks).
* **`logs/` or `runs/**`: If you used TensorFlow or PyTorch, these folders contain training history for TensorBoard. If you don't need to view the old training graphs again, delete them to save massive space.

### 5. Restart your device (Optional)

Restarting your device to keep everything up to date and close any lingering background processes.

---

### Safety Checklist

* [ ] I have **not** deleted the `base` environment.
* [ ] I checked `conda env list` before removing any environment.
* [ ] I am only running `conda clean --all` (which affects cache), not uninstalling packages manually.
