
# NDS203 TCP Chat App - Assignment 2

## Author: Phung Linh Chuong
## Year: 2025
## Subject: Networking and Database Systems (NDS203)
## Assignment: TCP Chat App Enhancement (Assessment 2)

---

## 🔧 Features Implemented

### ✅ Username System
- Users must register with `!username YourName`
- Only unique usernames allowed
- Duplicate usernames will be rejected and the client is disconnected
- Users can change their name with `!user NewName`
- Other clients see: `OldName is now known as NewName`

### 💬 Messaging
- Messages are broadcast to all clients with the sender's username
- Uses RichTextBox for displaying messages
- Private messaging with `!whisper Username Message`
  - Only the sender and recipient see the message
  - Host will NOT log private whispers

### 🧠 Special Commands
| Command        | Description |
|----------------|-------------|
| `!commands`    | Lists all supported commands |
| `!who`         | Displays all connected usernames |
| `!about`       | Shows app creator and context |
| `!whisper`     | Sends a private message to a user |
| `!joke`        | Replies with a random programming joke |

### 🔐 Moderator System
- Server can promote users with `!mod Username`
- Repeating the command demotes them
- Moderators can use `!kick Username` to remove clients
- `!mods` lists all current moderators
- Moderators are announced when promoted/demoted

### 🛠 Technical Details
- C# with Windows Forms (WinForms)
- TCP sockets (System.Net.Sockets)
- Multithreading for handling multiple clients
- Commands parsed and routed on the server

### 📁 Project Files
- `TCPChatServer.cs` – Complete server logic with all enhancements
- `TCPChatClient.cs` – Client logic (unchanged)
- `ClientSocket.cs` – Model for client state
- `Form1.cs`, `Form1.Designer.cs` – Windows Forms UI
- `NDS203_TCPChat_Testing_Checklist.pdf` – Feature test checklist

---

## 🚀 How to Use
1. Build and run the application in Visual Studio
2. Choose **Host** mode and enter a port (e.g. 5000)
3. Open another instance and choose **Join**, entering:
   - Server IP: 127.0.0.1
   - Server Port: 5000
   - My Port: 6000+ (unique)
4. Type `!username YourName` to register
5. Start chatting!

---

## ✅ Submission Package Includes:
- Complete source code with all enhancements
- Testing checklist (PDF)
- This README

---

### 📘 Created for: Torrens University Australia
