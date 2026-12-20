---
name: flow-video
description: Google Flow (Agent modu) ile kesit kesit AI ürün videosu üretim hattı. Kullanıcı ürün videosu senaryosu verdiğinde, "flow promptu yaz", "ürün videosu yapalım", "NitroGaraj videosu", "drive'daki gibi video" dediğinde kullan. Senaryoyu çekimlere böler, gerekli referans görsellerini indirir, Flow Agent'a yapıştırılacak tek detaylı promptu yazar. Ürün araştırması için değil (urun-incele).
---

# Flow ürün videosu

İş bölümü: kullanıcı senaryoyu verir → sen referansları indirir ve promptu yazarsın → kullanıcı ikisini Flow'a atar → Flow önce görselleri, sonra videoları üretir.

## Kaynaklar
- Çalışma klasörü: `%USERPROFILE%\flow-video\<marka>\<YYYY-MM-DD-konu>\`. İçinde `referans/` ve `prompt.md`. Klasör yoksa oluştur.
- NitroGaraj referansları (varsa): `%USERPROFILE%\flow-video\nitrogaraj\referans\`. Ekibin klipleri, bitmiş kurgular (`araba1`, `arababim`, `arababjk`) ve kareler (`urun-kutu`, `urun-jantta`, `arac-*`, `karakter-*`). Yoksa kullanıcıya ekipten istemesini söyle; olmadan da devam edilebilir.
- Drive (erişim varsa): Dropshipping Ekip > Ürün Videoları > NitroGaraj Sibop Işığı. Yeni iş başında yeni klasör var mı bak. Yalnız oku.

## Akış
1. Senaryoyu oku. Yalnız sonucu değiştiren eksik varsa tek seferde sor; gerisini aşağıdaki standarda göre seç ve söyle.
2. Çekim listesi çıkar (5-7 çekim).
3. Referans listesini çıkar, görselleri indir, her birini açıp bak. Filigranlı, bulanık, yanlış model/yıl olanı at.
4. `prompt.md` yaz: tek parça İngilizce Flow Agent promptu. Türkçe konuşma varsa cümleyi Türkçe bırak.
5. Teslim et (kullanıcı kuralı, 2026-12-16; istenmesini bekleme):
   - Flow'a yüklenecek bütün görseller tek klasörde dursun: `<iş klasörü>\referans\`. Ortak klasörden kullanılanları da buraya kopyala; içinde yüklenmeyecek görsel kalmasın.
   - Promptu panoya kopyala ve klasörü kullanıcının bilgisayarında aç (PowerShell):
     `Set-Clipboard -Value ([IO.File]::ReadAllText("<iş klasörü>\prompt.md",[Text.Encoding]::UTF8)); Start-Process explorer.exe "<iş klasörü>\referans"`
   - Panoyu geri okuyup `prompt.md` ile aynı olduğunu doğrula (Türkçe harfler bozulmasın).
   - Mesajda yalnız kısa çekim özeti, dosya adları ve açık noktalar olsun; uzun promptu sohbete tekrar yazma.
6. Kullanıcı çıktıyı getirince kare kare kontrol et; yalnız bozuk çekim için düzeltme promptu yaz.

## Video standardı (referanslardan ölçüldü)
- Bitmiş video 13-17 sn, dikey 9:16. Her çekim ayrı klip: ~4 sn üretilir, kurguda 2-3 sn kullanılır. Asıl hareket ilk 2,5 saniyede bitsin; AI hataları genelde sonda çıkıyor (`kadinlar-teker` klibinde araba geri geliyor).
- Klip içinde kesme yok, tek hareket, tek kamera hareketi. Ekranda yazı, logo, altyazı yok; yazı kurguda eklenir.
- Görünüm: gece, telefonla çekilmiş gibi, sokak lambası ışığı, hafif el titremesi, gerçek ten ve ıslak zemin dokusu. Stüdyo/sinema parlaklığı yok.
- Tanınan Türk mekânı (stat çevresi, Boğaz, taş sokak, market). Mekân hook'un parçası.
- Aynı araba, aynı kişiler, aynı kıyafet bütün çekimlerde. Plakalar boş beyaz.

Kurgu iskeleti:
| Sıra | Çekim | Örnek |
|---|---|---|
| 1 | Hook: tepki, utanma, rekabet veya kaza | LED şerit saran adam; kolayı düşüren adam; tekeri gösterip gülen iki kadın |
| 2 | Gerilimi büyüt (isteğe bağlı) | Şerit yolda kopar, rakip taraftar güler |
| 3 | Ürün: elde kutu veya raf, yavaş yaklaşma | `elde-kutu` |
| 4 | Jantta tek sibop, yavaş yaklaşma | `sibop-yakin` |
| 5 | Ödül: gece sürüş, dönen tekerde tam ışık halkası, asfaltta yansıma | `surus-atki` |
| 6 | Tepki dönüşü (isteğe bağlı) | Gülen rakipler şaşkın |

## Ürün doğruluğu (sibop ışığı)
- Krom/metal gövde + şeffaf uzun başlık, içinde ışık. Her tekerde **bir** tane, sibop ucunda.
- Araç dururken yalnız küçük kapak yanar. Tam halka yalnız teker dönerken görünür. LED şerit ürün değildir, yalnız "yanlış çözüm" olarak gösterilebilir.
- Renk ve kutudaki adet, satılan paketle aynı olmalı; emin değilsen sor.

## Referans indirme
- Her öğe için ayrı görsel: araç (ön-yan, arka-yan, jant), mekân, kıyafet/aksesuar, ürün. Ürün ve araç sade arka planda, mekân insansız olsun (Google'ın önerisi).
- Kaynak: Pinterest, sonra üretici basın görselleri, Wikimedia, Unsplash/Pexels. İsimlendir: `01-arac-on.jpg`, `02-mekan.jpg`. Kaynak adreslerini `referans/kaynaklar.md` dosyasına yaz.
- **Yüzler:** internetten rastgele gerçek bir kişinin yüzünü indirme; reklamda izinsiz yüz kullanımı olur. Yüzü Flow'a tarifle ürettir (yaş, saç, sakal, ifade), çıkan görseli karakter referansı yap. Kullanıcının veya izni olan birinin fotoğrafı varsa o kullanılır. Pinterest'ten poz, saç stili ve kıyafet fikri alınabilir.
- Arma ve sponsor logosu yerine renk ve çizgi tarifi kullan.

## Flow bilgisi (Google yardım sayfaları, 2026-12-16; değişmiş olabilir)
- Prompt kutusunda **Agent** açılır, görseller kutuya sürüklenir. Agent varsayılan olarak kredi harcamadan önce izin ister.
- Görsel: Nano Banana 3, en çok 14 referans. Video: Omni Flash 1.2 (3-10 sn, abonelikte 15) veya Veo 3.1 Lite (başlangıç karesiyle 4/6/8 sn, ingredients ile yalnız 8 sn).
- Bu yüzden yol: önce her çekimin karesi, onaydan sonra o kare **başlangıç karesi** olarak 4 sn video.

## Prompt şablonu
Köşeli parantezleri doldur, kullanılmayan satırı sil.

```text
You are producing a vertical 9:16 short product ad made of [N] separate clips. Work in phases and stop for my approval after each phase.

