# ⚖️ Adjustments Admin Menu

The Adjustments Menu is used to manually modify DKP balances. This is typically used for sign-on bonuses, penalties, or "DKP Decay" to control inflation. Access this panel via `/config` ➡️ **Adjustments**.

---

> [!TIP]
> **Instant Lookup**
> Use the optional `character` parameter when running `/config` to jump directly to a specific player's adjustment history.

---

![Adjustment Menu](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/adjust_1.png)

---

### 📋 Viewing & Navigation
* ⚖️ **Adjusts:** Select to navigate to the **[Adjustments Menu](https://github.com/madruk20/Dragon-Bot/wiki/Adjustments)**.
* 💰 **Items:** Select to navigate to the **[Items Menu](https://github.com/madruk20/Dragon-Bot/wiki/Items)**.
* 📝 **Events:** Select to navigate to the **[Events Menu](https://github.com/madruk20/Dragon-Bot/wiki/Events-Menu)**.
* 👥 **Roster:** Select to navigate to the **[Roster Menu](https://github.com/madruk20/Dragon-Bot/wiki/Roster)**.
* 🛠️ **Config:** Select to navigate to the **[Settings Menu](https://github.com/madruk20/Dragon-Bot/wiki/Settings-Menu)**.
* 📜 **◀ Adjust/Adjust ▶:** With a character selected, use these to flip through the list of adjustments.
* 👤 **◀ Name/Name ▶:** Use these to cycle through the list of **Characters**.
* 📄 **◀ List/List ▶:** Use these to flip through multiple pages of **Master Adjustments**.
* ⚔️ **Adjustment Menu:** Drop down menu list of all character adjustments.
* 👥 **Character Menu**: Drop down menu list of all characters in the roster. Selecting a name will automatically display their **[Status Sheet](https://github.com/madruk20/Dragon-Bot/wiki/DKP-Menu#-character-status-sheets)**.
* **📜 Master Adjustments:** Displays all adjustments in the master record.  Select from the **Character Menu**.

---

### 🖥️ What's Displayed in the Adjustments Menu
* `Character`: Name of the character selected.
* `Adjustment`: Name of the selected adjustment.
* `Date Filter`: Date filter applied to search results.
* `Adjust Type`: Displays the source of the adjustment.

---

#### **➕ Adding an Adjustment**
1. Select a character from the **Characters Menu** and click **Add Adjust**.
2. Enter the **Description** (max 15 characters) and the **Value** (integers or percentages).
3. Specify the **Adjust Type** to target specific DKP pools:
    * **Leave Blank:** Applies to the **MAIN** DKP pool only.
    * **Type `BOX`:** Applies to the **BOX** (Alt) DKP pool only.
    * **Type `ALL`:** Applies the adjustment to **both** pools simultaneously.

> [!IMPORTANT]
> **Negative Values & Percentages**
> * **Flat Reductions:** Enter as a negative number (e.g., `-15`).
> * **Percentage Decay:** Enter as a percentage (e.g., `10%`). 
> * *Note:* Percentages are **always** treated as a reduction (Decay) and are rounded up.

#### **🗑️ Deleting an Adjustment**
1. Select the character from the **Character Menu** and select the specific adjustment in the **Adjustment Menu** list.
2. Click **Delete Adjust** to remove the entry and revert the DKP change.

---

### 🌍 Master Adjustments (Global Changes)
To view or apply changes to the **entire roster**, select **Master Adjustments** from the Character Menu.

* **📢 Global Bonuses/Decay:** Adding an adjustment while **Master Adjustments** is selected will apply that change to *every character* in the database.
* **🗑️ Global Deletion:** Deleting a Master Adjustment removes the record from the global log **and** reverses the DKP change for every affected character.
* **📜 Record Format:** `[Description] — [Value] — [Character/Target] — [Date]`

---

### 🎙️ Voice Channel Adjustments
If you want to quickly apply a bonus or penalty to everyone currently in your Voice Channel, you can bypass the menu using this command:

` /add adjust <description> <value> <pool> `

* **Voice Requirement:** You **must** be in a Voice Channel to execute this command.
* **Automatic Targeting:** Dragon Bot will scan your current channel and apply the adjustment to **every character** found in the roster.
* **Pool Options:** Type **MAIN** (or leave blank) for the primary pool.
    * Type **BOX** for the secondary pool.
    * Type **ALL** to hit both pools simultaneously.
* **Confirmation:** The bot will post a list of all members who successfully received the adjustment.

---

> [!TIP]
> **Perfect for "On-the-Fly" Bonuses**
> Use this for things like "First Kill Bonuses" or "On-Time Rewards" where everyone in the raid deserves the same adjustment instantly.

---

### 📜 Understanding Adjustment Records
When viewing a character's history, adjustments use shorthand tags to track the source and type of transaction in the **Adjust Type** section.

#### **Key Indicators:**
* **Pools:** `MAIN` (Primary), `BOX` (Secondary/Alt), or `ALL` (Both).
* **Math:** `(+)` for additions, `(-)` for reductions, and `(-X%)` for percentage-based decay.
* **Source:** The name in parentheses is the **Admin** who performed the action. 
    * **(VOICE)** indicates a `/add adjust` command from a voice channel.
    * **(MASTER)** indicates a global change applied via the **Master Adjustments** menu.
    * **(ADMIN NAME)** indicates the discord name of the admin who applied the adjustment.

| Record Example | Meaning |
| :--- | :--- |
| **MAIN (+)** `(MADRUK)` | Admin **MADRUK** gave a direct **Addition** to the Main pool of a single character. |
| **MAIN (-10%)** `(MADRUK)` | Admin **MADRUK** applied a **10% Decay** to the Main pool of a single character. |
| **MAIN (+)** `(VOICE)` | Points were added via a **Voice Channel** command. |
| **ALL (-)** `(MASTER)` | A **Global Reduction** was applied to both pools for the entire roster. |
| **BOX (-)** `(MADRUK)` | Admin **MADRUK** manually **Reduced** the secondary (Box) pool of a single character. |



---

### 🗓️ Date Filtering & Navigation
Use the **Change Date** button to audit older adjustment cycles:

* **Reset:** Set Month/Day to `0` to return to the current view.
* **Monthly/Yearly Audit:** Filter by specific dates to review historical DKP movement.