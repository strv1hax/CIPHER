# CIPHER

**Seal anything. Read it back anywhere. Nobody else can.**

CIPHER turns your messages, photos and files into a block of unreadable symbols that can only be
opened by your phone — or by anyone who holds your passphrase. No account. No cloud. No
permissions asked. No data ever leaves your device.

---

## What you can do with it

- **Seal a message** — type it, seal it, send the block through any app you like (WhatsApp,
  SMS, Signal, email — anything that carries text). Only someone with the passphrase can open it.
- **Seal a photo or a file** — pick anything from your phone and CIPHER turns it into a block you
  can store or share. Load the block back and the exact original bytes come back.
- **Open a block** — paste a block someone sent you, enter the passphrase, and read it. If it was
  sealed to a phone, only that phone can open it.
- **Keep the file name** — when you seal a file, its name is sealed inside the block too.
  Renaming the block's `.txt` doesn't matter; the name travels with the secret.

## Why you'll like it

- **Completely offline.** CIPHER has no network access at all. There is nothing to leak, nothing
  to intercept, no server that ever sees your data.
- **Zero permissions.** It asks for nothing: no camera, no contacts, no storage permission, no
  location, no internet. Your phone's own file picker does the choosing.
- **Unreadable to everyone else.** A sealed block looks like random symbols. No pattern, no
  language, no hint about what's inside.
- **Tamper-proof.** If even one symbol is changed, removed or added, CIPHER refuses to open it —
  you get a warning, never a wrong answer.
- **Your secret stays yours.** The passphrase never leaves the phone and is never stored. Forget
  it, and nobody — not even STRV — can open your blocks.
- **Built on solid crypto.** Industry-standard AES-256-GCM encryption. The kind banks use.
- **One tap to seal, one tap to verify.** Decompile shows you a red warning the moment anything
  is wrong, instead of quietly handing you garbage.

## How to use it

1. **Download** `CIPHER-v1.0.0.apk` from the [Releases](../../releases/latest) page.
2. **Install it.** Android will ask you to allow installing from this source — allow it, then tap
   Install. (This is normal for apps installed outside the Play Store.)
3. **Pick TEXT or DATA.**
   - TEXT: type your message, add an optional passphrase, tap Seal. Done — the block is yours to
     copy and send.
   - DATA: pick a photo or file, tap Compile, then save the symbol `.txt`.
4. **Open a block** the same way: paste the block (TEXT) or load the `.txt` (DATA), enter the
   passphrase if one was used, tap Decompile.
5. **Optional: lock to your phone** — seal a block to this device so only *this* phone can open
   it, even with the passphrase.

> **Tip:** the passphrase is everything. A strong one (a full sentence you'll remember) beats a
> short complicated one. There is no "forgot password" — that's the point.

## Using the DATA side — photos, files, anything

CIPHER doesn't just seal text. The **DATA** tab turns any file on your phone — a photo, a video,
a document, an APK, a zip — into a block of symbols you can keep anywhere, then rebuilds it
byte for byte. Confirmed working end-to-end on a real phone.

**Seal a file:**

1. Open the **DATA** tab and tap **PICK Data**. Choose anything — it never leaves your device.
2. Tap **Compile Data**. CIPHER seals the bytes and writes the symbol file for you, named
   `symbol[your-file-name]CIPHER.txt` — the original name rides inside the block, sealed along
   with everything else.
3. Tap **Symbols .txt** and choose where to save it. That file *is* the sealed data. Move it,
   back it up, stash it anywhere safe.

**Open it again:**

1. On the DATA tab, tap **LOAD .txt** and pick the symbols file.
2. Tap **Rebuild Data** — CIPHER hands you back the exact original file, name included. Save it
   with **Save Data**.

**Size notes:**

- Symbol files are bigger than the original (about 4/3 the size) — that's the seal, not bloat.
- Photos and documents go through fine. Very large videos make very large symbol files; it
  works, but expect to move multi-megabyte `.txt` files around.
- Any single-symbol corruption in the file → red warning on rebuild, never a silently broken
  picture.

## Requirements

- Android 8.0 (Oreo) or newer
- That's it. No account, no Google Play Services, no storage permissions.

**Does CIPHER work with files, not just messages?** Yes — the DATA tab seals photos, videos and
any file into a symbol `.txt` and rebuilds it byte-for-byte, tested end-to-end on a phone.

## Frequently asked questions

**Can STRV read my blocks?** No. Everything happens on your device. There is no server, no
dashboard, no back door.

**What if I lose the passphrase?** Then the block stays sealed forever — by design. Write it down
and keep it somewhere safe.

**Can I send blocks through normal apps like WhatsApp?** Yes. A block is plain text. Any app that
carries text can carry a block — it will look like gibberish to everyone, which is the whole idea.

**Is a phone-locked block openable on another phone?** No — a block sealed to a phone opens only
on that phone, even with the passphrase. Seal with a passphrase if you need to open elsewhere.

**Why does every block start with the same four symbols?** That's the format's mark — it tells
CIPHER how to read the block. It's not part of your data.

---

Made by **STRV** · v1.0.0
