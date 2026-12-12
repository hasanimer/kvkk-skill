# Değişiklikler

Sürüm numarası `skills/kvkk/SKILL.md` içindeki `metadata.version` ile aynıdır. Hukuki içerik değişikliklerinde dayanak kaynağı ve doğrulama tarihi yazılır.

## 1.2.0

Yayımlanmadı. Etiket itildiğinde `kvkk.zip` kendiliğinden üretilir.

### Eklenenler
- `references/kanun-ozeti.md`: 6698 sayılı Kanunun yürürlükteki m.4, m.5/2, m.6/3, m.8, m.9, m.10–18 ve m.28 hükümlerinin bent bazında iskeleti. 20.11.2026 tarihinde Mevzuat Bilgi Sistemindeki konsolide metinle karşılaştırıldı.
- `references/acik-riza.md`: rızanın gerekliliği, geçerlilik unsurları, sunum, geri alma, özel durumlar ve rıza metni iskeleti. 2026/347 sayılı İlke Kararı ve ekleri Resmî Gazete nüshasından okundu.
- `references/sablonlar.md`: açık rıza metni yönlendirmesi, İmha Yönetmeliği m.6'ya göre saklama ve imha politikası iskeleti, çerez tercih paneli metni.
- `scripts/sure_hesapla.py`: başvuru cevabı, Kurula şikâyet, ihlal bildirimi, standart sözleşme bildirimi, Kurul istemi ve kararı, zımni ret ve iptal davası süreleri için hesaplayıcı. Testleri `tests/` altında.
- Sektör ve konu dosyaları: `finans.md` (banka sırrı, ödeme kuruluşu, sigorta, Risk Merkezi, uzaktan kimlik tespiti), `telekom.md` (5809 ve BTK yönetmeliği, bayi, numara taşıma), `cocuk-egitim.md` (ehliyet ve temsil, okul ve kurs, çocuklara yönelik hizmetler), `kamu.md` (m.28, kurumlar arası talep, bilgi edinme, ilan), `dernek-vakif.md` (m.6/3(g), VERBİS istisnaları). `sektorler.md` pazarlama, ticari ileti ve İYS ile üye ve müşteri biyometrisi bölümleriyle, `uyum.md` yurt dışında yerleşik veri sorumlusu ve temsilci bölümüyle genişledi.
- Dizinler ve kontrol listeleri: `ilke-kararlari.md` (Resmî Gazete ve Kurum sayfasından doğrulanmış ilke ve genel etkili kararlar), `yargi-kararlari.md` (AYM, Danıştay ve Yargıtay kararları, tazminat ve ceza yolu), `unutulma-ifade.md` (indeksten çıkarma, haber arşivi, m.28/1(c), 5651), `veri-guvenligi.md` (m.12 ve 2018/10 kontrol alanları). `gdpr.md` tam bir KVKK ve GDPR fark tablosu içeriyor.
- Bu dosyalar birincil kaynaktan taslaklandı, ardından her kaynağı yeniden açan bağımsız bir denetimden geçti. Doğrulanamayan nokta iddia olarak değil, resmî dizinden kontrol talimatı olarak yazıldı. Kurul kararlarının çoğu Kurumun yayımladığı özetlerden aktarılır ve dosyalarda bu belirtilir.
- `EVALUATION.md`: on beş yeni senaryo, tetiklenme denemeleri ve sonuç kayıt tablosu.
- `tools/dogrula.py` ve GitHub Actions: paket yapısı, iç bağlantı ve test denetimi, haftalık dış bağlantı denetimi, etiketle `kvkk.zip` üretimi.

### Değişenler
- `SKILL.md`: `description` açık rıza, çerez, çalışan izleme, idari para cezası, GDPR ve İngilizce sorgular için genişletildi. `license` ve `metadata` eklendi. Okura göre derinlik, yanıt dili, resmî kaynağa erişilemeyen oturum ve süre betiği kuralları eklendi.
- `references/aydinlatma-taslaklari.md`: haklar paragrafı 2026/347 sayılı İlke Kararının Ek-1'indeki kısa biçime çevrildi. Önceki sürüm m.11'in tamamını metne aktarıyordu; Karar bunu gereksiz uzunluk örneği sayıyor.
- Kurula şikâyet süresi 2019/9 sayılı Kurul kararının metnine göre düzeltildi: süresinde cevapta cevabı izleyen 30 gün, cevapsızlık veya geç cevapta başvurudan 60 gün. Önceki sürüm süresinde cevapta da 60 günlük sınırı uyguluyordu. Hesaplayıcı cevap tarihini öğrenme tarihinden ayrı alıyor.
- Kanun iskeletinde m.18/2 (idari para cezası yalnız gerçek kişiler ile özel hukuk tüzel kişilerine), m.9/4(a), m.9/4(b), m.9/6(e) ve m.9/9'da düşen koşullar düzeltildi.
- Hesaplayıcı idari izin gününü tatil saymıyor, kullanıcının verdiği güne dayanan uzamada ihtiyatlı tarihi koruyor, zımni ret tarihini son gün değil tetikleyici olarak gösteriyor.
- Dosyalar arası tutarlılık gözden geçirmesiyle yönlendirme tablosu, dizin bağlantıları ve tekrar eden kurallar tek ifadeye indirildi.
- Her referans dosyasının başına içerik tarihi eklendi.
- Değerlendirme: 25 senaryo skill yüklü ajanla çalıştırılıp bağımsız puanlandı (14 geçti, 11 kaldı); sonuçlar `EVALUATION.md` kaydında. Kalan senaryolardan ve puanlayıcı notlarından çıkan boşluklar giderildi: başvuru tarihlerinin ayrı ispatı ve kayıt bazında silme cevabı, erken retten sonra hemen şikâyet, aktarımın m.5/m.6 sebebi, ilk temas kaydının müvekkil dosyasından ayrılması, doğrulanmamış teknik iddianın yer tutucuyla gösterilmesi, klinik ve pazarlama metinlerinin teslimi, yerleşiklik sorusu, yüklenecek belgede insan incelemesi, kamu ilanında görev maddesi, unutulma ölçütlerinin özet olarak sunulması ve karar künyeleri. `SKILL.md` yönlendirme tablosuna çerez, sağlık, üçüncü kişiye aydınlatma ve ceza tutarı satırları eklendi; `ihlal --ogrenme` için biçim açıklaması eklendi. 2022/768 özetinin yaptırım dayanağı (m.12/1, m.18/1(b)) karar özetinden doğrulanarak eklendi.


## 1.1.1

20.11.2026. Avukatlık bürolarına yönelik örnekler kurgu senaryolarla güncellendi. İlk temas, aday ve referans, bülten, alıcılar ve çerezler için iş akışı korundu.

## 1.0.0

20.11.2026. İlk açık sürüm: `skills/kvkk/` paketi ve `kvkk.zip`; KVKK uyumu, VERBİS, yurt dışı aktarım, Kurul başvuruları, ihlal bildirimi, avukatlık bürosu ve GDPR karşılaştırması iş akışları.
