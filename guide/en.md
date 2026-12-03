---
layout: default
title: Ieodam User Guide
lang: en
permalink: /guide/en/
---

[한국어](../) · [Ieodam home](../../)

# Ieodam User Guide

Ieodam is an e-book reader for the books you keep on your own NAS or Google Drive. Pick up where you left off on any of your devices. There is no account and no ads, and your books and reading positions stay on your devices and in your own storage.

(The screenshots show the app in Korean. With your device set to English, the app appears in English.)

**Contents**

1. [Getting started](#s1)
2. [Choosing your storage](#s2)
3. [Adding books](#s3)
4. [The library](#s4)
5. [Reading novels (TXT, EPUB)](#s5)
6. [Reading comics and PDFs](#s6)
7. [Continuing on another device](#s7)
8. [Connecting a NAS](#s8)
9. [Managing space on the device](#s9)
10. [FAQ](#s10)

---

## 1. Getting started {#s1}

The first time you open the app, a three-page guide appears.

1. **Pick up where you left off, anywhere**: what Ieodam does.
2. **Choose where your books live**: pick one storage.
   - **Start with Google Drive**: the easiest. Just sign in with Google.
   - **Connect a NAS (advanced)**: for a QNAP, Synology or similar NAS at home. See [8. Connecting a NAS](#s8).
   - **Later (read on this device only)**: read on this device without storage. You can connect one any time.
3. **Adding books**: how to add books.

You can see this guide again from **⋯ → Show the guide again** at the top right of the library.

## 2. Choosing your storage {#s2}

Your storage is **where reading positions and bookmarks are kept** and **where your books are collected**. Devices that use the same storage continue each other's reading. You use one storage at a time.

| Storage | Good for | You need |
| --- | --- | --- |
| Google Drive | No NAS, or the easiest start | A Google account |
| NAS (QNAP, Synology, etc.) | Books already on a home NAS | WebDAV over HTTPS on the NAS, its address, port and an account |
| Other WebDAV server | Nextcloud or another WebDAV server | The WebDAV address and an account |

To change storage: tap the **NAS library** button (server icon) at the top of the library → **⚙ Library storage** at the top right, pick one and tap **Use this**. Your reading positions move to the new storage too.

**About Google Drive**: Ieodam creates an `Ieodam` folder in My Drive and uses a permission (drive.file) that only covers **files Ieodam created and files you opened with Ieodam**. It does not see your other Drive files.

## 3. Adding books {#s3}

Supported files:

- Novels: **TXT**, **EPUB**
- Comics: **ZIP**, **CBZ**, a folder of images
- **PDF**

### From this device

Tap **+ (Add books)** at the bottom right of the library and pick files. They appear in the library right away. If you use storage, they are also uploaded on Wi-Fi so other devices can download them. Books not uploaded yet show "Not on NAS yet".

### From a computer to Google Drive

If you use Google Drive, this is the easiest way.

1. In a browser on your computer, open **[Upload books to Ieodam](../../upload/)**. The address is `moonscstudio.github.io/ieodam/upload`.
2. Sign in with the **same Google account** as in the app. If Google shows a checkbox for Drive access, tick it.
3. Drop in book files or folders and press **Start upload**. Keep the window open until it finishes.
4. In the app, tap the **NAS library** button at the top of the library. Your folders appear with the same names. Tap a book to download and read it.

Books go straight from your computer to your Drive, never to the developer.

### Put them in storage, then download

Put books under `Ieodam/books` in your storage. For Google Drive, use the **upload page** above: books you add on the Drive website don't appear in the app right away.

```
Ieodam/books/
  novels/   ← novels (TXT, EPUB)
  comics/   ← comics (ZIP, CBZ, image folders), PDF
```

Then tap the **NAS library** button at the top of the library to see them. Tap a book to download and open it, or use **Download all** for a folder or series. On a NAS you can also change the library folder ([section 8](#s8)).

### Books uploaded on the Google Drive website (1.0.1 and later)

Books you upload on the Drive website (drive.google.com) don't appear right away, even inside `Ieodam/books`. Ieodam can only see files you allow, so allow them once from a computer.

1. On the Drive website, select the book files. To select every book in a folder, press **Ctrl+A** (**⌘+A** on a Mac).
2. Right-click → **Open with** → **Ieodam**.
3. On the page that opens, press the allow button (**허용하기**) and sign in with the **same Google account** as in the app.
4. In the app, open your Google Drive library → **Files opened from Drive**, and download the books.

Whole folders can't be opened, and the files appear in one list rather than by folder. If you add several comics, **put the title in the file name**, like `Title 01.zip`. Allow newly uploaded files the same way.

### From a computer (iPhone, iPad)

In the Finder on a Mac (or iTunes on Windows), select your device, open the **Files** tab and drag books onto Ieodam. When copying finishes, open Ieodam and the books appear in the library.

## 4. The library {#s4}

<img src="../img/phone-1.jpg" alt="Library" width="240">

Buttons at the top (left to right):

- **Search**: find by title. For Korean titles you can also type just the initial consonants (e.g. ㅂㄷㄱ).
- **Sort**: Recently opened / Title, and **Group series**.
- **List view / Cover view**: change how the library looks.
- **NAS library**: browse and download books in your storage.
- **⋯ More**: Manage downloads, Appearance (light · dark), Language, Show the guide again, Font licenses.

**Series**: books whose names end in a volume number ("Seaside Bookshop 1", "Seaside Bookshop 2") are grouped. The count on the cover is how many books are in the group.

**Continue reading** at the top shows the books you read recently. Long-press a book to remove it from the device.

### Book covers {#cover}

Ieodam makes covers for you.

| Book | Cover |
| --- | --- |
| Comics (ZIP, CBZ, image folders), PDF | The first page |
| EPUB | The cover image inside the book |
| TXT, or an EPUB without a cover image | A cover with the title on it |

**Use your own image as a cover**: in your storage, put an image with the **same name** as the book in the **same folder**. It becomes the cover when you download the book. This is handy for novels.

```
Ieodam/books/novels/
  Seaside Bookshop.txt
  Seaside Bookshop.jpg   ← this image becomes the cover
```

- You can use JPG, PNG, WebP and similar images. The name must match the book's exactly, apart from the extension.
- For Google Drive, **drop the book and the image together** on the [upload page](../../upload/). A book that is already there is skipped and only the image is uploaded.
- If you already downloaded the book, open its folder once in the **NAS library**. The cover then changes.
- If you replaced the image with a different one, delete the book from the device and download it again to get the new cover. Your reading position is kept.

## 5. Reading novels (TXT, EPUB) {#s5}

<img src="../img/phone-2.jpg" alt="Reading a novel" width="240"> <img src="../img/phone-4.jpg" alt="Reading with a dark theme" width="240">

### Turning pages

| Action | Result |
| --- | --- |
| Tap the left third | Previous page |
| Tap the right third | Next page |
| Tap the middle | Show or hide the menu |
| Swipe sideways | Turn the page |

In the menu you can choose **Pages** or **Scroll**.

Bluetooth keyboards and page turners work too: arrow keys, Space (Shift+Space goes back), Page Up / Page Down.

### In the menu

- **Contents**: the EPUB's table of contents. For TXT, Ieodam builds one from lines like "Chapter 1", "Prologue" or Korean chapter titles.
- **Search in book**: searches the whole book. You can ignore spaces or case, and after jumping to a result, **Back to where you were** returns you.
- **Add bookmark / Bookmarks**: remember the current spot. Rename or delete bookmarks in the list. Bookmarks sync to your other devices too.
- **A- / A+**: text size.
- **Text · background**: see below.

### Text · background

<img src="../img/phone-5.jpg" alt="Text and background settings" width="240">

- **Background**: Cream, White, Sepia, Green, Gray, Black, or **Auto** to follow light/dark mode.
- **Margins**: Narrow, Normal, Wide.
- **Wide screen**: **Two columns** or **One column** when the screen is wide (two columns suit an iPad or tablet in landscape).
- **Text**: font (Device default, MaruBuri, Nanum Myeongjo), weight, letter spacing, line spacing. **Reset** restores the defaults.
- **Add a font (TTF · OTF)**: use your own font file. Long-press it to delete.

For TXT files, Ieodam detects the encoding (UTF-8, or CP949/EUC-KR for Korean) so text isn't garbled.

### Next volume

On the last page of a book in a series, turn once more to see **Next: …**, and once more to open it. If the next volume isn't on the device yet, Ieodam asks whether to download it (and shows the size when you're not on Wi-Fi).

## 6. Reading comics and PDFs {#s6}

<img src="../img/phone-3.jpg" alt="Reading a comic" width="240">

<img src="../img/tablet-comic.jpg" alt="Two-page spread on a tablet in landscape" width="480">

- Turning pages works like novels: tap the left or right third, tap the middle for the menu.
- **Direction**: Right → left (manga style) or Left → right.
- **One page / Two pages / Auto**: Auto shows a two-page spread when the screen is wide.
- **Split wide pages**: shows a page that holds two pages side by side as two halves.
- **Zoom**: pinch with two fingers, then drag to move around.
- Use the slider in the menu to jump to any page, or switch to **Scroll** to read continuously.

## 7. Continuing on another device {#s7}

Devices that use the same storage (the same Google account or the same NAS) share reading positions and bookmarks.

- When you open a book that you read further on another device, you see **"You read further on … · Go"**. Tap **Go** to jump there.
- Positions saved while offline stay on the device and sync automatically once you're connected again.
- Downloaded books can be read in airplane mode.
- If you delete a book from the device and download it again, it still opens where you left off.

Ieodam recognizes a book by the **contents of the file**. The same file continues even under a different name, while an edited file counts as a different book.

## 8. Connecting a NAS {#s8}

Ieodam uses the NAS's **WebDAV over HTTPS** (secure connections only).

### On the NAS

- **QNAP**: Control Panel → Network & File Services → turn on WebDAV. Also enable user home folders (Control Panel → Privilege → Users → Home Folder).
- **Synology**: install **WebDAV Server** from Package Center and enable HTTPS (default port 5006). Turn on **user home service** under Control Panel → User & Group → Advanced.
- A **regular account** is safer than the admin account.

### In the app

Go to **NAS library → ⚙ Library storage → NAS settings** (or "Connect a NAS" in the first-run guide):

- **Home address**: the NAS's local IP (e.g. `192.168.0.10`) and **Port** (e.g. `5006`).
- **Outside address (optional)**: to read away from home (see below).
- **Username, Password**: your NAS account. The password is kept only in the device's secure storage (such as the Keychain).
- **Library folder**: `Ieodam` under your home folder by default. Use **Change** to pick another folder.

Tap **Connect and save** to test each address.

### Trust the certificate?

If the NAS uses a certificate it made itself (self-signed), Ieodam asks **"Trust the NAS certificate?"** and shows its SHA-256 fingerprint. If it's your NAS, tap **Trust**. From then on it only connects while the NAS uses that certificate.

If you replace the NAS certificate, Ieodam asks again ("The NAS certificate … has changed"). If you changed it, trust it again; if not, cancel, because another device may be pretending to be your NAS. With a public certificate such as Let's Encrypt and its domain name as the address, it connects without asking.

### Reading away from home

- **⭐ Tailscale (recommended)**: install Tailscale on the NAS and this device, sign in with the same account, and enter the NAS's Tailscale address (`100.x.x.x` or `name.ts.net`) as the outside address. No router ports are opened, so it's the safest.
- **Domain or public IP**: you need to open the WebDAV port on your router. Your NAS becomes visible on the internet, so use a strong password, the NAS's access protection and two-factor authentication.

On home Wi-Fi Ieodam uses the home address, and elsewhere the outside address, automatically.

### Other WebDAV servers (Nextcloud, etc.)

Under **⚙ Library storage → Add storage**, you can put the full WebDAV path in the address, e.g. `https://myserver/remote.php/dav/files/username`.

### If it won't connect

When a connection fails, the app shows the reason and **How to fix**. Common cases:

| Message | Check |
| --- | --- |
| Couldn't find that address | Typos. Local IP at home, Tailscale address or domain outside |
| Can't reach that address right now | The NAS is on and on the same network. Outside, turn on Tailscale |
| That port refused the connection | Port number, and WebDAV (HTTPS) is on |
| That port doesn't seem to be HTTPS | You entered the HTTP port. Use the HTTPS port |
| The username or password is wrong | Upper/lower case, and the account may use WebDAV |
| The home folder (/home) isn't visible | Enable user home folders, or use another shared folder |
| No permission for that folder | Give this account read/write access to the shared folder |

## 9. Managing space on the device {#s9}

**⋯ → Manage downloads** in the library lists downloaded books and their sizes so you can delete them. You can select just the **Finished** books and delete them at once.

Books that are in storage still open where you left off when you download them again. Books marked "Not in storage" must be added again after deleting, so be careful with those.

## 10. FAQ {#s10}

**Do I need to sign up or pay?**
No. Ieodam has no account and no ads.

**Are my books or data sent to the developer?**
No. There is no developer server; the app only connects to your NAS or Google. See the [Privacy Policy](../../privacy/en/).

**Do I need a NAS?**
No. Use Google Drive, or read on one device without storage.

**My position doesn't carry over to another device.**
Check that both devices use **the same storage** (the same Google account or the same NAS library folder) and are online. Books are matched by file contents, so make sure you didn't edit one copy or add a different edition.

**Books I put in Google Drive don't appear.**
Ieodam can't see books you add directly on the Drive website. Upload them with [Upload books to Ieodam](../../upload/) instead ([section 3](#s3)).

**TXT text looks garbled.**
Ieodam handles UTF-8 and CP949 (EUC-KR). If it's still garbled, the file may use another encoding; save it as UTF-8 and add it again.

**It says my Google sign-in expired.**
Tap **Sign in again**. Positions read in the meantime stay on the device and upload after you sign in.

**How do I change the app language?**
**⋯ → Language** in the library: Korean, English, or the device setting.

---

Contact: [moonscstudio@gmail.com](mailto:moonscstudio@gmail.com)
