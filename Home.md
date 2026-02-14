# 🛠 Technical Architecture

Cipher is built on a **Peer-to-Peer (P2P)** architecture. Unlike WhatsApp or Telegram, there is no central server. One phone *becomes* the server, and the other *becomes* the client.



---

## 🛰 The Networking Protocol (Socket Handshake)
To ensure messages aren't lost or corrupted, Cipher uses a custom **TLD (Type-Length-Data)** protocol over TCP Sockets.

### Message Structure:
When you send a message, the data is packed into a byte stream in this specific order:
1. **Int (4 bytes):** The Message Type (`1` for Text, `2` for Image).
2. **Int (4 bytes):** The Length of the payload.
3. **Payload (Variable):** The actual message string or image bytes.

> **Why this matters:** Without the "Length" header, the receiver's socket wouldn't know when a photo ends and the next text begins, leading to app crashes.



---

## ⚡️ Foreground Service & WakeLocks
Android is very aggressive about killing apps to save battery. To prevent your chat from disconnecting when the screen turns off, Cipher implements:
* **Foreground Service:** Keeps the Socket alive with a persistent notification.
* **Service Type:** `connectedDevice` (Required for Android 14+ compatibility).

---

## 🎨 UI & State Management
* **ViewBinding:** For type-safe access to UI components.
* **Handler/Looper:** Bridges the gap between the background Networking Thread and the Main (UI) Thread.
* **RecyclerView Multi-ViewType:** Dynamically switches between `item_left` and `item_right` based on whether the message is yours or received.

---

## 🔒 Security (GPL v3)
As an open-source project, Cipher encourages transparency. By using the **GPL v3 License**, we ensure that Cipher remains free and that any improvements made by the community are also shared back with the public.