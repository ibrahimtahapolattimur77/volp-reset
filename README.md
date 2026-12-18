# volp.app

Volp'un tanıtım sitesi. GitHub Pages bu deponun `main` dalını https://volp.app adresinde yayınlar (`CNAME`).

- `index.html`: ana sayfa
- `privacy.html`, `terms.html`, `hesap-silme.html`: gizlilik politikası, kullanım şartları, hesap ve veri silme (Google Play bu adresleri ister)
- `reset-redirect.html`: uygulamadan gelen şifre sıfırlama bağlantısının açıldığı sayfa; `reset.html` ve `reset/` eski bağlantılar için duruyor
- `404.html`, `robots.txt`, `sitemap.xml`, `og-image.png`, simgeler

## Bekleme listesi

Ana sayfadaki form, e-postaları Supabase'deki `waitlist` tablosuna yazar. Ziyaretçi yalnızca ekleyebilir, listeyi okuyamaz. Liste Supabase panelinde Table Editor > waitlist altında görülür.

## Şifre sıfırlama

Asıl sayfa `reset-redirect.html`. Eski `reset.html` ve `/reset/` adresleri ona yönlendirir.
