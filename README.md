# LSM2106 Notes (Obsidian Vault)

> **Important:** Do **not** read these notes directly on GitHub—the cropped lecture diagrams, images, and internal links will not display properly here. Follow the steps below to open them in Obsidian on a **Mac or Windows laptop** (not recommended on phones or iPads).

---

## 1. Download & Setup

### Step 1: Download the notes from GitHub
1. Click the green **`<> Code`** button near the top-right of this page.
2. Click **`Download ZIP`**.
3. **Unzip (extract) the file properly** and move it somewhere permanent like your `Documents` folder:
   * **Windows:** Right-click the `.zip` file → click **Extract All...** → click **Extract**. *(Do NOT just double-click to peek inside the `.zip`—Obsidian cannot open compressed folders.)*
   * **Mac:** Double-click the `.zip` file to extract it.

### Step 2: Add the `lecture slides` folder
The original lecture PDFs are **not** hosted on this public GitHub page.
1. Download the `lecture slides` folder from that separate link (unzip it first if it downloads as a `.zip`).
2. Move the `lecture slides` folder directly inside your unzipped GitHub folder, right next to `biochemistry` and `image attachments`.

Your final folder should look like this:

    lsm2106-notes-main/          <-- You will open THIS outer folder in Obsidian
    ├── biochemistry/            (all lecture notes)
    ├── image attachments/       (embedded screenshots & figures)
    ├── lecture slides/          <-- Drop the downloaded lecture slides folder here
    └── README.md

> **Check:** Open `lecture slides` to make sure the PDF files are directly inside it—and **do not rename any PDFs or images**, or the diagrams inside the notes will break.

### Step 3: Install Obsidian (Free)
1. Download and install Obsidian from [obsidian.md](https://obsidian.md).
2. You do **not** need to create an Obsidian account—skip any sign-in or sync prompts.

### Step 4: Open the folder as a vault
1. Open the Obsidian app.
2. Next to **Open folder as vault**, click **Open**.
3. Select the **outer folder** (usually named `lsm2106-notes-main`—the one containing `biochemistry`, `image attachments`, `lecture slides`, and `README.md`).
   * *Common mistake:* Do **not** click into `biochemistry` when choosing the folder. If you only open `biochemistry`, Obsidian will not be able to find the lecture slides or images.

### Step 5: Enable plugins so lecture diagrams load
1. When Obsidian opens the folder, a popup will ask: **"Do you trust the author of this vault?"**
2. Click **"Trust author and enable plugins"**.
   * **Why this matters:** These notes use a community plugin called **PDF++** to display cropped diagrams straight from the lecture slides. If you skip this or stay in Restricted Mode, the diagrams will not crop properly.

---

## 2. How to Use These Notes Inside Obsidian

### Folder guide
* **`biochemistry/`** — Start reading here. Contains all topic notes.
* **`lecture slides/`** — Original lecture PDFs that power the cropped diagrams in the notes.
* **`image attachments/`** — Additional embedded figures and screenshots.
* *Leave the files in `lecture slides` and `image attachments` untouched so all embeds stay linked.*

### 1. Switch to Reading View if you see weird brackets or code
If you click on a line or diagram and it turns into raw text like `![[LSM2106...]]` or `**bold**`, you are in **Editing View**.
* Click the **book icon** in the top-right corner of the note—or press **`Cmd + E`** (Mac) / **`Ctrl + E`** (Windows)—to switch to clean **Reading View**.
* You can toggle back anytime if you want to edit or add your own notes.

### 2. Jump from any cropped diagram to the full lecture slide
* Every cropped lecture diagram is linked live to its source PDF in `lecture slides`.
* Click the link/header attached to a cropped diagram to jump straight to that exact page in the full slide deck for extra context.

### 3. Essential shortcuts for studying
* **Jump to a note by title:** `Cmd + O` (Mac) / `Ctrl + O` (Windows)
* **Search across ALL notes (great for finding enzymes/pathways):** `Cmd + Shift + F` (Mac) / `Ctrl + Shift + F` (Windows)
* **Search inside the current note:** `Cmd + F` (Mac) / `Ctrl + F` (Windows)
* **Navigate back / forward between notes:** Click the `←` and `→` arrows at the top-left of the note pane.
* **Table of contents:** Click the **right-sidebar toggle icon** (top-right corner) and choose the **Outline** tab to jump between headings in long notes.
* **Light / Dark mode:** Click the **Settings gear** (bottom-left) → **Appearance** → **Base color scheme**.

### 4. Clicking links inside notes
* **Normal colored links** jump straight to another note in this module.
* **Faded / greyed-out links** point to notes from other modules that are not included in this vault—ignore them (clicking one creates an empty blank note).

---

## 3. Troubleshooting

**Problem: Lecture diagrams show up as raw text (`![[...#page=...]]`) or full-page PDFs instead of cropped images.**
* **Cause:** Community plugins (PDF++) are not enabled.
* **Fix:**
  1. Click the **Settings gear** (bottom-left) → **Community plugins**.
  2. Click **Turn on community plugins** (turn off Restricted Mode).
  3. Under **Installed plugins**, make sure **PDF++** is toggled **ON**. *(If PDF++ isn't listed, click **Browse**, search for **PDF++**, click **Install**, then **Enable**.)*
  4. Close and reopen the note (or restart Obsidian).

**Problem: Diagrams or images say `"could not be found"`.**
* **Fix:** Check these three things:
  1. Did you download the `lecture slides` folder and place it inside your main vault folder next to `biochemistry`?
  2. Did you open the **outer** folder (`lsm2106-notes-main`) as your vault instead of `biochemistry`? To fix this, click the vault name in the bottom-left corner → **Manage vaults...** → **Open folder as vault** → select the outer folder.
  3. Check that none of the PDF or image filenames were renamed.

**Problem: Double-clicking a note or diagram turns it into messy text/symbols.**
* **Fix:** Press **`Cmd + E`** (Mac) or **`Ctrl + E`** (Windows) to switch back to **Reading View**.

**Problem: Windows says the file path is too long or Obsidian won't open the folder.**
* **Fix:** Make sure you extracted the `.zip` first (right-click → **Extract All...**), then move the unzipped folder out of `Downloads` into a shorter location like `Documents` and shorten the outer folder name to `LSM2106`.
