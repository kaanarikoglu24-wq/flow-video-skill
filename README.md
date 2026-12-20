# flow-video (Claude Code skill)

Google Flow (Agent modu) ile kesit kesit AI ürün videosu çıkarmak için Claude Code skill'i. Senaryoyu verirsin; Claude çekim listesini çıkarır, referans görselleri indirir ve Flow Agent'a yapıştırılacak tek promptu yazar. Prompt panoya kopyalanır, görsel klasörü açılır.

## Kurulum (Windows, PowerShell)

```powershell
git clone https://github.com/kaanarikoglu24-wq/flow-video-skill.git "$env:TEMP\flow-video-skill"
Copy-Item -Recurse -Force "$env:TEMP\flow-video-skill\flow-video" "$env:USERPROFILE\.claude\skills\"
```

Claude Code'u yeniden aç. Kontrol: sohbete "ürün videosu yapalım" yaz, skill devreye girmeli.

## Kullanım

- "NitroGaraj videosu yapalım, senaryo şu: ..." gibi senaryoyu ver.
- Çıktı: `%USERPROFILE%\flow-video\<marka>\<tarih-konu>\` içinde `prompt.md` ve `referans\` klasörü.
- Flow'da Agent'ı aç, `referans\` içindeki görselleri sürükle, panodaki promptu yapıştır.

## Notlar

- Ekibin NitroGaraj referans klipleri ve kareleri bu repoda yok. Varsa `%USERPROFILE%\flow-video\nitrogaraj\referans\` içine koy; yoksa skill onlarsız da çalışır.
- Güncellemek için kurulum komutlarını tekrar çalıştır.
