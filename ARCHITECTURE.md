# Sistem Mimarisi ve Teknik Spesifikasyonlar

## 🏗️ Genel Mimari

```
┌─────────────────────────────────────────────────────────┐
│                    CREW CHANGE MANAGEMENT              │
│                   Gemi Personel Değişim Sistemi         │
└─────────────────────────────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
   ┌─────────┐        ┌─────────┐       ┌──────────┐
   │ CrewData│        │  Plan   │       │  Master  │
   │  Ana VT │        │Planlama │       │  Config  │
   │A2:H205  │        │ Dönem   │       │          │
   └────┬────┘        └────┬────┘       └──────────┘
        │                  │
        │  Filtre (12 Team)│
        │                  │
        ├──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
   ┌────────┐         ┌────────┐        ┌────────┐
   │  Off   │         │ StyOB  │        │   On   │
   │Sign-Off│         │Stay On │        │Sign-On │
   │        │         │ Board  │        │        │
   └────────┘         └────────┘        └────────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                    ┌──────▼──────┐
                    │   StyHm     │
                    │  Stay Home  │
                    │ MAKRO TARAF.│
                    │  C9:C108    │
                    └─────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
   ┌────────┐         ┌────────┐        ┌────────┐
   │ Final  │         │   AI   │        │ Raporlar
   │ Nihai  │         │ Analiz │        │         │
   │ Crew   │         │Formüller        │         │
   └────────┘         └────────┘        └────────┘
```

## 📊 Veri Akış Diagramı

### 1. Makro Çalıştırma Akışı

```
START
  ↓
[Performance On] - Screen Updating, Calculation, Events pasif
  ↓
[StyHm C9:C108 Temizle]
  ↓
[CrewData H2:H205 Oku] → Dictionary'ye Ekipleri Yükle
  ↓
[CrewData A2:A205 Oku] → Personel İsimlerini Al
  ↓
[Her Personel İçin Loop]
  ├─ StyOB'de Mi Kontrol Et
  ├─ On'de Mi Kontrol Et
  ├─ Her İkisinde Yoksa → StyHm'e Yaz
  └─ Counter Artır
  ↓
[Performance Off] - Screen Updating, Calculation, Events aktif
  ↓
[MsgBox: "X kadar personel evde kalmaya devam ediyor."]
  ↓
END
```

### 2. Formül Mantığı (AI Sayfası)

```
CREW DATA
    ↓
[Team Filter] → 12 Team Kontrolü
    ↓
[StyOB Lookup] → Gemide Kalmaya Devam Ediyor Mu?
    ↓
[On Lookup] → Gemiye Yeni Gelecek Mi?
    ↓
[IF Both = FALSE] → Stay Home
    ↓
[Result] → AI Sayfasında Listeleme
```

## 🗂️ Çalışma Sayfaları Detayı

### CREWDATA (Ana Veri Tabanı)
**Aralık**: A1:H205

| Sütun | Başlık | Veri Türü | Zorunlu | Açıklama |
|-------|--------|-----------|---------|----------|
| A | Personel ID | Text | ✓ | Şirket Personel Kodu |
| B | Adı Soyadı | Text | ✓ | Tam Ad ve Soyad |
| C | Rütbe/Görev | Text | ✓ | Master, Chief, 2nd Mühendis vb. |
| D | Uzmanlık | Text | ✓ | Makinist, Gemi Mühendisi vb. |
| E | Telefon | Text | - | İletişim Bilgisi |
| F | E-mail | Text | - | İletişim Bilgisi |
| G | Kontrat Başlangıç | Date | - | Mevcut Kontrat Tarihi |
| H | Ekip Adı | Text | ✓ | Mar-1A, Sis-1B vb. |

**Geçerli Ekipler**:
- Mar-1A, Sis-1A, SisYb-1A
- Mar-2A, Sis-2A, SisYb-2A
- Mar-1B, Sis-1B, SisYb-1B
- Mar-2B, Sis-2B, SisYb-2B

### PLAN (Planlama Dönemi)
**Başlık Satırları**: 1-8 (Dönemi Tanımlayan Meta Bilgiler)
**Veri Aralığı**: A9 ve sonrası

