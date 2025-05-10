## 🧩 Optional Setup: Recovery, GApps, Magisk

### 6. Install Custom Recovery (Optional)

Choose from [Realme 8 Recovery Builds](https://realme8.dry.nl.eu.org/Recoveries)

```bash
adb reboot bootloader
fastboot flash recovery <custom_recovery.img>
```

Boot into recovery and decrypt storage with PIN (if set).

---

### 7. Flash GApps (NikGapps Basic Recommended)

1. In recovery, enable **ADB Sideload**
2. On your PC:
   ```bash
   adb sideload <path-to-nikgapps.zip>
   ```

---

### 8. Flash Magisk (Optional Root)

1. In recovery, enable **ADB Sideload** again
2. On your PC:
   ```bash
   adb sideload <path-to-magisk.zip>
   ```

---

## 🔁 Final Step: Reboot

Once everything is installed:
- Do a **Factory Reset** if needed
- Reboot to **System**

---

## ✅ Done!

You are now running **Android 15 (RisingOS 6.2)** on your Realme 8.  
Enjoy GApps, Magisk, custom recovery, and the latest Android features! 🎉

---
[**<< Previous**](https://github.com/prodbyeternal/Realme8-Android15/wiki/Install)