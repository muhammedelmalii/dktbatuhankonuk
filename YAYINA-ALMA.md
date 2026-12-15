# Yayına alma rehberi (Cloudflare Pages, ücretsiz)

## Önce
1. `img` klasöründe 5 fotoğraf hazır; "Duyu ve Hareket" alanı için `klinik-2.jpg` eklenebilir (adlar için `img/FOTOGRAFLAR.txt`).
2. Hukuki metinleri (KVKK, Gizlilik ve Çerez, Yasal Uyarı) bir avukata/KVKK danışmanına okutun.
3. Google Takvim, Google yol tarifi ve WhatsApp bağlantılarını telefonunuzda deneyin.

## Yayın
1. pages.cloudflare.com adresinde hesap açın → Workers & Pages → Create → Pages → "Direct Upload".
2. Bu klasörün İÇİNDEKİLERİ (index.html, assets, img, _headers ...) yükleyin. Birkaç saniyede `xxxx.pages.dev` adresiyle yayına girer.
3. Alan adı alın (ör. batuhankonuk.com) → Pages projesinde "Custom domains" ile bağlayın. https otomatik gelir.

## Yayından sonra
- Alan adını bana bildirin: canonical adres ve site haritası (sitemap.xml) eklenir.
- Google İşletme Profili'ne site adresini girin; Doktortakvimi'ndeki eski adresleri güncelleyin.
- Siteye analiz aracı (Google Analytics vb.) eklenirse çerez onayı ve politika güncellemesi gerekir.
- Güncelleme: değişen dosyaları aynı yöntemle yeniden yükleyin.

## Vercel ile yayın (alternatif)
1. vercel.com → hesap açın (GitHub veya e-posta ile, ücretsiz "Hobby" planı).
2. Bu klasörü bir GitHub deposuna yükleyin → Vercel'de "Add New → Project" → depoyu seçin.
   Ayar: Framework Preset "Other", Build Command boş, Output Directory boş (kök klasör). Deploy.
   (Terminal tercih ederseniz: klasörde `npx vercel --prod`.)
3. `vercel.json` güvenlik başlıklarını otomatik uygular; `_headers` dosyası yalnızca Cloudflare/Netlify içindir.
4. Alan adı: Project → Settings → Domains. https otomatik gelir.
Not: Vercel Hobby planı ticari kullanım için sınırlı olabilir; bir klinik sitesi için Pro plan veya Cloudflare Pages/Netlify daha uygun olabilir, kullanım şartlarını kontrol edin.
