# ⚖️ Adjustments Menu

The Adjustments Menu is used to manually modify DKP balances. This is typically used for sign-on bonuses, penalties, or "DKP Decay" to control inflation. Access this panel via `/config` ➡️ **Adjusts**.

---

> [!TIP]
> **Instant Lookup**
> Use the optional `character` parameter when running `/config` to jump directly to a specific player's adjustment history.

---

### 👤 Individual Adjustments
Select a character from the dropdown to view their specific history of bonuses and penalties.

#### **➕ Adding an Adjustment**
1. Select a character and click **Add Adjust**.
2. Enter the **Name** (max 15 characters) and the **Value** (integers or percentages).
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
1. Select the character and locate the specific adjustment in the list.
2. Click **Delete Adjust** to remove the entry and revert the DKP change.

---

### 🌍 Master Adjustments (Global Changes)
To view or apply changes to the **entire roster**, select **Master Adjustments** from the Character Menu.

* **📢 Global Bonuses/Decay:** Adding an adjustment while **Master Adjustments** is selected will apply that change to *every character* in the database.
* **🗑️ Global Deletion:** Deleting a Master Adjustment removes the record from the global log **and** reverses the DKP change for every affected character.
* **📜 Record Format:** `[Description] — [Value] — [Character/Target] — [Date]`

---

### 🗓️ Date Filtering & Navigation
Use the **Change Date** button to audit older adjustment cycles:

* **Reset:** Set Month/Day to `0` to return to the current view.
* **Monthly/Yearly Audit:** Filter by specific dates to review historical DKP movement.

---

### 🔄 Admin Navigation
Quickly jump to other management panels using the tabs at the bottom:
* **Items** — Loot history and manual awards.
* **Events** — Raid attendance records.
* **Roster** — Character and class management.
* **Config** — Main bot settings.

---

### 🔗 Quick Navigation
[🏠 Wiki Home](https://github.com/madruk20/Dragon-Bot/wiki/Home) | [📊 DKP Menu](https://github.com/madruk20/Dragon-Bot/wiki/DKP-Menu) | [⚙️ Settings Menu](https://github.com/madruk20/Dragon-Bot/wiki/Settings-Menu)