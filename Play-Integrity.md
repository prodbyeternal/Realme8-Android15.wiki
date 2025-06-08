# How to Pass Strong Integrity on Android (Step-by-Step Guide) (by Toffbeifong on Telegram)

This page will help you successfully pass Basic, Device, and Strong Integrity checks in both Legacy and New Play Integrity responses. Make sure to follow each step carefully.

---

# 🔧 Step 1: Remove Old Modules

Before starting, remove any previously installed modules related to Play Integrity Fix to avoid conflicts.

---

# 📥 Step 2: Download Required Components

Download the following tools and modules:

- Zygisk Module (choose one):
  - 🔗 [ReZygisk (Recommended)](https://github.com/PerformanC/ReZygisk)
  - 🔗 [NeoZygisk](https://github.com/JingMatrix/NeoZygisk)

- Play Integrity Module (choose one):
  - 🔗 [PlayIntegrityFix (Recommended)](https://github.com/chiteroman/PlayIntegrityFix)
  - 🔗 [PlayIntegrityFork](https://github.com/osm0sis/PlayIntegrityFork)

- Tricky Tools:
  - 🔗 [TrickyStore](https://github.com/5ec1cff/TrickyStore)
  - 🔗 [Tricky Addon – Update Target List](https://github.com/KOWX712/Tricky-Addon-Update-Target-List)

---

# ⚙️ Step 3: (Optional) Install KSU Web UI

Only if you're using Magisk, install one of the following:

- 🔗 [KSU Web UI Standalone](https://github.com/5ec1cff/KsuWebUIStandalone)
- 🔗 [MMRL (alternative)](https://github.com/MMRLApp/MMRL)

---

# 🔄 Step 4: Reboot Your Device

Once all components are installed, reboot your phone to apply the changes.

---

# 🛠️ Step 5: Configure PlayIntegrityFix

1. Open PlayIntegrityFix.
2. Turn off the option “Spoof SDK version to Play Store”.
3. Tap Fetch pif.json to retrieve the config file.

🔴 This isn't available while using [PlayIntegrityFork](https://github.com/osm0sis/PlayIntegrityFork/)

---

# 🧩 Step 6: Configure TrickyStore

1. Open TrickyStore.
2. Tap the Action button (bottom right).
3. Tap the menu and select:
   - Select All
   - Deselect Unnecessary
   - Set Valid Keybox

---

# 📅 Step 7: Set Security Patch Date

1. Tap the menu again.
2. Select Set Security Patch.
3. Tap Get Security Patch Date.
4. Then tap Save.

---

# 🚫 Step 8: Disable ROM Spoofing (Important)

If you're using a custom ROM, make sure to disable any ROM/GMS spoofing options, as they can interfere with the Play Integrity results.

(eternal's note) I'm using YAAP 15, and it has its spoofing option (so I heard), but using this method everything worked just fine!

---

# ✅ Step 9: Verify Strong Integrity

Use the following app to check your integrity status:

- 🔗 [Play Integrity API Checker](https://play.google.com/store/apps/details?id=gr.nikolasspyr.integritycheck)

If everything was done correctly, you should now pass:

- Basic Integrity
- Device Integrity
- Strong Integrity

For both legacy and new response formats.

---

[!CAUTION] ⚠️ Important Note

Avoid checking Play Integrity too often.  
Only do it when absolutely necessary. Too many checks can make Google suspicious and may cause your device to start failing integrity even if it was previously passing.