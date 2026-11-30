# Student Dashboard App

## Deskripsi Aplikasi

Student Dashboard adalah aplikasi Android yang dibangun menggunakan ekosistem flutter untuk menampilkan informasi profil mahasiswa, statistik akademik, serta interaksi state management sederhana.

<img src="./img.png" width="200">

## Fitur Utama dan Tampilan UI

### 1. Profil Mahasiswa
Fitur profil mahasiswa menampilkan informasi identitas lengkap seperti nama dan program studi, dengan menggunakan foto profil personal **my.jpg** yang dimuat melalui asset lokal aplikasi.

Potongan kode konfigurasi asset pada **pubspec.yaml**:

```yaml
flutter:
  uses-material-design: true
  assets:
    - my.jpg
```

Potongan kode implementasi **CircleAvatar** dengan **AssetImage**:

```dart
const CircleAvatar(
  radius: 42,
  backgroundColor: Colors.white,
  backgroundImage: AssetImage('my.jpg'),
),
```

### 2. Counter Interaktif dan Favorit
Fitur interaktif yang memungkinkan pengguna menambah nilai counter secara dinamis serta mengubah status favorit menggunakan stateful widget.

[IMAGE PLACEHOLDER: Bagian Counter Interaktif dan Tombol Favorit]

Potongan kode state management pada **main.dart**:

```dart
class StudentDashboard extends StatefulWidget {
  const StudentDashboard({super.key});

  @override
  State<StudentDashboard> createState() => _StudentDashboardState();
}

class _StudentDashboardState extends State<StudentDashboard> {
  int counter = 0;
  bool isFavorite = false;

  void incrementCounter() {
    setState(() {
      counter++;
    });
  }

  void toggleFavorite() {
    setState(() {
      isFavorite = !isFavorite;
    });
  }
}
```
