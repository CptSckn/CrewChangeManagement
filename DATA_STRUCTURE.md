# Detaylı Veri Yapısı ve Tablo Tanımları

## 📊 Tüm Sayfalar İçin Standart Başlık Yapısı

### Başlık Satırları (1-8)

```
Satır 1: [Sayfa Başlığı - Birleştirilmiş A1:H1]
Satır 2: [Alt Başlık / Dönem Bilgisi]
Satır 3: [Boş - Ayırıcı]
Satır 4-8: [Meta Bilgiler Tablosu]
         A: Gemi Adı        B: [Geminin Adı]
         A: Dönem           B: [Başlangıç - Bitiş Tarihi]
         A: Toplam Pozisyon B: [Sayı]
         A: Güncelleme Tarihi B: =TODAY()
         A: Oluşturan       B: [Ad Soyad]
Satır 9: [BAŞLIK SATIRI - Kalın, Renkli]
```

### Standart Başlık Satırı Formatı
- **Yazı**: Kalın (Bold)
- **Renk**: Koyu Mavi (#1F4E78) veya Gri (#4472C4)
- **Metin Rengi**: Beyaz
- **Hizalama**: Orta (Center)
- **Yükseklik**: 25pt

---

## 1️⃣ CREWDATA Sayfası (Ana Veri Tabanı)

### Genel Bilgiler
- **Başlık**: Ship Crew Database / Gemi Personel Veritabanı
- **Veri Aralığı**: A2:H205 (204 Kayıt Kapasitesi)
- **Amaç**: Tüm aktif şirket personelinin merkezi veritabanı
- **Güncelleme Sıklığı**: Aylık/İhtiyaca Göre

### Sütun Tanımları

#### A - Personel ID
```
Başlık: Personel ID
Veri Türü: Text
Format: EMP-XXXX (örn: EMP-0001)
Koşullar:
  ✓ Benzersiz (Unique)
  ✓ Zorunlu (Required)
  ✓ En az 4 karakter
Doğrulama: Data Validation - Custom
Örnek: EMP-0001, EMP-0152, EMP-0205
```

#### B - Adı Soyadı
```
Başlık: Full Name / Adı Soyadı
Veri Türü: Text
Format: [Ad] [Soyad]
Koşullar:
  ✓ Zorunlu (Required)
  ✓ Boşluksuz ve Tutarlı (Trim)
  ✓ Büyük Harf Başlangıç
Örnek: AHMET YILMAZ, MEHMET KAYA
```

#### C - Rütbe/Görev
```
Başlık: Rank / Position / Rütbe/Görev
Veri Türü: Text (Dropdown)
Koşullar:
  ✓ Zorunlu (Required)
Geçerli Değerler:
  - Master / Kaptan
  - Chief Officer / Birinci Gemi Mühendisi
  - 2nd Officer / İkinci Gemi Mühendisi
  - Chief Engineer / Birinci Mühendis
  - 2nd Engineer / İkinci Mühendis
  - 3rd Engineer / Üçüncü Mühendis
  - Bosun / Gemi Ustası
  - Able Seaman / Gemi Adamı
  - Deck Cadet / Gemi Kadetesi
  - Engine Cadet / Makine Kadetesi
  - Steward / Kabin Görevlisi
  - Cook / Aşçı
Doğrulama: Data Validation - List
```

#### D - Uzmanlık
```
Başlık: Specialty / Expertise / Uzmanlık
Veri Türü: Text (Dropdown)
Koşullar:
  ✓ Zorunlu (Required)
Geçerli Değerler:
  - Marine (Navigation)
  - Engine (Main Engine)
  - Electrical
  - Deck
  - Hydraulics
  - Safety
  - Environmental
Doğrulama: Data Validation - List
```

#### E - Telefon
```
Başlık: Phone / Telefon
Veri Türü: Text
Format: +90 5XX XXX XXXX
Koşullar:
  ✓ Opsiyonel
  ✓ Geçerli Format
Doğrulama: Data Validation - Custom Pattern
```

#### F - E-mail
```
Başlık: Email / E-posta
Veri Türü: Text
Format: name@company.com
Koşullar:
  ✓ Opsiyonel
  ✓ Geçerli Email Format
Doğrulama: Data Validation - Email
Örnek: ahmet.yilmaz@company.com
```

#### G - Kontrat Başlangıcı
```
Başlık: Contract Start Date / Kontrat Başlangıç
Veri Türü: Date
Format: DD.MM.YYYY
Koşullar:
  ✓ Opsiyonel
  ✓ Geçmiş Tarih İzni
Formül: (Boş bırakılabilir)
```

#### H - Ekip Adı ⭐ KRİTİK
```
Başlık: Team Name / Ekip Adı
Veri Türü: Text (Dropdown)
Koşullar:
  ✓ Zorunlu (Required)
  ✓ MAKRO TARAFINDAN KONTROL EDILIR
Geçerli Değerler (12 Ekip - SABIT):
  1. Mar-1A
  2. Sis-1A
  3. SisYb-1A
  4. Mar-2A
  5. Sis-2A
  6. SisYb-2A
  7. Mar-1B
  8. Sis-1B
  9. SisYb-1B
  10. Mar-2B
  11. Sis-2B
  12. SisYb-2B

Doğrulama: Data Validation - List (Sabit 12 Değer)
Not: Makro sadece bu 12 ekipi işler!
```

### CrewData Örnek Veriler

```
| A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|
| Personel ID | Adı Soyadı | Rütbe/Görev | Uzmanlık | Telefon | E-mail | Kontrat Başlangıcı | Ekip Adı |
| EMP-0001 | AHMET YILMAZ | Master | Marine | +90 555 111 0001 | ahmet.y@company.com | 01.01.2025 | Mar-1A |
| EMP-0002 | MEHMET KAYA | Chief Engineer | Engine | +90 555 111 0002 | mehmet.k@company.com | 15.02.2025 | Sis-1A |
| EMP-0003 | AYŞE DEMIR | 2nd Officer | Marine | +90 555 111 0003 | ayse.d@company.com | 20.03.2025 | SisYb-1A |
| ... | ... | ... | ... | ... | ... | ... | ... |
| EMP-0205 | ZEYNEP AKIN | Steward | Safety | +90 555 111 0205 | zeynep.a@company.com | 10.06.2025 | SisYb-2B |
```

---

## 2️⃣ PLAN Sayfası (Dönemsel Planlama)

### Genel Bilgiler
- **Başlık**: Crew Change Plan / Personel Değişim Planı
- **Veri Aralığı**: A9:H30 (Dinamik - Gerektiğinde Genişletilebilir)
- **Amaç**: Dönemsel planlama ve değişim takvimi

### Sütun Tanımları

#### A - Gemi Adı
```
Başlık: Ship Name / Gemi Adı
Veri Türü: Text
Örnek: M/V Pacific, M/V Atlantic
```

#### B - Dönem Tarihi
```
Başlık: Period Date / Dönem Tarihi
Veri Türü: Text
Format: DD.MM.YYYY - DD.MM.YYYY
Örnek: 01.06.2025 - 30.06.2025
```

#### C - Toplam Crew
```
Başlık: Total Crew / Toplam Crew
Veri Türü: Number
Format: Sayı
Örnek: 25, 30, 35
```

#### D - Planlanan Sign-Off
```
Başlık: Planned Sign-Off / Planlanan Sign-Off
Veri Türü: Number
```

#### E - Planlanan Sign-On
```
Başlık: Planned Sign-On / Planlanan Sign-On
Veri Türü: Number
```

#### F - Not
```
Başlık: Notes / Notlar
Veri Türü: Text
```

#### G - Durum
```
Başlık: Status / Durum
Veri Türü: Text (Dropdown)
Geçerli Değerler:
  - Draft / Taslak
  - Planned / Planlandı
  - In Progress / Devam Ediyor
  - Completed / Tamamlandı
```

#### H - Güncelleme Tarihi
```
Başlık: Last Updated / Son Güncelleme
Veri Türü: Date
Formül: =TODAY()
```

---

## 3️⃣ OFF Sayfası (Sign-Off Personeli)

### Genel Bilgiler
- **Başlık**: Sign-Off Crew List / Gemiden Ayrılacak Personel
- **Veri Aralığı**: A9:H108 (100 Kayıt Kapasitesi)
- **Amaç**: Gemiden ayrılacak personel listesi
- **Makro Etkilenme**: ❌ Makro bu sayfayı okur ama değiştirmez

### Sütun Tanımları

| Sütun | Başlık (TR/EN) | Veri Türü | Zorunlu | Açıklama |
|-------|---|---|---|---|
| A | Personel ID | Text | ✓ | CrewData'dan referans |
| B | Adı Soyadı | Text | ✓ | Tam ad soyad |
| C | Rütbe/Görev | Text | ✓ | Gemi rütbesi |
| D | Sign-Off Tarihi | Date | ✓ | Ayrılış tarihi (DD.MM.YYYY) |
| E | Kontrat Bitiş Tarihi | Date | - | Kontrat sonu |
| F | Ayrılış Sebebi | Text | - | Kontrat Sonu / Hastalık / vb. |
| G | Ek Bilgiler / Notes | Text | - | Detaylı açıklama |
| H | Onay Durumu | Text | - | Onaylanmış / Bekleniyor |

### OFF Örnek Veriler

```
EMP-0001 | AHMET YILMAZ | Master | 30.06.2025 | 30.06.2025 | Kontrat Sonu | Yeni Atama | Onaylanmış
EMP-0005 | FATIH ÇETIN | 2nd Engineer | 25.06.2025 | 25.06.2025 | Kontrat Sonu | - | Onaylanmış
```

---

## 4️⃣ STYOB Sayfası (Stay On Board - Gemide Kalacak)

### Genel Bilgiler
- **Başlık**: Stay On Board Crew / Gemide Kalacak Personel
- **Veri Aralığı**: A9:H108 (100 Kayıt Kapasitesi)
- **Amaç**: Kontratı devam edecek ve gemide kalacak personel
- **Makro Etkilenme**: ❌ Makro bu sayfayı okur ama değiştirmez

### Sütun Tanımları

| Sütun | Başlık (TR/EN) | Veri Türü | Zorunlu | Açıklama |
|-------|---|---|---|---|
| A | Personel ID | Text | ✓ | CrewData'dan referans |
| B | Adı Soyadı | Text | ✓ | Tam ad soyad |
| C | Rütbe/Görev | Text | ✓ | Gemi rütbesi |
| D | Mevcut Kontrat Başlangıcı | Date | - | Kontrat başlama tarihi |
| E | Kontrat Bitişi | Date | ✓ | Orijinal kontrat bitiş |
| F | Uzatma Süresi (Gün) | Number | - | Kaç gün uzatılacak |
| G | Yeni Bitiş Tarihi | Date | - | Formül: =E+F |
| H | Yorum / Notes | Text | - | Ek açıklamalar |

### STYOB Örnek Veriler

```
EMP-0002 | MEHMET KAYA | Chief Engineer | 15.02.2025 | 14.08.2025 | 30 | 13.09.2025 | Performans İyi
EMP-0003 | AYŞE DEMIR | 2nd Officer | 20.03.2025 | 19.09.2025 | - | 19.09.2025 | -
```

---

## 5️⃣ ON Sayfası (Sign-On Personeli)

### Genel Bilgiler
- **Başlık**: Sign-On Crew List / Gemiye Gelecek Personel
- **Veri Aralığı**: A9:H108 (100 Kayıt Kapasitesi)
- **Amaç**: Gemiye yeni katılacak personel
- **Makro Etkilenme**: ❌ Makro bu sayfayı okur ama değiştirmez

### Sütun Tanımları

| Sütun | Başlık (TR/EN) | Veri Türü | Zorunlu | Açıklama |
|-------|---|---|---|---|
| A | Personel ID | Text | ✓ | CrewData'dan referans |
| B | Adı Soyadı | Text | ✓ | Tam ad soyad |
| C | Rütbe/Görev | Text | ✓ | Gemi rütbesi |
| D | Sign-On Tarihi | Date | ✓ | Gemiye başlama tarihi |
| E | Kontrat Bitiş Tarihi | Date | ✓ | Kontrat bitiş tarihi |
| F | Konum | Text | - | Şu anda Neresi (Kamp, Havalimanı vb.) |
| G | Geliş Şekli | Text | - | Uçak / Gemi / Kara |
| H | Ek Bilgiler / Notes | Text | - | Detaylı açıklama |

### ON Örnek Veriler

```
EMP-0010 | SERDAR ARSLAN | 2nd Officer | 01.07.2025 | 30.12.2025 | Kamp | Uçak | Hoş Geldin
EMP-0015 | NİLÜFER ÖZKAN | Bosun | 02.07.2025 | 31.12.2025 | Havalimanı | Uçak | Hazırlanıyor
```

---

## 6️⃣ STYHM Sayfası (Stay Home - Evde Kalacak) ⚠️ KRİTİK

### Genel Bilgiler
- **Başlık**: Stay Home Crew / Evde Kalacak Personel
- **Temizleme Aralığı**: **C9:C108** ⭐ SADECE BU ARALIQ TEMIZLENIR
- **Yazma Aralığı**: **C9:C108** ⭐ MAKRO TARAFINDAN DOLDURULUR
- **Amaç**: CrewData'da olan ama gemide ve Sign-On'de olmayan personel
- **Makro Etkilenme**: ✅ MAKRO BU SAYFAYI DEĞİŞTİRİR

### Sütun Tanımları

| Sütun | Başlık | Veri Türü | Korunma | Açıklama |
|-------|--------|-----------|---------|----------|
| A | Bilgi | Text | 🔒 Korunmalı | "Aşağıdaki personel bu dönemde evde/izinde kalmaya devam edecektir." |
| B | - | Text | 🔒 Korunmalı | (Ayırıcı - Boş) |
| C | Adı Soyadı | Text | ❌ Yazılabilir | MAKRO TARAFINDAN YAZILIR |

### Makro Davranışı

```
1. BAŞLANGAÇ
   - A1:B8 → DOKUNULMAZ (Korunmalı)
   - C9:C108 → TAMAMEN TEMİZLENİR
   
2. İŞLEM
   - CrewData'daki 12 Team personelini oku
   - Her personel için kontrol et:
     ├─ StyOB'de var mı? → GEÇME
     ├─ On'de var mı? → GEÇME
     └─ Her İkisinde yoksa → C sütununa yaz
     
3. SONUÇ
   - C9'dan başlayarak sırasıyla yazılır
   - MsgBox: "X kadar personel evde kalmaya devam ediyor."
```

### Başlık Satırları (A1:B8) - KORUNMALI

```
A1: [Birleştirilmiş] "Stay Home Crew List / Evde Kalacak Personel"
A2: "Bu sayfadaki personel bu dönemde evde/izinde kalmaya devam edecektir."
A3-A4: Boş
A5: "Gemi Adı"          B5: [Meta Bilgi]
A6: "Dönem Tarihi"      B6: [Meta Bilgi]
A7: "Güncelleme"        B7: =TODAY()
A8: "Toplam Sayı"       B8: =COUNTA(C9:C108)
```

---

## 7️⃣ FINAL Sayfası (Nihai Crew)

### Genel Bilgiler
- **Başlık**: Final Crew List / Nihai Crew Listesi
- **Veri Aralığı**: A9:H108
- **Amaç**: Değişim sonrası gemideki nihai personel (StyOB + On birleştirilmiş)
- **Doldurma Yöntemi**: Formüllerle otomatik

### Sütun Tanımları

| Sütun | Başlık (TR/EN) | Veri Türü | Formül/İçerik | Açıklama |
|-------|---|---|---|---|
| A | Personel ID | Text | =IF(ROW()<=COUNTA(StyOB!A:A)-1, StyOB!A..., On!A...) | ID |
| B | Adı Soyadı | Text | Formül | İsim |
| C | Rütbe/Görev | Text | Formül | Rütbe |
| D | Durum | Text | IF Formülü | "StyOB" veya "On" |
| E | Gemi Tarihi | Date | Formül | Başlama tarihi |
| F | Kontrat Bitiş | Date | Formül | Bitiş tarihi |
| G | Ekip Adı | Text | Formül VLOOKUP | Ekip adı |
| H | Not | Text | Formül | Ek notlar |

### FINAL Formül Örneği

```
= IF(ROWS($C$9:C9) <= COUNTA(StyOB!B:B)-1, 
     INDEX(StyOB!B:B, ROWS($C$9:C9)+1), 
     IF(ROWS($C$9:C9) <= COUNTA(StyOB!B:B)-1 + COUNTA(On!B:B)-1,
        INDEX(On!B:B, ROWS($C$9:C9) - COUNTA(StyOB!B:B) + 2),
        ""))
```

---

## 8️⃣ AI Sayfası (Analiz) 📊 FORMÜLLERLE DOLU

### Genel Bilgiler
- **Başlık**: Analysis & Intelligence / Analiz ve İstihbarat
- **Amaç**: Dinamik formüllerle gerçek zamanlı analiz
- **Tüm Formüller**: İngilizce Fonksiyon İsimleri + Virgül Ayırıcı

### Bölüm 1: Özet İstatistikler (A1:D10)

```
A1: [Başlık] "Summary Statistics / Özet İstatistikler"
A3: "Metric"                    B3: "Count"
A4: "Total Crew (Planned)"      B4: =COUNTA(Final!B9:B108)
A5: "Sign-Off Crew"             B5: =COUNTA(Off!B9:B108)
A6: "Sign-On Crew"              B6: =COUNTA(On!B9:B108)
A7: "Stay On Board"             B7: =COUNTA(StyOB!B9:B108)
A8: "Stay Home"                 B8: =COUNTA(StyHm!C9:C108)
A9: "Crew Change Ratio (%)"     B9: =IF(B4=0,0,ROUND((B5+B6)/B4*100,2))
```

### Bölüm 2: Ekip Analizi (A12:G25)

```
A12: [Başlık] "Team Analysis / Ekip Analizi"
A14: "Team"  B14: "Total"  C14: "StyOB"  D14: "On"  E14: "StyHm"  F14: "Change%"

A15: Mar-1A  B15: =COUNTIF(CrewData!H:H,"Mar-1A")
             C15: =COUNTIF(StyOB!C:C,"Mar-1A")  [VLOOKUP kullanılabilir]
             D15: =COUNTIF(On!C:C,"Mar-1A")
             E15: =B15-C15-D15
             F15: =IF(B15=0,0,(D15/B15)*100)
```

### Bölüm 3: Stay Home Detaylı (A28:D50)

```
A28: [Başlık] "Stay Home Crew Details / Evde Kalacak Personel Detayı"
A30: "No."  B30: "Personnel ID"  C30: "Full Name"  D30: "Team"

A31: =ROW()-30
B31: =IF(ROWS($A$31:A31)<=COUNTA(StyHm!C9:C108),
         VLOOKUP(StyHm!C31, CrewData!A:H, 1, FALSE),
         "")
C31: =StyHm!C31
D31: =IF(C31="", "",
         VLOOKUP(C31, CrewData!A:H, 8, FALSE))
```

### Formül Kuralları (ÖNEMLİ)

```
✓ İngilizce Fonksiyon İsimleri: SUM, COUNT, COUNTA, IF, INDEX, MATCH, VLOOKUP
✓ Parametre Ayırıcı: SADECE Virgül (,)
✗ Noktalı Virgül KESINLIKLE KULLANILAMAZ (;)
✓ Türkçe Ayırıcı Bölgede: Ayarları İngilizce Yapın

Örnek:
YENİ (Doğru):   =SUMIF(A:A,"Mar-1A",B:B)
ESKI (Yanlış):  =TOPLA.EĞERİ(A:A;"Mar-1A";B:B)
```

---

## 🔒 Veri Koruma ve Doğrulama

### Tüm Sayfalar için Data Validation

#### CrewData - H Sütunu (Ekip Adı)
```
Type: List
Source: $EquipmentList.$A$1:$A$12
- Mar-1A, Sis-1A, SisYb-1A
- Mar-2A, Sis-2A, SisYb-2A
- Mar-1B, Sis-1B, SisYb-1B
- Mar-2B, Sis-2B, SisYb-2B
Error Alert: "Lütfen geçerli ekip adı giriniz!"
```

#### Plan - G Sütunu (Durum)
```
Type: List
Source: Draft, Planned, In Progress, Completed
```

#### Off/StyOB/On - Tüm Sayfalar
```
Personel ID (A Sütunu):
Type: Custom
Formula: =LEN(A)>=4
Error Alert: "Personel ID en az 4 karakter olmalıdır!"

Tarih Sütunları:
Type: Date
Data: Between 01.01.2025 and 31.12.2026
```

### StyHm Sayfası Koruma

```
Korumalı Alanlar (🔒):
- A1:B8 (Başlık ve Meta Bilgiler)

Yazılabilir Alanlar (✏️):
- C9:C108 (Makro Yazma Alanı)

Koruma Şifresi: (İsteğe bağlı)
- Formül Koruması: AÇIK
- İçerik Koruması: AÇIK (Sadece yazılabilir alanlar dışarı)
```

---

## 📏 Boyutlar ve Hizalama

### Standart Sütun Genişlikleri

| Sütun | Personel ID | Ad Soyad | Rütbe | Uzmanlık | Telefon | Email | Tarih | Ekip | Yorum |
|-------|---|---|---|---|---|---|---|---|---|
| Genişlik | 12 | 20 | 18 | 15 | 16 | 24 | 15 | 12 | 20 |

### Satır Yükseklikleri

```
Başlık Satırı (1): 30pt
Alt Başlık (2): 20pt
Meta Bilgi (5-8): 18pt
Sütun Başlığı (9): 22pt
Veri Satırları: 16pt (Varsayılan)
```

---

## ✅ Kontrol Listeleri

### Veri Girişi Öncesi Kontrolleri

- [ ] CrewData boş mu? (A2'den başlayacak mı?)
- [ ] H sütununda sadece 12 ekip var mı?
- [ ] İsimler boşluksuz ve tutarlı mı?
- [ ] Personel ID benzersiz mi?

### Makro Çalıştırması Öncesi

- [ ] Off, StyOB, On sayfaları hazır mı?
- [ ] Tüm isimler Trim edildi mi?
- [ ] Hiç boş hücre var mı (kontrol)?

### Makro Çalıştırması Sonrası

- [ ] StyHm'de beklenen sayı var mı?
- [ ] Final'de toplam sayı doğru mu?
- [ ] AI'daki oranlar mantıklı mı?

---

**Son Güncelleme**: 2026-06-18  
**Versiyon**: 1.0  
**Hazırlanmış**: CptSckn