| Sütun | Başlık | Açıklama |
|-------|--------|----------|
| A | Gemi Adı | Geminin İsmi |
| B | Dönem Tarihi | Değişim Dönemi |
| C | Toplam Crew | Toplam Personel Sayısı |

### OFF (Sign-Off Personeli)
**Başlık Satırları**: 1-8
**Veri Aralığı**: A9:H108

| Sütun | Başlık | Açıklama |
|-------|--------|----------|
| A | Personel ID | Sign-Off Yapacak Personel |
| B | Adı Soyadı | İsim |
| C | Rütbe/Görev | Rütbe |
| D | Sign-Off Tarihi | Ayrılış Tarihi |
| E | Kontrat Bitiş Tarihi | Kontrat Bitiş |
| F | Sebep | Ayrılış Sebebi |
| G | Not | Ek Açıklamalar |
| H | Onay Durumu | Onaylanmış/Bekleniyor |

### STYOB (Stay On Board Personeli)
**Başlık Satırları**: 1-8
**Veri Aralığı**: A9:H108

| Sütun | Başlık | Açıklama |
|-------|--------|----------|
| A | Personel ID | Gemide Kalacak Personel |
| B | Adı Soyadı | İsim |
| C | Rütbe/Görev | Rütbe |
| D | Mevcut Kontrat Başlangıcı | Başlangıç Tarihi |
| E | Kontrat Bitişi | Bitiş Tarihi |
| F | Uzatma Süresi (Gün) | Ek Süresi |
| G | Yeni Bitiş Tarihi | Yeni Bitiş |
| H | Yorum | Notlar |

### ON (Sign-On Personeli)
**Başlık Satırları**: 1-8
**Veri Aralığı**: A9:H108

| Sütun | Başlık | Açıklama |
|-------|--------|----------|
| A | Personel ID | Gemiye Gelecek Personel |
| B | Adı Soyadı | İsim |
| C | Rütbe/Görev | Rütbe |
| D | Sign-On Tarihi | Gemiş Başlangıç Tarihi |
| E | Kontrat Bitiş Tarihi | Kontrat Bitiş |
| F | Konum | Kamp, Havalimanında vb. |
| G | Geliş Şekli | Uçak, Gemi vb. |
| H | Not | Ek Açıklamalar |

### STYHM (Stay Home Personeli) ⚠️ MAKRO TARAFINDAN DOLDURULUR
**Başlık Satırları**: 1-8
**Makro Temizleme Aralığı**: C9:C108

| Sütun | Başlık | Açıklama |
|-------|--------|----------|
| A | Not | Bilgi Metni |
| B | Boş | Ayırıcı |
| C | Adı Soyadı | MAKRO TARAFINDAN YAZILIR |

**Makro Kuralları**:
- Sadece C9:C108 temizlenir
- A1:B8 dokunulmaz
- Personel, CrewData'da olmalı ve seçili ekiplerde olmalı
- Personel, StyOB'de OLMAMALI
- Personel, On'de OLMAMALI

### FINAL (Nihai Crew Listesi)
**Başlık Satırları**: 1-8
**Veri Aralığı**: A9:H108

**Formüller ile StyOB + On birleştirilir**

| Sütun | Başlık | Açıklama |
|-------|--------|----------|
| A | Personel ID | Finalin Personel |
| B | Adı Soyadı | İsim |
| C | Rütbe/Görev | Rütbe |
| D | Durum | StyOB veya On |
| E | Gemi Tarihi | Gemi'ye Başlama/Kalış Tarihi |
| F | Kontrat Bitiş | Kontrat Bitiş Tarihi |
| G | Ekip | Ekip Adı |
| H | Not | Notlar |

### AI (Analiz Sayfası)
**Dinamik Formüller ile Analiz**

```
Bölüm 1: Ekip Analizi (A1:F20)
├─ Ekip Adı
├─ Toplam Personel
├─ StyOB Sayısı
├─ On Sayısı
├─ StyHm Sayısı
└─ Değişim Oranı (%)

Bölüm 2: Stay Home Listesi (A25:D108)
├─ Sıra No
├─ Personel ID
├─ Adı Soyadı
└─ Ekip Adı

Bölüm 3: İstatistikler (I1:J20)
├─ Toplam Crew
├─ Sign-Off
├─ Sign-On
├─ Stay On Board
├─ Stay Home
└─ Boş Pozisyon
```

