<p align="center">
  <img src="app/src/main/ic_launcher-playstore.png" alt="Overload Tracker logosu" width="120">
</p>

<h1 align="center">Overload Tracker</h1>

<p align="center">
  Antrenman programlarını yönetmek, set ve tekrarları kaydetmek için geliştirilmiş Android uygulaması.
</p>

## Proje Hakkında

*Progressive overload*, kaldırılan ağırlığı veya tekrar sayısını zaman içinde kademeli olarak artırma prensibidir. Bunu uygulayabilmek için önceki antrenmanlarda ne yapıldığını bilmek gerekir.

Overload Tracker bu kayıtları tek yerde toplar. Hesap açmayı gerektirmez, internet izni istemez; antrenman verileri cihazdaki yerel veritabanında tutulur.

## Özellikler

- **Ana ekran:** Son 7 günün toplam hacmi (ağırlık × tekrar) ve son antrenman tarihi
- **Antrenman kaydı:** Program seçimi, set ekleme ve silme, ağırlık ve tekrar girişi
- **Yarım kalan antrenmanlar:** Geri çıkıldığında girilen setler kaydedilir, antrenmana sonradan devam edilebilir
- **Geçmiş:** Aktif ve tamamlanmış antrenmanlar için ayrı sekmeler
- **Program yönetimi:** Program oluşturma ve silme; hareket ekleme, düzenleme, silme ve sürükleyerek sıralama
- **Hareket detayları:** Hedef kaslar, uygulama adımları ve kas grubu görselleştirmesi
- **Hazır programlar:** İlk açılışta Push, Pull, Lower ve Upper programları yüklü gelir

## Teknolojiler

| Alan | Teknoloji |
|---|---|
| Dil | Kotlin |
| Arayüz | Jetpack Compose, Material 3 |
| Mimari | ViewModel, StateFlow, tek yönlü veri akışı |
| Veritabanı | Room (SQLite), KSP |
| Asenkron işlemler | Kotlin Coroutines, Flow |
| Navigasyon | Navigation Compose, tip güvenli rotalar |

## Mimari

```text
Compose ekranları  ──►  WorkoutViewModel  ──►  WorkoutDao  ──►  Room (SQLite)
        ▲                      │   ▲                │
        └────── StateFlow ─────┘   └───── Flow ─────┘
```

Program ve antrenman listeleri veritabanından `Flow` ile izlenir. Bir kayıt değiştiğinde ilgili ekranlar kendiliğinden güncellenir.

```text
app/src/main/java/com/example/overloadtracker/
├── MainActivity.kt    # Veritabanı ve ViewModel kurulumu
├── data/              # Entity'ler, DAO, veritabanı ve migration'lar
└── ui/                # Ekranlar, navigasyon, ViewModel ve tema
```

## Kurulum

**Gereksinimler:** Android SDK 36.1, JDK 21 ve projedeki Android Gradle Plugin 9.2.1'i destekleyen bir Android Studio sürümü. Uygulama Android 8.0 (API 26) ve üzerinde çalışır.

```bash
git clone https://github.com/hzflora/overloadtracker.git
```

Projeyi Android Studio'da aç, Gradle senkronizasyonu tamamlandıktan sonra bir emülatör veya cihaz seçip çalıştır.

Komut satırından debug APK oluşturmak için:

```bash
sh gradlew assembleDebug
```

Windows'ta:

```bat
gradlew.bat assembleDebug
```

## Geliştirici

**Atakan MERGEN** · [GitHub](https://github.com/hzflora)
