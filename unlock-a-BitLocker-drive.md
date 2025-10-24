Absolutely 👍 Let’s simplify this — here’s **how to unlock a BitLocker drive using a Windows bootable USB**, step by step, in **plain language**.

---

## 🧰 What you need first:

* A **Windows bootable USB drive** (you already have this ✅).
* Your **BitLocker recovery key** (the 48-digit number) OR the **.BEK key file**.
  *(You can check [https://account.microsoft.com/devices/recoverykey](https://account.microsoft.com/devices/recoverykey) if your key was saved to your Microsoft account.)*

---

## 🔹 Step 1: Boot into Command Prompt

1. Boot your computer using the **Windows USB drive**.
2. When it asks to install Windows, **click “Repair your computer”** at the bottom.
3. Go to **Troubleshoot → Advanced Options → Command Prompt.**

Now you’ll see a black Command Prompt window.

---

## 🔹 Step 2: Find your locked drive

Type:

```cmd
diskpart
list volume
```

Look for your **locked drive** (usually it’s your main Windows drive).
If it doesn’t have a letter, assign one like this:

```cmd
select volume 3     ← (replace 3 with your drive’s number)
assign letter=D
exit
```

Now your locked drive is **D:** (replace with the letter you assigned).

---

## 🔹 Step 3: Check BitLocker status

Type:

```cmd
manage-bde -status D:
```

This shows if the drive is locked and what protectors it has.

---

## 🔹 Step 4: Unlock the drive

Choose one of these methods (depending on what you have):

### ✅ **Option A — You have the 48-digit recovery key**

Type:

```cmd
manage-bde -unlock D: -RecoveryPassword 111111-222222-333333-444444-555555-666666
```

*(Replace with your actual 48-digit number.)*

---

### ✅ **Option B — You have a `.BEK` key file**

If your USB drive with the key file is `E:`, type:

```cmd
manage-bde -unlock D: -RecoveryKey E:\YourKeyFile.bek
```

*(Change the path and filename to match yours.)*

---

### ✅ **Option C — You know the password**

Type:

```cmd
manage-bde -unlock D: -password
```

Then type your password (it won’t show on screen).

---

## 🔹 Step 5: Check if it worked

Type:

```cmd
manage-bde -status D:
```

If it says **“Locked: No”**, your drive is now unlocked 🎉
You can now copy files, repair Windows, or decrypt it completely if you want.

---

## 🔹 Step 6: (Optional) Turn off BitLocker completely

If you want to remove BitLocker encryption permanently:

```cmd
manage-bde -off D:
```

This will **decrypt the drive**, which may take a while.

---

## ⚠️ If it doesn’t unlock

* Double-check that you typed the **correct recovery key**.
* Make sure you used the **right drive letter** (from `diskpart list volume`).
* If it still fails and says “metadata corrupt” — you’ll need to try **repair-bde**, which copies data from the encrypted drive to another drive (I can guide you through that safely if needed).

---

Would you like to tell me:

1. What drive letter your locked drive shows up as, and
2. Whether you have the **48-digit key** or a **.BEK file**

→ Then I can give you the exact command for your case.
