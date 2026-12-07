# GEP1316 Kodlama Okuryazarlığı – Ödev 5: Kişisel Tanıtım Sayfası (Dijital Kartvizit)

Bu depo, **GEP1316 Kodlama Okuryazarlığı** dersi kapsamında hazırlanan kişisel tanıtım sayfasını (`index.html` ve `style.css`), görsel/animasyon materyallerini ve ödev gereksinimlerine ilişkin teknik notları içerir. Sayfa, Çizgi Film ve Animasyon bölümü 4. sınıf öğrencisi **Mert Yurttaş**'ın 3D animasyon, karakter/çevre modelleme, rigging, 2D animasyon/animatic ve konsept tasarım çalışmalarını tanıtan dijital bir kartvizit olarak kurgulanmıştır ve aynı zamanda **Ara Değerlendirme Ödevi 2** portfolyosunun temelini oluşturur.

---

## Proje Dosya Yapısı

Tüm dosyaların doğru çalışması için aşağıdaki dosyalar aynı dizin içinde yer almalıdır:

- `index.html` — Semantik HTML5 sayfa yapısı (`header`, `nav`, `main`, `section`, `article`, `footer`, `h1–h3` başlıklar, listeler, bağlantılar, `alt` açıklamalı görseller, video öğeleri ve `label` etiketli iletişim formu).
- `style.css` — Koyu gri (`#15171a`) ana zemin, koyu mavi (`#192133`, `#202a40`) paneller, yumurta sarısı/turuncu (`#f59e0b`) ve koyu mor (`#581c87`) vurgular, kutu modeli (`box-sizing: border-box`), Flexbox yerleşimi ve mobil uyumluluk için `@media (max-width: 860px)` kuralları.
- `ben.jpg` — Sol üst/karşılama kartvizit alanında yer alan portre görseli.
- `modelleme_1.jpg`, `modelleme_2.jpg`, `modelleme_rigging.jpg` — 3D Modelleme ve Rigging çalışmaları.
- `cel_motion_1.mp4`, `honeyfier_animatic.mp4`, `cel_motion_2.mp4`, `cel_motion_3.mp4` — 2D Animasyon ve Animatic çalışmaları.
- `konsept_ornek_1.jpg`, `konsept_ornek_3.jpg` — Karakter Tasarımı ve Konsept Çizim çalışmaları.
- `README.md` — Proje ve ödev dokümantasyonu.

---

## Öne Çıkan Bağlantılar

- **GitHub Deposu:** 'https://github.com/mertyurttasbau/GEP1316_Odev5_MertYurttas.git'
- **Kişisel Tanıtım Sayfam:** '[https://mertyurttasbau.github.io/GEP1316_Odev5_MertYurttas/](https://mertyurttasbau.github.io/GEP1316_Odev5_MertYurttas/)'

---

## Yapılan Özgün Değişiklikler (5+ Madde)

1. **Koyu Stüdyo Teması ve Renk Paleti:** Arka plan koyu gri (`#15171a`), kart ve panel yüzeyleri koyu mavi (`#192133` ve `#202a40`), ana vurgular yumurta sarısı/turuncu (`#f59e0b`) ve ikincil vurgular koyu mor (`#581c87`) olarak düzenlendi.
2. **Duyarlı (Responsive) Yerleşim ve Mobil Görünüm:** Flexbox tabanlı yapı kuruldu ve `@media (max-width: 860px)` kuralı ile dar ekranlarda üst menü, karşılama alanı ve iş kutucuklarının taşma olmadan alt alta hizalanması sağlandı.
3. **Kutu Modeli (`box-sizing: border-box`) ve Görsel Çerçeveleme:** Tüm elemanlarda `box-sizing: border-box` kullanılarak form alanları ve kartların kapsayıcı dışına taşması engellendi; `ben.jpg` görseli tanıtım alanıyla dengeli boyutta çerçevelendi.
4. **Video Dosyalarının Başlık ve Açıklamalarla Eşleştirilmesi:** `cel_motion_1.mp4` (Alev Püskürten Yaratık Animasyonu), `honeyfier_animatic.mp4` (Honeyfier – Hikâye Animatic), `cel_motion_2.mp4` (Koşu ve Yumruk Aksiyon Çalışması) ve `cel_motion_3.mp4` (Kurt Adam Dönüşüm Animasyonu) içeriklerine göre doğru başlık ve açıklamalarla eşleştirildi.
5. **Klavye Odağı (`:focus`) ve Erişilebilirlik İyileştirmeleri:** Bağlantılar, form elemanları ve videolar için `outline: 3px solid #f59e0b` odak stili tanımlandı; görsellere açıklayıcı `alt` metinleri ve form girdilerine `label` bağlantıları eklendi.

---

## Erişilebilirlik Kontrol Özeti

| Ölçüt | Durum | Açıklama |
| :--- | :---: | :--- |
| Görsellerde `alt` metni | Tamamlandı | `ben.jpg` ve tüm proje görsellerinde açıklayıcı `alt` metinleri mevcut. |
| Renk kontrastı | Tamamlandı | Koyu zemin ve açık/yumurta sarısı/mor vurgular okunabilir kontrast sağlayacak şekilde ayarlandı. |
| Başlık sırası | Tamamlandı | Sayfa hiyerarşisinde `h1`, `h2` ve `h3` etiketleri anlamlı sırada kullanıldı. |
| Form alanları `label` etiketi | Tamamlandı | Ad Soyad, E-posta ve Mesaj alanları `for` ve `id` ile ilgili `label` etiketlerine bağlandı. |
| Klavye ile gezinme | Tamamlandı | Menü bağlantıları, aksiyon butonları ve form alanları `Tab` tuşuyla gezilebilir ve odak göstergesi görünür durumdadır. |

---

## Prompt Günlüğü Özeti

| İstemim | YZ ne yaptı? | Ben ne yaptım? |
| :--- | :--- | :--- |
| Koyu gri arka plan, koyu mavi kutucuklar, yumurta sarısı/turuncu ve hafif koyu mor vurgularla portfolyo stiline yakın bir `index.html` ve `style.css` taslağı oluştur. | Flexbox ve `@media` kuralı içeren HTML ve CSS yapısını üretti. | Dosyaları aynı klasöre alıp tarayıcıda test ettim ve ekran görüntülerini aldım. |
| Videoların başlık ve açıklamalarını içerikleriyle doğru eşleştir (`honeyfier_animatic.mp4` sabit kalsın). | `cel_motion_1.mp4`, `cel_motion_2.mp4` ve `cel_motion_3.mp4` için başlık/açıklama eşleşmelerini güncelledi. | Güncel `index.html` ile tarayıcıda videoların doğru içeriklerle açıldığını doğruladım. |

---

## YZ Kullanım Beyanı ve Kaynakça

- **Kullanılan YZ Aracı:** Google Gemini
- **Kullanma Amacı:** Tasarım taslağı oluşturma, HTML/CSS yerleşim ve erişilebilirlik düzenlemeleri, dokümantasyon desteği.
- **Kontrol ve Sorumluluk:** Yapay zekâ tarafından üretilen içeriği gözden geçirdiğimi, gerekli düzeltmeleri yaptığımı ve teslim ettiğim çalışmanın doğruluğundan ve akademik dürüstlüğünden sorumlu olduğumu beyan ederim.
- **APA 7 Kaynakça:** Google. (2026). *Gemini* [Büyük dil modeli]. https://gemini.google.com
