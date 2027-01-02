# Kactus ders listeleri

Kactus uygulamasının okuduğu üniversite ders planları. Üniversitelerin herkese açık ders katalogları ve akademik takvimlerinden derlenir, dönem başlarında yenilenir. Resmî kaynak değildir, bağlayıcı olan üniversitenin kendi yayınıdır.

Uygulama dosyaları `https://devfez.github.io/kactus-dersler/v1/` adresinden okur.

- `v1/manifest.json` Sürüm ve her dosyanın SHA-256 özeti.
- `v1/index.json` Okullar, devam sınırları, dönem tarihleri, resmî tatiller ve program listesi `[numara, ad, birim, yarıyıl sayısı]`. `verified: false` olan okulda sınır veya tarih okulun kendi belgesinden doğrulanmamıştır.
- `v1/<okul>.json.gz` `{program numarası: [{"from": giriş yılı, "courses": [[yarıyıl, kod, ad, zorunlu, teorik, uygulama]]}]}`
- `v1/waiting.json.gz` Ders listesi henüz olmayan bölümler. ÖSYM'nin 2026 tercih kılavuzu tablolarından çıkarılır.
- `kaynaklar.json` Okulun kendi bölüm numarasından program numarasına. Uygulama okumaz.

Yarıyıl 0 her dönem, -1 her güz, -2 her bahar açılan derstir. Bilinmeyen değer `null` yazılır. Laboratuvar saati uygulamaya eklenmiştir. Program numaraları değişmez.

Yanlış veya eksik bir liste için Issues bölümüne okul ve bölüm adını yazabilirsiniz.
