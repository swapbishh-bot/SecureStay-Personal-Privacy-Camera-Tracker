# SecureStay-Personal-Privacy-Camera-Tracker
SecureStay is a mobile application designed to empower users by identifying unauthorized surveillance devices in their immediate environment. By combining network analysis with hardware sensor data, it provides a comprehensive privacy check for travelers and professionals.
🚀 Key Features
• Network Guard: Scans local Wi-Fi networks to identify suspicious IoT devices and known camera MAC addresses.
• EMF Detection: Utilizes the device's magnetometer to detect electromagnetic signatures emitted by hidden electronic components.
• Real-Time Proximity UI: An intuitive "Hot/Cold" interface that guides users toward potential hidden devices.
• Cloud Signatures: Syncs with a Firebase backend to stay updated with the latest device fingerprints and hardware signatures.
🛠 Tech Stack
• Framework: Flutter (Dart)
• Backend: Firebase (Real-time Database & Authentication)
• Hardware Integration: Core Magnetometer API, LAN Scanning Libraries
• Concurrency: Asynchronous multi-threading for optimized network discovery
📸 How It Works
1. Passive Scan: The app identifies all devices connected to the current Wi-Fi.
2. Analysis: Cross-references device OUIs and open ports against a database of known smart camera profiles.
3. Active Scan: Users can move their phone near suspicious areas (smoke detectors, mirrors) to detect electromagnetic interference.
