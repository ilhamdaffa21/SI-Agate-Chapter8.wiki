# |Technical Design Document|
# Incremental Game

# Content Version History
|    Time   | Ver |     Author     | Changes/improvement |
| --------- | --- | -------------- | ------------------- |
|04-10-2021 | 0.0 | Ilham M. Daffa |   Initial Document  |

# Table of Contect
* [Technical Design Document](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#technical-design-document)
* [Incremental Game](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#incremental-game)
* [Content Version History](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#content-version-history)
* [Table of Content](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#table-of-contect)
* [1. Introduction](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#1-introduction)
  * [1. 1. Purpose & Objective](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#1-1-purpose--objective)
  * [1. 2. Project Scope](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#1-2-project-scope)
* [2. Technical Overview](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#2-technical-overview)
  * [2. 1. Target System Requirements](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#2-1-target-system-requirements)
  * [2. 2. Tools Used](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#2-2-tools-used)
  * [2. 3. Engines & Middleware](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#2-3-engines--middleware)
  * [2. 4. File Format](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#2-4-file-format)
  * [2. 5. Technical Code](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#2-5-technical-code)
* [3. Technical Feature](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-technical-feature)
  * [3. 1. Unlock Resource](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-1-unlock-resource)
    * [3. 1. 1. Active/Deactive Game Object](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-1-1-activedeactive-game-object)
    * [3. 1. 2. Selected Implementation](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-1-2-selected-implementation)
  * [3. 2. Upgrade Level Resource](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-2-upgrade-level-resource)
    * [3. 2. 1. Property with Private Access](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-2-1-property-with-private-access)
    * [3. 2. 2. Selected Implementation](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-2-2-selected-implementation)
  * [3. 3. Auto Collect Gold](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-3-auto-collect-gold)
    * [3. 3. 1. Game Manager](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-3-1-game-manager)
    * [3. 3. 2. Selected Implementation](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-3-2-selected-implementation)
  * [3. 4. Tap to Collect Gold](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-4-tap-collect-gold)
    * [3. 4. 1. Tap Area](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-4-1-tap-area)
    * [3. 4. 2. Selected Implementation](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-4-2-selected-implementation)
  * [3. 5. Achievement](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-5-achievement)
    * [3. 5. 1. Singleton Class](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-5-1-singleton-class)
    * [3. 5. 2. Selected Implementation](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-5-2-selected-implementation)
  * [3. 6. Local Save Game](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-6-local-save-game)
    * [3. 6. 1. PlayerPrefs](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-6-1-playerprefs)
    * [3. 6. 2. Manual File Save Game](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-6-2-manual-file-save-game)
    * [3. 6. 3. Selected Implementation](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-6-3-selected-implementation)
  * [3. 7. Cloud Save Game](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-7-cloud-save-game)
    * [3. 7. 1. Firebase](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-7-1-firebase)
    * [3. 7. 2. AWS S3 Bucket](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-7-2-aws-s3-bucket)
    * [3. 7. 3. Selected Implementation](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#3-7-3-selected-implementation)
* [4. Technical Design](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#4-technical-design)
  * [4. 1. Class Diagram](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#4-1-class-diagram)
  * [4. 2. Activity Diagram](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#4-2-activity-diagram)
* [5. Administrative Data](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#5-administrative-data)
  * [5. 1. Firebase](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#5-1-firebase)
* [6. Other Notes](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/wiki/_new#6-other-notes)

# 1. Introduction
Incremental Game adalah game _Idle Tapper_ dimana player diharuskan untuk meng-tap objek koin yang ada untuk mendapatkan koin tambahan selain dari koin yang otomatis didapatkan setiap detik. Game ini akan mengimplementasikan konsep _Singleton_ dalam _Object Oriented Programming_ (OOP).

## 1. 1. _Purpose & Objective_
Incremental Game ditargetkan untuk pemain kasual yang bertujuan untuk menghabiskan waktu luang saja. Game Incremental Game termasuk kedalam kategori _Idle Tapper_, jadi _player_ tidak butuh banyak melakukan aksi.  Game ini bertujuan untuk meng-_upgrade_ setiap _resource_ yang ada untuk meningkatkan _level_-nya dan mendapatkan _gold_ lebih banyak sesuai dari _level_ _resource_-nya.

## 1. 2. _Project Scope_
Pada game ini akan diimplementasikan fitur-fitur berikut:
* _Auto Collect Gold_ 
* _Tap to Collect Gold_
* _Unlock Resource_
* _Upgrade Level Resource_
* _Achievement_
* _Local Save Game_
* _Cloud Save Game_
# 2. _Technical Overview_
## 2. 1. _Target System Requirements_
* **Platform/OS:** Android 10, API 29
* **RAM:** 512MB
## 2. 2. _Tools Used_
| **Users** | **Tool**     | **Use** |
| ----- | -------- | --- |
| Prog  | Java SDK | jdk_v1.8.0_291 and jre_v1.8.0_291-b10 |
| Prog | Android SDK | Android SDK Build Tools 26 |
| Prog | Unity | 2018.3.3f1 |
| Prog | Firebase SDK | Firebase Unity SDK |
## 2. 3. _Engines & Middleware_
Game ini dibuat menggunakan Unity Game Engine (2D). Menggunakan fitur Canvas UI untuk memudahkan pengerjaan. Digunakan juga Firebase untuk fitur save cloud yang diakses dengan library Firebase Unity SDK.
## 2. 4. _File Format_
| | | |
| --- | --- | --- |
| Assets | .png | Gambar yang digunakan dalam game |
| Code Script | .cs | Game Script |
## 2. 5. _Technical Code_
| | |
| --- | --- |
| Platform | Android Mobile |
| Programming Language | C# | 
# 3. _Technical Feature_
## 3. 1. _Unlock Resource_
Ada 4 Resource didalam game ini, yaitu:
* Click
* Pegawai Magang
* Pegawai Tetap
* Manager

Resource Click akan dibuka saat permainan bermulai, sedangkan resource lainnya harus di-unlock sesuai harga unlock-nya dan harganya akan bertambah setiap level-nya bertambah.
### 3. 1. 1. _Active/Deactive Game Object_
Resource Unlock Cost akan ter-unlock ketika game object resource unlock cost active.
### 3. 1. 2. _Selected Implementation_
Fitur Unlock Resource akan mengimplementasikan Active/Deactive Game Object karena lebih mudah dalam pengerjaannya.
## 3. 2. _Upgrade Level Resource_
Setiap resource dapat diupgrade level-nya sehingga mengakibatkan gold yang kita dapatkan lebih banyak sesuai level resource-nya
### 3. 2. 1. _Property with Private Access_
Setiap peningkatan level resource akan disimpan didalam property dari masing-masing resource dengan hak akses private. Jadi, setiap button “Upgrade” di-tap, maka level akan dinaikkan satu.
### 3. 2. 2. _Selected Implementation_
Fitur Upgrade Level Resource akan mengimplementasikan Private Property karena lebih mudah dalam pengerjaannya.
## 3. 3. _Auto Collect Gold_
Gold akan otomatis ditambahkan setiap detik tanpa harus tap untuk collect, tetapi hanya mendapatkan 10% dari gold yang sebenarnya ketika di-tap.
### 3. 3. 1. _Game Manager_
Fungsi auto collect gold akan dieksekusi Game Manager setiap detik. Dalam fungsi tersebut terdapat fungsi yang berisi hitungan jumlah gold yang didapat.
### 3. 3. 2. _Selected Implementation_
Game Manager dipilih karena property total gold memiliki akses private sehingga harus dilakukan di dalam Game Manager.
## 3. 4. _Tap Collect Gold_
Player dapat melakukan tap ikon gold untuk mendapatkan gold lebih banyak. Banyaknya gold yang didapatkan tergantung total output gold dari setiap resource yang ter-unlock.
### 3. 4. 1. _Tap Area_
Membuat game object Tap Area dan sesuaikan dengan area yang dapat di-tap oleh player beserta tambahkan event listener onPointDown untuk mendapatkan gold.
### 3. 4. 2. _Selected Implementation_
Tap Area dipilih karena lebih akurat dan lebih simpel dalam pengimplementasiannya.
## 3. 5. _Achievement_
Ketika player meng-unlock resource baru, akan ditampilkan Achievement.
### 3. 5. 1. _Singleton Class_
Singleton untuk meng-handle player ketika unlock resource baru.
### 3. 5. 2. _Selected Implementation_
Menggunakan Singleton Class karena hanya menggunakan satu instance saja.
## 3. 6. _Local Save Game_
Ketika player keluar game, progress tidak akan ter-reset karena ada sebuah file save game.
### 3. 6. 1. _PlayerPrefs_
PlayerPrefs fitur yang didukung Unity untuk menyimpan save game.
### 3. 6. 2. _Manual File Save Game_
Membuat file save game secara manual.
### 3. 6. 3. _Selected Implementation_
PlayerPrefs dipilih karena sudah didukung oleh Unity. Pengerjaannya juga cepat dan mudah.
## 3. 7. _Cloud Save Game_
Progress game akan dikirim ke server cloud yang kita pilih.
### 3. 7. 1. _Firebase_
Progress game akan dikirim ke Storage Firebase. Pengimplementasian ini memerlukan Firebase Unity SDK.
### 3. 7. 2. _AWS S3 Bucket_
Progress game akan dikirim ke Cloud Storage Amazon S3 Bucket
### 3. 7. 3. _Selected Implementation_
Karena Firebase sudah didesain untuk digunakan pada aplikasi mobile dan juga pengerjaannya cukup simpel, maka Firebase dipilih sebagai tempat Cloud Storage untuk game Incremental Game.
# 4. _Technical Design_
## 4. 1. _Class Diagram_
![clssdgrm](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/blob/main/wikiimages/UMKMpng.png)
## 4. 2. _Activity Diagram_
![actdrg](https://github.com/ilhamdaffa21/SI-Agate-Chapter8/blob/main/wikiimages/ACTDRG.png)
# 5. _Administrative Data_
## 5. 1. _Firebase_
send email to [me](ahuhi@gmail.com) for information
# 6. _Other Notes_
Latihan membuat TDD