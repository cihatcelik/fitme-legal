# FitMe yasal sayfaları (GitHub Pages)

Statik, bağımlılıksız sayfalar: `index.html`, `gizlilik.html` (Gizlilik Politikası + KVKK aydınlatma),
`kosullar.html` (Kullanım Koşulları), `hesap-silme.html` (Google Play'in istediği hesap silme sayfası),
`destek.html` (App Store'un istediği destek sayfası). Açık/koyu tema, mobil uyumlu; dış font veya
izleme betiği yok.

## Bilgiler
Veri sorumlusu: Elapps · İletişim: elappsco@gmail.com. KVKK aydınlatma metnine yazışma adresi eklemek istersen `gizlilik.html` 1. bölüme ekle.

Metinler uygulamanın bugünkü davranışına göre yazıldı (veri akışları, sağlayıcılar, saklama). Uygulamada
veri akışı değişirse (yeni sağlayıcı, analiz aracı, Premium ile yapay zekâ etiketleme vb.) metni güncelle.
Yayın öncesi bir hukukçuya okutman önerilir.

## GitHub Pages
1. Bu klasörün içeriğini ayrı bir depoya (ör. `fitme-legal`) kopyala ve push et.
2. GitHub → Settings → Pages → Source: *Deploy from a branch*, `main` / `(root)`.
3. Adresler: `https://cihatcelik.github.io/fitme-legal/gizlilik.html` vb.

## Uygulamaya bağlama
Uygulama `.env`:
```
EXPO_PUBLIC_PRIVACY_URL=https://cihatcelik.github.io/fitme-legal/gizlilik.html
EXPO_PUBLIC_TERMS_URL=https://cihatcelik.github.io/fitme-legal/kosullar.html
```
Mağaza formları:
- App Store Connect: Privacy Policy URL → gizlilik.html, Support URL → destek.html
- Google Play Console: Gizlilik politikası → gizlilik.html, Veri güvenliği → Hesap silme URL'si → hesap-silme.html
