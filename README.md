# 📡 LinkUp

**LinkUp** is a production-ready Flutter app for **peer-to-peer (P2P) chat and file sharing** over Wi-Fi Direct.  
No internet required — just connect locally, chat, and share files instantly within ~100 meters.

---

## ✨ Features

- 📡 **Wi-Fi Direct peer discovery** (Zapya-style device list)  
- 💬 **Real-time chat** with multiple peers  
- 📩 **Message delivery receipts & retries** (double-tick like WhatsApp)  
- 📂 **File transfer with progress tracking** (upload/download)  
- 🔄 **Auto reconnect** with exponential backoff  
- 📜 **Persistent chat history** (Hive local storage)  
- 🌱 **State management with Riverpod** (clean architecture)  
- 🎨 **Modern UI** with status banner, animations, and dark mode  

---

lib/
├── features/
│ ├── chat/ # Chat screens, widgets
│ ├── peers/ # Peer discovery & connections
│ └── transfer/ # File transfer UI
├── services/ # Socket, Wi-Fi Direct services
├── providers/ # Riverpod providers
├── models/ # Message, Peer, File models
└── utils/ # Helpers & constants



- **Riverpod** → predictable state management  
- **Socket layer** → handles messages + file chunks  
- **Hive** → stores chat history & metadata  

---

## 🚀 Getting Started

### Prerequisites
- Flutter **3.22+**
- Dart **3.4+**
- Android device with **Wi-Fi Direct (Hotspot/P2P)** support  
  (iOS may require AirDrop-like APIs)

### Installation

```bash
# Clone the repo
git clone https://github.com/your-username/linkup.git
cd linkup

# Install dependencies
flutter pub get

# Run on device
flutter run



🔮 Roadmap

 End-to-end encryption (E2EE)

 Pause/resume file transfer

 Background services (chat & transfer even if app closed)

 Group chat & media previews
## 🏗️ Architecture


👨‍💻 Author

Muhammad Qasim
🚀 Building modern apps with Flutter + Riverpod

