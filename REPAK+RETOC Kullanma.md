# Unreal Engine Modding Araçları (Repak & Retoc) Kullanım Rehberi

Bu rehber, Unreal Engine 4 ve 5 oyunlarında paket açma (`unpack`), dosya düzenleme ve tekrar paketleme (`pack` / `to-zen`) işlemlerini hangi senaryoda nasıl kullanacağınızı özetler.

---

## 1. Hangi Durumda Hangi Aracı Kullanmalıyım?

Oyunun `Content\Paks` klasörüne girip dosya uzantılarına bakın:

* **Sadece `.pak` dosyaları varsa (IOStore Yok):** Sadece **Repak** kullanmanız yeterlidir. *(Örn: Incursion Red River)*
* **`.pak` yanında `.utoc` ve `.ucas` dosyaları varsa (IOStore Var):** Önce **Retoc** ile dosyaları `.pak` formatına çevirmeli, sonra **Repak** ile açmalı ve mod bitince tekrar **Retoc** ile `.utoc/.ucas` formatına paketlemelisiniz. *(Örn: Windrose, Quarantine Zone)*

---

## 2. Hazırlık: Mod Klasör Yapısı Oluşturma

### Yöntem A: Otomatik Dizin Kopyalama (En Pratik Yöntem)
Modlayacağınız `.uasset` dosyasının bulunduğu dizine girin, adres çubuğuna `cmd` yazın ve şu komutu çalıştırın. Bulunduğunuz dizinin sürücü harfini (`C:\` vb.) atlayarak tüm alt klasör yolunu masaüstündeki `YENIMOD` klasörüne birebir oluşturur:

```cmd
mkdir "%USERPROFILE%\Desktop\YENIMOD\%CD:~3%"
```

### Yöntem B: Manuel Dizin Oluşturma Örnekleri
Belirli bir yolu elle oluşturmak isterseniz şu şablonları kullanabilirsiniz:

```cmd
mkdir "%USERPROFILE%\Desktop\YENIMOD\Test_C\Content\Blueprints\InventorySystem\Items\Containers"
mkdir "%USERPROFILE%\Desktop\YENIMOD\R5\Content\Gameplay\Building\BuildingDecoration"
```

---

## 3. Senaryo A: IOStore Olmayan Oyunlar (Sadece Repak)

### Tüm `.pak` Dosyalarını Tek Seferde Çıkartma
`repak.exe` dosyasını oyunun `Paks` klasörüne atın, adres çubuğuna `cmd` yazıp enter'a basın ve şu kodlardan birini çalıştırın (Tüm `.pak` dosyalarını ayıklayıp tek bir klasörde toplar):

```cmd
if not exist "LEGACY" mkdir "LEGACY" & for %F in (*.pak) do repak.exe unpack -o "LEGACY" "%F"
if not exist "REPAK" mkdir "REPAK" & for %F in (*.pak) do repak.exe unpack -o "REPAK" "%F"
```

### Tek Bir `.pak` Dosyasını Çıkartma (Unpack)
```cmd
.\repak.exe unpack "legacy.pak"
.\repak.exe unpack "BetterFlashlight_P.pak"
.\repak.exe unpack "MOD_ADI.pak"
```

### Hazırlanan Mod Klasörünü `.pak` Yapma (Pack)
Klasör adının sonuna oyunun mod önceliği için `_P` eklemeyi unutmayın:

```cmd
.\repak.exe pack "BaradrimFlashlightRadius_P"
.\repak.exe pack "MOD_KLASORU"
```

> **İpucu:** Oluşturduğunuz `.pak` dosyasının içindeki yolların doğru olup olmadığını kontrol etmek için dosyayı doğrudan **UAssetGUI** penceresinin üzerine sürükleyip bırakabilir veya *File -> Load* menüsünden açabilirsiniz.

---

## 4. Senaryo B: IOStore Korumalı Oyunlar (Retoc + Repak + UAssetGUI)

### Adım 1: Oyunun `.utoc/.ucas` Dosyalarını `legacy.pak` Haline Getirme
`retoc.exe` dosyasını oyunun `Paks` klasörüne (Örn: `Windrose\R5\Content\Paks`) atın ve o klasörde CMD açın.

* **AES Şifresi Gerekmeyen Oyunlar (Örn: Windrose):**
  ```cmd
  retoc.exe to-legacy . legacy.pak
  ```

* **AES Şifresi Gereken Oyunlar (Örn: Quarantine Zone):**
  *(AES Key bulmak için oyunun `Binaries\Win64` içindeki `-Shipping.exe` dosyasını, örneğin `QZSim-Win64-Shipping.exe`, [AESDumpster](https://illusory.dev/aesdumpster/) sitesine yükleyebilirsiniz.)*
  ```cmd
  retoc.exe --aes-key 0x776744ACA2357959907F48DFAB36E415C8CE8BCB2A0DF9CA874200CC196AC880 to-legacy . legacy.pak
  retoc.exe --aes-key 776744ACA2357959907F48DFAB36E415C8CE8BCB2A0DF9CA874200CC196AC880 to-legacy "." "legacy.pak"
  ```
  *(Not: Anahtarın başında `0x` olması veya tırnak işaretleri kullanılması sonucu değiştirmez, iki yazım da aynıdır.)*

### Adım 2: Oluşan `legacy.pak` Dosyasını Ayıklama
Oluşan `legacy.pak` dosyasını ve `repak.exe`'yi boş bir çalışma klasörüne alıp ayıklayın:
```cmd
.\repak.exe unpack "legacy.pak"
```

### Adım 3: UAssetGUI ile Düzenleme
1. **UAssetGUI**'yi açın.
2. **Utils -> Import Mapping** menüsünden oyuna ait `.usmap` dosyasını tanıtın *(Örn: Windrose için `R5-5.6.1-0+UE5-0196ef29.usmap`)*.
3. Sağ üst köşeden oyunun Unreal Engine sürümünü seçin *(Örn: Windrose için `5.6`, Quarantine Zone için `5.7`)*.
4. Ayıkladığınız `.uasset` dosyasını düzenleyip kaydedin.
   *(Eski yöntemle UAssetGUI üzerinden "Extract All" yaptıysanız dosyalar `C:\Users\%USERNAME%\AppData\Local\UAssetGUI\Extracted` konumuna çıkar.)*

### Adım 4: Modu Tekrar IOStore Formatında (`.pak` + `.utoc` + `.ucas`) Paketleme
Düzenlediğiniz dosyaları orijinal klasör hiyerarşisiyle bir klasöre koyun (Örn: `BaradrimEkonomi_P\R5\Content\...`). Ardından `retoc.exe` ile mod adını **iki kez** yazarak paketleyin:

* **Windrose (UE 5.6) Örnekleri:**
  ```cmd
  .\retoc.exe to-zen CashMultiplier_P CashMultiplier_P.utoc --version UE5_6
  .\retoc.exe to-zen BaradrimEkonomi_P BaradrimEkonomi_P.utoc --version UE5_6
  .\retoc.exe to-zen BaradrimScannerRadius_P BaradrimScannerRadius_P.utoc --version UE5_6
  .\retoc.exe to-zen BaradrimFlashlight_P BaradrimFlashlight_P.utoc --version UE5_6
  .\retoc.exe to-zen MOD_KLASOR_ADI MOD_KLASOR_ADI.utoc --version UE5_6
  ```

* **Quarantine Zone (UE 5.7) Örneği:**
  ```cmd
  .\retoc.exe to-zen MOD_KLASOR_ADI MOD_KLASOR_ADI.utoc --version UE5_7
  ```

---

## 5. Ekstra: Başka Birinin Yaptığı IOStore Modunu (`.utoc`) İnceleme

Hazır indirdiğiniz bir `.utoc / .ucas / .pak` modunun içini açıp klasör haline getirmek için `retoc` ile şu komutları kullanın:

* **Sadece AES Anahtarı ile Açma (Örn: Quarantine Zone):**
  ```cmd
  .\retoc.exe --aes-key 0x776744ACA2357959907F48DFAB36E415C8CE8BCB2A0DF9CA874200CC196AC880 unpack BetterFlashlight_P.utoc BetterFlashlight_P
  .\retoc.exe --aes-key 0x776744ACA2357959907F48DFAB36E415C8CE8BCB2A0DF9CA874200CC196AC880 unpack MOD_ADI.utoc CIKARILACAK_KLASOR
  ```

* **AES Anahtarı ve UE Sürümü Belirterek Açma:**
  ```cmd
  .\retoc.exe --aes-key 0x5F430BF9FEF2B0B91B7C79C313BDAF291BA076A1DAB5045974186333AA16CFAE unpack MOD_ADI.utoc CIKARILACAK_KLASOR --version UE5_6
  ```

* **Şifresiz Modları Açma (Örn: Windrose):**
  ```cmd
  .\retoc.exe unpack MOD_ADI.utoc CIKARILACAK_KLASOR --version UE5_6
  ```
