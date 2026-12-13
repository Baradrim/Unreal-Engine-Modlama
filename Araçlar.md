# Unreal Engine Modlama Araçları

Unreal Engine 4 ve 5 oyunlarında paket açma, varlık inceleme/düzenleme ve SDK üretimi için kullanılan temel araçların bağlantıları ve kullanım alanları.

## Araçlar ve GitHub Bağlantıları

- **[Repak](https://github.com/trumank/repak)**
  - **Kullanım Alanı:** `.pak` dosyalarını açma (`unpack`) ve mod klasörlerini `.pak` olarak paketleme (`pack`).
- **[Retoc](https://github.com/trumank/retoc)**
  - **Kullanım Alanı:** UE5 IoStore (`.utoc` / `.ucas`) arşivlerini `legacy.pak` formatına çevirme (`to-legacy`), açma (`unpack`) ve yeniden paketleme (`to-zen`).
- **[UassetGUI](https://github.com/atenfyr/uassetgui)**
  - **Kullanım Alanı:** `.usmap` desteği ile `.uasset` dosyalarını açma, değer düzenleme ve JSON dönüştürme.
- **[FModel](https://github.com/4sval/FModel)**
  - **Kullanım Alanı:** Oyun arşivlerini tarama, asset yollarını bulma, JSON inceleme ve doku/model/ses dışa aktarma.

## .usmap ÇIKARTMA ARAÇLARI
- **[Extreme Injector](https://github.com/master131/ExtremeInjector)**
  - **Kullanım Alanı:** Çalışan UE4/UE5 oyunundan sınıf ve offset dökümü alarak SDK oluşturma.
- **[Dumper7.dll](https://github.com/Encryqed/Dumper-7)**
  - **Kullanım Alanı:** Çalışan UE4/UE5 oyunundan sınıf ve offset dökümü alarak SDK oluşturma.

### Dumper-7 ve Extreme Injector ile `.usmap` Çıkartma Adımları
-
1. Oyunu başlatın ve ana menüye / oyun içine girin.
2. **Extreme Injector**'ı açın, listeden çalışan oyun işlemini seçin ve **Add DLL** ile `Dumper7.dll` dosyasını ekleyin.
3. **Inject** butonuna tıklayarak DLL'i oyuna enjekte edin ve işlemin tamamlanmasını bekleyin.
4. Döküm tamamlandığında `.usmap` dosyası `C:\Dumper-7` klasörü altında oluşur:

```text
C:\Dumper-7\OYUNADI\Mappings\OYUNADIveOYUNVERSIYONU.usmap
```
