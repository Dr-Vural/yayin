# Sistem notu: yayin

Bu dosya deponun bütün yapı içindeki yerini anlatır. Bir değişikliğe başlamadan önce okunur; yapı, alan adı, bağlama ya da yayın düzeni değişince aynı gönderimde güncellenir. Son gözden geçirme: 18.12.2026.

## Ne
Yayın arşivi: her yayına künye, atıf ve PDF sayfası.

## Canlı adres
`yayin.mahmutvural.net`

## Yayın
Cloudflare Pages (proje `yayin`), derleme `python3 build.py`, çıktı `site`.

## Bağlı sistemler
- `yayinlar.json` başka siteler tarafından okunur; alan adları değiştirilmeden önce tüketen siteler kontrol edilir.

## Çalışma kuralları
- Varsayılan dal `main`; `main` canlıdır. Değişiklik ayrı dalda yapılır, birleştirmeden önce denenir.
- Kod, yorum ve gönderim mesajlarında altyapı ya da üretim aracı izi bırakılmaz; dil Türkçe, gönderen kimliği depo sahibidir.
- Aynı işi yapan ikinci bir dosya, Worker ya da veritabanı açılmaz; önce bu not ve ana harita kontrol edilir.
