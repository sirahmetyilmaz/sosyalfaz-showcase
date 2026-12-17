# SosyalFaz

**Tarihi ezber yerine neden-sonuç bağıyla öğreten sınav hazırlık platformu.**

LGS, YKS ve KPSS adayları için kısa dersler, etkileşimli alıştırmalar, bilgi kartları, aralıklı tekrar ve deneme sınavlarını tek uygulamada birleştiren, mobil öncelikli bir tarih öğrenme platformu.

🔗 **Canlı:** [sosyalfaz.ahmetyilmaz.me](https://sosyalfaz.ahmetyilmaz.me) · **Nasıl geliştirdim:** [ahmetyilmaz.me/projeler/sosyalfaz](https://ahmetyilmaz.me/projeler/sosyalfaz/)

> Bu depo projenin tanıtım sayfasıdır; uygulamanın kaynak kodu özel bir depoda tutuluyor. Kodu görmek isteyen işverenlere memnuniyetle gösteririm: [iletisim@ahmetyilmaz.me](mailto:iletisim@ahmetyilmaz.me)

<p>
  <img src="screens/home.webp" width="15.5%" alt="Ana sayfa: neden-sonuç odaklı yaklaşım" />
  <img src="screens/lesson-sections.webp" width="15.5%" alt="Bölümlere ayrılmış interaktif ders" />
  <img src="screens/study-card.webp" width="15.5%" alt="Kısa bilgi kartı" />
  <img src="screens/exercise.webp" width="15.5%" alt="Pekiştirme alıştırması" />
  <img src="screens/flashcards.webp" width="15.5%" alt="Bilgi kartları ve tekrar filtreleri" />
  <img src="screens/exam-mode.webp" width="15.5%" alt="Gerçek sınav kurallarıyla deneme" />
</p>

## Sayılarla

| 144 | 6 | 1.000+ | 1.300+ | 270 | 86 |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ders | sınav kapsamı | soru ve alıştırma | bilgi kartı (YKS · TYT) | kazanım bileşeni | otomatik test dosyası |

## Problem

Sınava hazırlanan öğrenciler tarihi çoğunlukla uzun konu anlatımları ve ezberle çalışıyor. Olaylar arasındaki neden-sonuç ilişkisi kurulmadığında bilgi kısa sürede unutuluyor; öğrenci hangi konuda zayıf olduğunu da göremiyor.

**Hedef kitle:** LGS (8. sınıf), YKS (TYT ve AYT Tarih) ve KPSS adayları. Öğrencilerin çoğu telefondan çalıştığı için her oturum birkaç dakikada tamamlanabiliyor.

## Tasarım kararları

- **Sınav öncelikli müfredat** — Her ders sınav kazanımlarıyla eşleştirildi; öğrenci yalnızca kendi sınavının kapsamını görüyor.
- **Mikro öğrenme** — Konular kısa bilgi kartlarına bölündü; her kart grubunun ardından pekiştirme alıştırması geliyor.
- **Önce tahmin et** — Bilgi kartlarında cevabı görmeden tahmin etme seçeneği aktif hatırlamayı destekliyor.
- **Aralıklı tekrar** — Zamanı gelen ve zayıf kalan kazanımlar tekrar ekranında öne çıkıyor.
- **Gerçekçi ölçme** — Deneme sınavları gerçek soru sayısı ve net kuralıyla (ÖSYM’de 4, LGS’de 3 yanlış bir doğruyu götürür) hesaplanıyor.
- **Ölçülü oyunlaştırma** — Seri, XP ve günlük hedef motivasyonu destekliyor ama öğrenme hedefinin önüne geçmiyor.

## Neler geliştirdim

- Ders, soru ve kazanımları şemaya, kaynağa ve sınav kapsamına bağlayan içerik doğrulama hattı
- Çoktan seçmeli, eşleştirme ve boşluk doldurma dahil 10 soru tipini destekleyen interaktif ders motoru
- Konu özetleri, bilgi kartları, alıştırmalar, süreli deneme ve aralıklı tekrar ekranları
- Misafir modu ve ücretsiz hesap sistemi
- Çevrimdışı açılabilen PWA ve Capacitor ile Android/iOS uygulama paketi
- Her push’ta lint, tip kontrolü, birim testleri, içerik doğrulama ve uçtan uca testleri çalıştıran CI

**Teknolojiler:** Next.js · React · TypeScript · Tailwind CSS · PostgreSQL · Better Auth · Zod · Capacitor · Vitest · Playwright · GitHub Actions · Vercel

## Öğrendiklerim

- Bir ders ürününde en zor kısım kod değil, içeriğin doğruluğu ve tutarlılığı. Bu yüzden her soruyu otomatik olarak şemaya, kaynağa ve kazanıma bağlayan bir doğrulama hattı kurdum; hassas konularda yeni içerik onaydan geçmeden yayına girmiyor.
- Mobil öncelikli tasarım; oturumları kısaltmayı ve her ekranda tek bir göreve odaklanmayı gerektiriyor.
- Oyunlaştırma öğrenmeyi desteklediği sürece işe yarıyor; puanlar ve seriler öğrenme hedefini gölgelememeli.

## Sıradaki adımlar

- Coğrafya dersinin pilot olarak eklenmesi
- Yanlış defteri ve deneme geçmişi grafiği
- Google Play ve App Store yayını

---

Geliştiren: **Ahmet Yılmaz** — Sosyal Bilgiler öğretmeni ve eğitim teknolojileri geliştiricisi · [ahmetyilmaz.me](https://ahmetyilmaz.me) · [LinkedIn](https://www.linkedin.com/in/ahmetyilmaaz/)

© 2026 Ahmet Yılmaz. Tüm hakları saklıdır. Ekran görüntüleri ve içerik izinsiz kullanılamaz.
