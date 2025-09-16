📌 Deskripsi

Service backend untuk mengatur dan mengirimkan notifikasi transaksi, laporan, maupun aktivitas user.

⚙️ Tech Stack

Node.js (Express)

🔗 Integrasi

Digunakan oleh fe-notif-mm.

Bisa mengirim event real-time via WebSocket.

📝 Catatan

Perlu queue system (RabbitMQ/Kafka) agar notif tidak hilang.

Gunakan event-driven approach untuk integrasi dengan transaksi.

🏗 Arsitektur

Microservices: expose REST API + WebSocket/SSE.