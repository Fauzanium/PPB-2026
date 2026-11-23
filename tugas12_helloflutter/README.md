# Tugas 12 - Hello World Flutter

<img src="./skrinsut.png" width=200>

implementasi Flutter menggunakan stateless widget. Saat dijalankan menampilkan halaman `Scaffold` berisi text `Hello World` di bagian tengah layar.

## Teknologi dan dependency

- Flutter SDK
- Dart SDK
- Package `material_ui` versi `^1.1.0`
- Dart SDK: `^3.14.0`


## Struktur kode

Kode utama aplikasi berada di:

```text
lib/main.dart
```



### 1. Import package

```dart
import 'package:material_ui/material_ui.dart';
```

Baris ini mengimport library `material_ui` beserta widget dan fungsi yang dibutuhkan oleh aplikasi.

### 2. Fungsi `main()`

```dart
void main() {
  runApp(const MainApp());
}
```

`main()` adalah titik awal eksekusi aplikasi Flutter.

- `runApp(...)` memasang widget yang diberikan sebagai root atau widget utama aplikasi.
- `const` menyatakan bahwa instance `MainApp` dapat dibuat sebagai nilai konstan.
- `MainApp()` adalah widget yang menjadi tampilan awal aplikasi.

### 3. Kelas `MainApp`

```dart
class MainApp extends StatelessWidget
```

`MainApp` merupakan subclass dari `StatelessWidget`, yaitu widget yang tidak menyimpan atau mengubah state secara internal.

```dart
const MainApp({super.key});
```

Constructor `const` digunakan untuk membuat widget secara efisien pada waktu kompilasi. Parameter `super.key` meneruskan `key` ke superclass `StatelessWidget`.

### 4. Method `build()`

```dart
@override
Widget build(BuildContext context)
```

Method `build()` wajib ada pada `StatelessWidget`. Method ini membangun dan mengembalikan susunan widget yang akan ditampilkan pada layar.

Parameter `context` berisi informasi lokasi widget dalam pohon widget Flutter.

### 5. `MaterialApp`

```dart
return const MaterialApp(
  home: Scaffold(...),
);
```

`MaterialApp` menyediakan konfigurasi dasar untuk aplikasi yang menggunakan Material Design, seperti navigasi, tema, dan halaman utama.

### 6. `Scaffold`

```dart
home: Scaffold(
  body: ...,
)
```

`Scaffold` menyediakan struktur dasar halaman Material, misalnya area `body`, AppBar, tombol, dan komponen navigasi.

Pada proyek ini, properti `body` digunakan untuk menentukan isi halaman.

### 7. `Center`

```dart
body: Center(child: Text('Hello World'))
```

`Center` adalah widget tata letak yang menempatkan satu widget anak tepat di tengah area yang tersedia.

### 8. `Text`

```dart
Text('Hello World')
```