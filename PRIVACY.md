# Privacy Policy for TabSlate

**Last Updated: June 5, 2026**

Your privacy is extremely important to us. This Privacy Policy describes how **TabSlate** (the "Extension") handles your data.

---

## 1. Information Collection and Use

**TabSlate does not collect, store, or transmit any of your personal data, note contents, or browsing history to any third-party servers.** 

All note contents and settings created inside the extension are stored and processed strictly within your personal environment:
1. **Local Storage**: Your notes are saved locally on your device using Chrome's extension local storage API (`chrome.storage.local`).
2. **Google Drive Sync**: If you choose to enable Google Drive synchronization, your notes are transmitted directly from the Extension in your browser to your personal Google Drive account. We do not use any middleman servers.

---

## 2. Google OAuth and Permissions

To enable synchronization, the Extension requests authorization to access Google Drive. Specifically, it requests the **Google Drive AppData folder scope** (`https://www.googleapis.com/auth/drive.appdata`):
* **Private Application Directory**: This scope allows the Extension to read and write files *only* in a special, hidden folder inside your Google Drive (`appDataFolder`).
* **No Access to Other Files**: TabSlate **cannot** see, edit, download, delete, or list any other files, folders, or documents stored in your Google Drive. 
* **User Info**: The extension requests access to display your account email address inside the settings menu solely to confirm which account is connected. We do not transmit or store this email address.

---

## 3. Chrome Extension Permissions

TabSlate requests the following permissions to function. Here is why they are needed:
* `"storage"`: Used to store your notes and theme settings locally on your computer.
* `"activeTab"`: Used to read the domain name (e.g., `github.com`) of the website currently active in your active tab. This is required to load and display the notes corresponding to that domain. TabSlate **does not** track or record your browsing history.
* `"identity"`: Used to authenticate with Google's OAuth2 servers to retrieve sync tokens.

---

## 4. Third-Party Services

When Google Drive sync is active, your browser interacts directly with Google's API servers. Please refer to the [Google Privacy Policy](https://policies.google.com/privacy) for details on how Google handles your credentials and cloud storage data.

---

## 5. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Any changes will be reflected by updating the "Last Updated" date at the top of this document.

---

## 6. Contact Us

If you have any questions or suggestions about this Privacy Policy, please contact us.
