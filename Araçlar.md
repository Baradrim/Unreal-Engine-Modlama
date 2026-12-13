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

## Hızlı Komut Örnekleri

```cmd
repak.exe unpack "legacy.pak"
repak.exe pack "ModAdi_P"
retoc.exe to-legacy . legacy.pak
retoc.exe to-zen ModAdi_P ModAdi_P.utoc --version UE5_6
```
