# Better Turkey: New Rise — Hearts of Iron IV Modu

**Türkiye** için **alternatif tarih** modu — Paradox **Hearts of Iron IV**.

- **Oyun içi ad:** `Better Turkey: New Rise`
- **Mod sürümü:** `1.0`
- **Desteklenen oyun sürümü:** `1.19.*`
- **Kategoriler (tags):** Alternative History, Events, National Focuses, Gameplay, Historical, Military
- **Dil:** `localisation/english` (`l_english`)
- **Yapay zeka destekli:** Evet; bu mod yapay zeka desteğiyle hazırlanmıştır. İçerik kapsamlı oyun içi testten geçmemiş olabilir; hatalar çıkabilir.

## İçerik

Repo kökü = mod klasörü. Varsa klasörler:

- `common/` — `characters`, `country_leader`, `decisions`, `ideas`, `military_industrial_organization`, `national_focus`, `scripted_effects`
- `events/` — `BftB_Turkey.txt`, `BTNR_events.txt`
- `history/`
- `localisation/english/`
- `sound/`
- `descriptor.mod`

**Not:** `descriptor.mod` içinde `picture="thumbnail.png"` yazıyor ancak repo'da `thumbnail.png` dosyası **yok**. Küçük resim görünmez; istersen `picture=` satırını kaldırabilir veya bir `thumbnail.png` ekleyebilirsin.

## Kurulum (Hearts of Iron IV)

1. Bu repo'nun **içindeki dosyaları** şu klasöre kopyala/clone'la:
   `.../Hearts of Iron IV/mod/BetterTurkeyNewRise`
2. `.../Hearts of Iron IV/mod/` dizininde `BetterTurkeyNewRise.mod` adında bir dosya oluştur; içine repo'daki `descriptor.mod` içeriğini koyup `path` satırını ekle:

   ```
   name="Better Turkey: New Rise"
   path="mod/BetterTurkeyNewRise"
   supported_version="1.19.*"
   ```

3. Başlatıcıda (Launcher) modu etkinleştir, **yeni oyun** başlat.

## Lisans

MIT — bkz. `LICENSE`. Vanilla HOI4 / Paradox içeriği kendi şartlarına tabidir.
