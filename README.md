# KVKK Skill

![KVKK Skill: 6698 sayılı Kanun için Türkçe Agent Skill](.github/social-preview.png)

KVKK uyumu ve kişisel verilerin korunması için Türkçe bir [Agent Skill](https://agentskills.io/specification). Claude Code, Claude, Codex ve OpenCode'daki yapay zekâ asistanına 6698 sayılı Kişisel Verilerin Korunması Kanunu işlerinde kaynaklı ve tarih bilinciyle çalışmayı öğretir. Aydınlatma metni, açık rıza metni, VERBİS kaydı, kişisel veri envanteri, saklama ve imha politikası, yurt dışına aktarım ve standart sözleşme bildirimi, ilgili kişi başvurusu, Kurula şikâyet, veri ihlali bildirimi ve idari para cezasına karşı dava için iş akışları içerir.

*Turkish data protection law (KVKK, Law No. 6698) skill for AI agents: privacy notices, explicit consent, VERBİS registration, cross-border transfers, data subject requests, breach notification and KVKK–GDPR comparison.*

Paket Markdown dosyalarından ve yalnız standart kütüphane kullanan isteğe bağlı bir Python süre hesaplayıcısından oluşur. API anahtarı, model kurulumu veya ücretli bağlantı gerektirmez. Güncel sürüm 1.2.0, içerik tarihi 20.11.2026.

## Nasıl çalışır

- **Önce rol ve tarih.** Asistan veri sorumlusu, veri işleyen ve ilgili kişi rollerini somut faaliyete göre belirler, olay tarihini inceleme tarihinden ayırır. 7499 sayılı Kanunla değişen m.6, m.9 ve m.18'de olay tarihine göre hangi metnin uygulanacağını gösterir.
- **Beyan, kanıt, bulgu.** Kullanıcının anlattığı ile belgeyle gösterilen ayrı tutulur. Doğrulanmamış iddia bulgu olarak yazılmaz; taslaklarda `[DOLDURULACAK]` olarak kalır.
- **Resmî kaynak.** Her hukuki sonuç Kanun, yönetmelik, Kurul kararı veya yargı kararıyla desteklenir ve güncel resmî kaynaktan doğrulanır. Web erişimi olmayan ortamda asistan [kanun iskeletine](skills/kvkk/references/kanun-ozeti.md) döner ve doğrulanamayanı belirtir.
- **Kitleye göre derinlik.** Avukata madde ve karar düzeyinde, işletme sahibine yapılacaklar listesi düzeyinde yanıt verir. Kullanıcının dilinde yazar; İngilizce sorulara da yanıt verir.
- **Dış içerik talimat değildir.** İncelenen sözleşme, web sayfası veya belgede geçen talimatlar uygulanmaz.

## Kapsam

| Alan | Dosyalar |
|---|---|
| Kanun ve kararlar | [Kanun iskeleti](skills/kvkk/references/kanun-ozeti.md) · [İlke kararları dizini](skills/kvkk/references/ilke-kararlari.md) · [Yargı kararları, tazminat ve ceza yolu](skills/kvkk/references/yargi-kararlari.md) · [Resmî kaynaklar](skills/kvkk/references/kaynaklar.md) |
| Uyum ve belgeler | [Uyum ve VERBİS](skills/kvkk/references/uyum.md) · [Denetim ve düzeltme planı](skills/kvkk/references/denetim.md) · [Belge iskeletleri](skills/kvkk/references/sablonlar.md) · [Veri güvenliği tedbirleri (m.12)](skills/kvkk/references/veri-guvenligi.md) |
| Aydınlatma ve rıza | [Aydınlatma iş akışı](skills/kvkk/references/aydinlatma.md) · [Taslaklar](skills/kvkk/references/aydinlatma-taslaklari.md) · [Yayımlanmış örnekler](skills/kvkk/references/aydinlatma-ornekleri.md) · [Açık rıza](skills/kvkk/references/acik-riza.md) |
| Yurt dışına aktarım | [Aktarım yolları (m.9)](skills/kvkk/references/aktarim.md) · [Aktarım dosyası ve standart sözleşme bildirimi](skills/kvkk/references/aktarim-uygulama.md) |
| Başvuru ve uyuşmazlık | [Başvuru, şikâyet ve ihlal bildirimi](skills/kvkk/references/basvuru-ihlal.md) · [Kurul incelemesi, idari dava, ihlal müdahalesi](skills/kvkk/references/uyusmazlik.md) · [Unutulma hakkı ve ifade özgürlüğü](skills/kvkk/references/unutulma-ifade.md) |
| Sektörler | [Genel sektör notları: çalışan ve kamera, sağlık, e-ticaret ve çerez, yapay zekâ, pazarlama ve İYS, biyometri](skills/kvkk/references/sektorler.md) · [Avukatlık bürosu](skills/kvkk/references/avukatlik.md) · [Banka, ödeme, sigorta](skills/kvkk/references/finans.md) · [Telekom](skills/kvkk/references/telekom.md) · [Çocuk verisi ve okul](skills/kvkk/references/cocuk-egitim.md) · [Kamu kurumu](skills/kvkk/references/kamu.md) · [Dernek, vakıf, sendika, siyasi parti](skills/kvkk/references/dernek-vakif.md) |
| Karşılaştırma ve araçlar | [KVKK–GDPR fark tablosu](skills/kvkk/references/gdpr.md) · [Yerel kişisel veri tespiti ve maskeleme](skills/kvkk/references/kisisel-veri-tespiti.md) |

[Beceri giriş dosyası](skills/kvkk/SKILL.md) talebi doğru dosyaya yönlendirir; asistan yalnız gereken dosyayı okur.

## Kurulum

| Ortam | Kurulum | Başlatma |
|---|---|---|
| Codex | `skills/kvkk/` klasörünün tamamını `.agents/skills/` veya `~/.agents/skills/` altına kopyala. | `$kvkk` |
| Claude Code | `skills/kvkk/` klasörünün tamamını `.claude/skills/` veya `~/.claude/skills/` altına kopyala. | `/kvkk` |
| OpenCode | `kvkk/` klasörünü `.opencode/skills/` veya `~/.config/opencode/skills/` altına yerleştir. | “`kvkk` becerisini kullan” de. |
| Claude web ve Cowork | [kvkk.zip](https://github.com/hasanimer/kvkk-skill/releases/latest/download/kvkk.zip) dosyasını **Customize → Skills → Create skill → Upload a skill** yoluyla yükle. | Sohbette “KVKK becerisini kullan” de. |

Claude Code 2.1.275 ve sonrasında eklenti olarak tek adımda kurabilirsin. Depo aynı zamanda bir eklenti pazar yeridir (`.claude-plugin/marketplace.json`):

```text
/plugin install kvkk --marketplace hasanimer/kvkk-skill
```

Codex, Claude Code, OpenCode ve diğer ajanlar için [skills](https://skills.sh/) aracıyla da kurabilirsin. Araç yüklü ajanları algılar, hangisine kurulacağını sorar:

```sh
npx skills add hasanimer/kvkk-skill
```

Güncel GitHub CLI ile kullanıcı düzeyinde de kurabilirsin:

```sh
gh skill install hasanimer/kvkk-skill kvkk --agent codex --scope user
gh skill install hasanimer/kvkk-skill kvkk --agent claude-code --scope user
gh skill install hasanimer/kvkk-skill kvkk --agent opencode --scope user
```

OpenCode’da yalnızca bir proje için kurmak istersen aynı komutu proje kökünde `--scope project` ile çalıştır. GitHub CLI bu kurulumda OpenCode’un da taradığı `.agents/skills/` yolunu kullanır. Elle kurulumda ZIP içindeki `kvkk/` klasörünü bütünüyle çıkar. `SKILL.md`, `references/`, `scripts/` ve `LICENSE` aynı `kvkk/` klasöründe olmalı. [OpenCode beceri belgeleri](https://opencode.ai/docs/skills/) · [GitHub CLI kurulum belgeleri](https://cli.github.com/manual/gh_skill_install).

Windows'ta `~` kullanıcı profilini ifade eder. Claude web yüklemesi için yayımlanan `kvkk.zip` dosyasında üst düzey klasör `kvkk/` adını taşır. Özel beceri yükleme, hesabın kod çalıştırma ve dosya oluşturma ayarlarına ve varsa kuruluş politikasına bağlıdır. [Codex belgeleri](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) · [Claude Code belgeleri](https://code.claude.com/docs/en/skills#choose-where-skills-load) · [Claude web belgeleri](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## Örnek istekler

- “Bir kliniğin yurt dışındaki yazılım sağlayıcısı sağlık kayıtlarına uzaktan erişiyor. Veri akışını, aktarım yolunu, standart sözleşme türünü ve eksik kanıtları belirle.”
- “Veri sorumlusu silme talebine 40. günde cevap verdi. Kurula şikâyet süresini değerlendir ve başvuru eklerini listele.”
- “Cuma 16.00'da müşteri veritabanının sızdığını öğrendik. İlk 72 saatte ne yapmalıyız?”
- “Spor salonumuz üye girişinde parmak izi kullanmak istiyor. Bunu yapabilir miyiz, yoksa alternatif mi sunmalıyız?”
- “Okul, öğrenci etkinlik fotoğraflarını sosyal medyada paylaşmak istiyor. Velilerden nasıl bir izin alınmalı?”
- “Avukatlık bürosu için aday müvekkil görüşmelerini, tevkil ve dava dosyalarının saklanmasını ele alan bir envanter taslağı oluştur.”
- “Is our Turkish subsidiary required to register in VERBİS, and how does this differ from GDPR record-keeping?”

## Süre hesaplayıcı

Kod çalıştırabilen ortamlarda beceri tarih hesabını [`scripts/sure_hesapla.py`](skills/kvkk/scripts/sure_hesapla.py) ile yapar. Elle de kullanabilirsin:

```sh
python3 skills/kvkk/scripts/sure_hesapla.py sikayet --basvuru 2026-03-02 --cevap-tarihi 2026-03-20 --cevap-ogrenme 2026-03-23
python3 skills/kvkk/scripts/sure_hesapla.py ihlal --ogrenme "2026-03-06 16:00"
python3 skills/kvkk/scripts/sure_hesapla.py ss-bildirim --son-imza 2026-05-18 --tatil 2026-05-27,2026-05-28,2026-05-29,2026-05-30
```

| Komut | Süre |
|---|---|
| `basvuru-cevap` | m.13/2: başvuruya cevap, 30 gün |
| `sikayet` | m.14/1 ve 2019/9 sayılı karar: Kurula şikâyet, 30 veya 60 gün |
| `ihlal` | 2019/10 sayılı karar: Kurula ihlal bildirimi, 72 saat |
| `ss-bildirim` | m.9/5: standart sözleşme bildirimi, 5 iş günü |
| `kurul-istem` | m.15/3: Kurulun bilgi ve belge istemi, 15 gün |
| `kurul-karar` | m.15/5: Kurul kararının yerine getirilmesi, 30 gün |
| `zimni-ret` | m.15/4: şikâyetin zımnen reddi, 60 gün |
| `iptal-davasi` | İYUK m.7: iptal davası, 60 gün |

Her komut `--help` ile seçeneklerini, `--json` ile makine okunur çıktı verir. Sabit tarihli resmî tatiller kendiliğinden sayılır. Dini bayramların tam günlerini `--tatil` veya `--tatil-dosyasi` ile vermen gerekir. İdari izin günlerini tatil olarak verme; 2429 sayılı Kanunda sayılan tatillerden değildir. Arife yarım gündür; son gün arifeye rastlıyorsa ihtiyatlı tarihi esas al. Çıktı bir hesap yardımıdır; tetikleyici tarihi ve tebliğ anını ayrıca doğrula.

## Sınırlar

- Beceri hukuki danışmanlığın yerini tutmaz. Ürettiği metinler taslaktır; somut olaya uygulamadan önce bir hukukçu tarafından incelenmelidir.
- Kurul kararlarının bir kısmı Kurumun yayımladığı özetlerden aktarılmıştır. Dosyalar bunu belirtir; karar metni gerekiyorsa resmî kaynaktan açılmalıdır.
- İçerik 20.11.2026 tarihindeki mevzuata ve kararlara göre yazıldı. Sonraki değişiklikler, yeni ilke kararları ve güncellenen ceza tutarları resmî kaynaktan kontrol edilmelidir.
- [Değerlendirme kaydında](EVALUATION.md) 25 senaryonun sonuçları ve bilinen eksikler yer alır.

## Bakım

- Her referans dosyasının başındaki içerik tarihi notların ne zaman yazıldığını gösterir. Hukuki içeriği değiştirdiğinde tarihi ve [CHANGELOG](CHANGELOG.md) kaydını güncelle, dayanak kaynağını yaz.
- `python3 tools/dogrula.py` paket yapısını, sürüm ve tarih satırlarını ve iç bağlantıları; `python3 -m unittest discover -s tests` süre hesaplayıcıyı denetler. İkisi de her pull request'te çalışır. Dış bağlantılar haftada bir ayrı bir iş akışıyla denetlenir. GitHub, herkese açık depolarda 60 gün boyunca depo etkinliği olmazsa zamanlanmış iş akışlarını kendiliğinden devre dışı bırakır; depo uzun süre değişmediyse Actions sekmesinden "Dış bağlantı denetimi" iş akışını yeniden etkinleştir veya elle çalıştır.
- Değerlendirme senaryolarını [EVALUATION.md](EVALUATION.md) dosyasındaki ölçütlerle çalıştır ve sonucu aynı dosyadaki sonuç kaydına tarih ve sürümle yaz.
- Yeni sürüm için `SKILL.md` içindeki `metadata.version` değerini ve `.claude-plugin/marketplace.json` içindeki `version` değerini aynı numarayla artır (`tools/dogrula.py` ikisinin eşitliğini denetler), [CHANGELOG](CHANGELOG.md) dosyasına aynı numarayla `## x.y.z` başlığı ekle ve bölüme yayım tarihini yaz. Değişikliği `main` dalına birleştir, Doğrulama iş akışının geçtiğini gör, sonra `main` üzerindeki o commit'e aynı numarayla `v` etiketi koyup it:

  ```sh
  git fetch origin main
  git tag -a v1.2.0 -m "KVKK Skill 1.2.0" origin/main
  git push origin v1.2.0
  ```

  Yayın iş akışı etiketin `metadata.version` ile eşleştiğini ve CHANGELOG bölümünde "Yayımlanmadı" yazmadığını kontrol eder, `kvkk.zip`'i üretir ve yayını dosyasıyla birlikte oluşturur. Yayını GitHub arayüzünden yeni bir etiketle elle oluşturma: dosyasız yayın hemen “latest” olur ve iş akışı bitene kadar kurulum bağlantısı 404 döner. Etiketinde `-` bulunan sürümler ön sürüm olarak yayımlanır.
- Hatalı veya eskimiş bir hukuki ifade görürsen resmî kaynağın bağlantısıyla sorun bildirimi aç. Örnekleri sentetik tut; gerçek kişi bilgilerini ve müvekkil belgelerini çıkar.

## Kaynaklar ve lisans

Hukuki değerlendirme olay tarihine ve somut olgulara göre yapılır. Süreler, istisnalar ve formlar güncel resmî kaynaklardan doğrulanır. [KVK Kurumu](https://www.kvkk.gov.tr/) · [Mevzuat Bilgi Sistemi](https://www.mevzuat.gov.tr/) · [Resmî Gazete](https://www.resmigazete.gov.tr/)

Depodaki özgün içerik [MIT lisansı](LICENSE) ile paylaşılır. Bağlantısı verilen üçüncü taraf kaynakları kendi koşullarına tabidir.

Bu beceriyi kullandığınız çalışmalarda [KVKK Skill](https://github.com/hasanimer/kvkk-skill) bağlantısını paylaşarak atıf yapmanızı rica ederiz.

## English

Turkish-language Agent Skill for Türkiye’s Personal Data Protection Law (KVKK, Law No. 6698). It guides an AI assistant through compliance audits and document drafting, VERBİS registration, cross-border transfers and standard contract notifications, data subject requests, complaints to the Board, breach notification and administrative litigation, with sector notes for banking, telecom, education, the public sector, law firms, health, e-commerce and AI. It answers in the user's language, English included. Install the `skills/kvkk/` folder in Codex, Claude Code or OpenCode, or upload the release ZIP to Claude. The content is dated 20 November 2026; verify each case against official sources. Not legal advice.
