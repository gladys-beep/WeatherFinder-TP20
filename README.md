# 🌦️ WeatherFinder — TP20 (AP26) Belajar Praktik

WeatherFinder adalah aplikasi pencarian cuaca real-time berbasis React Native dan Expo. Aplikasi ini dibuat untuk mendemonstrasikan penggunaan `useEffect`, debounce, pengelolaan state, dan integrasi API menggunakan Open-Meteo.

## ✨ Fitur Aplikasi

- Mencari informasi cuaca berdasarkan nama kota.
- Debounce 500 ms untuk mengurangi request API.
- Menampilkan kondisi cuaca saat ini.
- Menampilkan suhu dalam satuan Celsius.
- Menampilkan kecepatan dan arah angin.
- Menampilkan informasi siang dan malam.
- Menampilkan suhu minimum dan maksimum harian.
- Menangani empat kondisi UI: Empty, Loading, Error, dan Success.

## 🌡️ Fitur Level 2

1. **Wind Information:** Menampilkan kecepatan dan arah angin.
2. **Day/Night Indicator:** Menampilkan kondisi siang atau malam menggunakan data `is_day`.
3. **Daily Temperature:** Menampilkan suhu minimum dan maksimum harian.

## 🔌 API yang Digunakan

Aplikasi menggunakan Open-Meteo API:

- Geocoding API: mencari koordinat berdasarkan nama kota.
- Forecast API: mengambil informasi cuaca berdasarkan koordinat.

API dapat digunakan tanpa API key.

## 🧠 Konsep React yang Digunakan

- `useState` untuk mengelola state aplikasi.
- `useEffect` dengan dependency array `[searchInput]`.
- Debounce menggunakan `setTimeout` dan `clearTimeout`.
- `AbortController` untuk membatalkan request ketika effect dibersihkan.
- Conditional rendering untuk menampilkan kondisi UI.
- Fetch API untuk mengambil data cuaca.

## 🚀 Cara Menjalankan Aplikasi

1. Clone repository:

   ```bash
   git clone https://github.com/USERNAME/WeatherFinder-TP20.git
   ```

2. Masuk ke folder project:

   ```bash
   cd WeatherFinder-TP20
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Jalankan aplikasi:

   ```bash
   npx expo start
   ```

5. Scan QR code menggunakan Expo Go.

## 📱 Expo Snack

[Klik di sini untuk mencoba WeatherFinder di Expo Snack](https://snack.expo.dev/@gladys_expo/weather-finder)

## 📸 Screenshot Aplikasi

Screenshot aplikasi akan ditambahkan pada folder `screenshots`.

- Empty State
  <img width="1178" height="855" alt="empty" src="https://github.com/user-attachments/assets/59e2bc45-8ab7-403b-b291-1e4e1ea2e65f" />
- Loading State
  <img width="1178" height="975" alt="loading" src="https://github.com/user-attachments/assets/ad29f7e8-5dc9-4ede-89ff-206030043fc5" />
- Success State
  <img width="738" height="1600" alt="success" src="https://github.com/user-attachments/assets/0164b5f7-861b-43f9-8fdb-59c4c8ea01a7" />
- Error State
  <img width="1178" height="941" alt="error" src="https://github.com/user-attachments/assets/0ca33e8f-cabe-4211-922c-82a624435e5f" />

## Link Google Docs TP20
https://docs.google.com/document/d/1wxN9q-mopkQoSFBgcRfqXi-q6gsovppW7u1H-mj1Fz8/edit?usp=sharing

## 👩‍💻 Author

- Nama: Gladys Huang
- NIM: 253303620001
- Universitas: Universitas Prima Indonesia

---

Dibuat untuk memenuhi tugas TP20 (AP26) Belajar Praktik.