GOAL: [one sentence: story + feeling]

REFERENCES (attached)
- [01-arac-on.jpg]: the hero car. Keep model, colour, wheels identical in every shot.
- [02-mekan.jpg]: location and light only. Do not copy people from it.
- [urun-kutu.png]: the exact product. Never redesign it.

GLOBAL LOOK: real smartphone footage at night, [light], slight handheld shake, natural skin texture, realistic reflections. No cinematic grading, no text, no captions, no logos, no watermark. Licence plates blank white.

PRODUCT RULES: LED tyre valve cap, metal base with a clear elongated tip glowing [colour]. Exactly one per wheel, on the valve stem. Wheel still: only the small cap glows. Wheel spinning: the light draws one thin continuous ring. Never an LED strip on the rim.

PHASE 1 - CHARACTERS: create fictional people, not resembling any real person.
- [NAME A]: [age, build, hair, face, outfit, props]
Make one clean full-body image of each on a plain background. Reuse them unchanged.

PHASE 2 - KEYFRAMES: one 9:16 image per shot, using the references and approved characters.
PHASE 3 - VIDEO: animate each approved keyframe as its start frame. 4 seconds, one continuous take, main action finished within 2.5 seconds.

SHOT 1 - [name]
Keyframe: [framing, who is where, background, light]
Action: [one movement, with timing]
Camera: [static / slow push-in / tracking from a car alongside]
Audio: [ambient sounds; Turkish line in quotes with speaker, or "no speech"; no music]

[SHOT 2...N]

CONSISTENCY CHECK before showing me anything: same car, wheels, faces and outfits; correct hands; correct product; nothing appears, disappears or reverses direction. Regenerate failures.

Start with Phase 1 only.
```

## Teslimden önce
- Her çekimde tek hareket var mı, hook ilk karede anlaşılıyor mu, ürün kuralları tutuyor mu?
- Promptta adı geçen her dosya klasörde var mı, açılıp bakıldı mı?
- İş bitince iş klasörüne `notlar.md` yaz: tarih, konu, tutan ve bozulan çekimler.
