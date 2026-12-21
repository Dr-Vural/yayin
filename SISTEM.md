# yayin: sistem notu

Bu dosya deponun sistemdeki yerini anlatır (18.12.2026). Değişiklikten önce okuyun.

| | |
|---|---|
| Adres | yayin.mahmutvural.net |
| Barındırma ve yayın | Cloudflare Pages `yayin`, `build.py` -> `site/`. |
| Veri | `data/yayinlar.json`, `pdf/`. |
| Bağlantılar | Kayıtlar Hocam'ın panelindeki akademik sicilden gelir (`_id` aynı kalır). `yayinlar.json` CV sitesi ve kişisel site tarafından okunur. |

## Yönetim (21.12.2026)

- /yonetim (ve oraya yönlenen /admin) tek giriş kapısıyla korunur (Cloudflare Access, e-posta kodu, 24 saat, yalnız iki yönetici hesabı). Sayfa statiktir: ziyaret, arama görünürlüğü ve merkezi yönetim bağlantıları, sayfa listesi. Gizli veri içermez. Sayfanın asıl kopyası kökteki `yonetim/`; `build.py` onu `site/` içine kopyalar, /admin yönlendirmesini ve başlıkları yazar.

## Kurallar

- `main` dalı canlıdır: gönderilen her değişiklik yayına çıkar. Değişiklik yeni dalda, PR ile yapılır.
- Açık depo: iç bilgi ve kişisel veri yazılmaz.
- Yalnız yayımlanmış çalışmalar girer. Talimatlar: `docs/`.
- Genel çalışma kuralları özel bir depodaki ana sistem haritasındadır.
