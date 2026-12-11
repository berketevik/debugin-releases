# DebugIn

Telefondaki uygulamaların gönderdiği analytics event'lerini (Firebase/GA4, Adjust, Meta ve
diğerleri) Mac'te canlı gösteren araç. Her şey senin Mac'inde çalışır, veri dışarı çıkmaz.

Bu depo yalnız sürümleri barındırır; kaynak kod burada değildir.

## İndir

Son sürüm: [Releases](https://github.com/berketevik/debugin-releases/releases/latest) sayfasındaki
`DebugIn-<sürüm>-arm64.dmg`. Gereken: Apple Silicon Mac (M1 ve sonrası), macOS 12 ya da üstü.

## Kurulum

1. DMG'yi aç, DebugIn'i **Applications** klasörüne sürükle.
2. İlk açılışta macOS "doğrulanamadı" der (uygulama Apple imzalı değil). Bir kez:
   **Sistem Ayarları > Gizlilik ve Güvenlik >** en alttaki uyarının yanında **Yine de Aç**.
3. Araç çubuğundaki **Kurulum** düğmesi telefonu (iPhone ya da Android) bağlama adımlarını gösterir.

## Güncelleme

Uygulama yeni sürümü kendisi bulur; üstte çıkan bantta **Güncelle**'ye basman yeter. GitHub
hesabı gerekmez. Her sürümdeki `update.json` imzalıdır; uygulama imzayı ve dosyanın parmak izini
doğrulamadan hiçbir şey kurmaz.