## 🔧 VBA Makro Yapısı

### Ana Makro: `UpdateStayHome()`

```vb
Sub UpdateStayHome()
    ' Performans Ayarları
    ' Dictionary'ler Oluştur
    ' StyHm Temizle (C9:C108)
    ' CrewData Oku → Dictionary Doldur
    ' StyOB Oku → Dictionary Doldur
    ' On Oku → Dictionary Doldur
    ' Loop: CrewData'daki Her Personel
    '   - Ekip Kontrolü (12 Team)
    '   - StyOB Kontrolü
    '   - On Kontrolü
    '   - Eğer Her İkisinde Yoksa → StyHm'e Yaz
    ' Performans Geri Yükle
    ' Mesaj Göster
End Sub
```

### Yardımcı Fonksiyonlar

```vb
Function IsValidTeam(teamName As String) As Boolean
    ' 12 Team içinde mi kontrolü

Function ReadToDict(sheetName As String, colIndex As Long) As Object
    ' Sütunu Dictionary'ye oku (Trim + Lowercase)

Function WriteToStyHm(personelAdı As String) As Boolean
    ' StyHm'e veri yaz
```

## 📈 Performans Optimizasyonu

### Teknik Uygulamalar

```vb
Application.ScreenUpdating = False      ' Ekran Güncelleme Kapalı
Application.Calculation = xlCalculationManual  ' Manuel Hesaplama
Application.EnableEvents = False        ' Olaylar Kapalı

' ... İşlemler ...

Application.ScreenUpdating = True
Application.Calculation = xlCalculationAutomatic
Application.EnableEvents = True
Application.Calculate
```

### Dictionary Kullanımı

```vb
Set dictStyOB = CreateObject("Scripting.Dictionary")
dictStyOB.Add Trim(LCase(personelAdı)), True

' Arama:
If dictStyOB.Exists(Trim(LCase(checkAdı))) Then
    ' Bulundu
Else
    ' Bulunmadı
End If
```

### Veri Hacmi Tahminleri

| İşlem | Veri Hacmi | Süre |
|-------|-----------|------|
| CrewData Okuma | 200+ Kayıt | < 100ms |
| Dictionary Oluşturma | 100+ Ekip | < 50ms |
| StyOB/On Taraması | 200+ Kayıt | < 100ms |
| StyHm Yazma | 100-150 Kayıt | < 500ms |
| **Toplam Süre** | - | **< 2 saniye** |

## 🛡️ Hata Yönetimi

### Case-Insensitive Karşılaştırma

```vb
' Yanlış:
If personelAdı = stayObAdı Then

' Doğru:
If Trim(LCase(personelAdı)) = Trim(LCase(stayObAdı)) Then
```

### Trim Uygulaması

```vb
' Tüm okumalarda:
personelAdı = Trim(sourceCell.Value)
```

### Try-Catch Benzeri Hata Yönetimi

```vb
On Error Resume Next
' İşlem
If Err.Number <> 0 Then
    MsgBox "Hata: " & Err.Description
    ' Geri Al
End If
On Error GoTo 0
```

## 📋 Kontrol Listeleri

### Makro Çalıştırma Öncesi
- [ ] CrewData'ya tüm veriler girdi mi?
- [ ] Off, StyOB, On sayfaları doldu mu?
- [ ] H sütununda ekip isimleri doğru mu?
- [ ] İsimler boşluksuz ve tutarlı mı?

### Makro Çalıştırma Sonrası
- [ ] StyHm'de beklenen sayıda personel var mı?
- [ ] Final sayfasında toplam veri doğru mu?
- [ ] AI'daki istatistikler tutarlı mı?

---

**Teknik Seviye**: İleri (Advanced)  
**VBA Karmaşıklığı**: Orta-Yüksek  
**Formül Karmaşıklığı**: Orta  
**Performans Kritik Seviyeleri**: Yüksek
