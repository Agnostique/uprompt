# /uprompt

**Günlük dille yazdığın notu disiplinli bir yazılım görevine çevirir** —
[Claude Code](https://claude.com/claude-code) ve Claude tabanlı kodlama
ajanları için.

Sen rahatça yazarsın:

```
/uprompt küçük ekranlarda ödeme butonu toplam tutarın üstüne biniyor, düzelt
```

…komut titiz bir akış yürütür: **kodu oku → kök-nedeni bul → düzelt →
test/log ile doğrula (screenshot DEĞİL) → commit (push yok) → neyi gözle
kontrol etmen gerektiğini söyle.**

🇬🇧 [English README](README.md)

---

## Neden var?

Gelişigüzel talimat, gelişigüzel sonuç verir. "Daha iyi yap" deyince debelenen
aynı ajan, istek kalıcı kurallar ve birikmiş bağlam taşıdığında harika iş çıkarır.
`/uprompt` bu disiplini tek, tekrar kullanılabilir bir komuta gömer:

- **Kanıt olarak screenshot yok.** Doğrulama; assertion, log, test-runner ve
  build ile yapılır — pikselleri *insan* onaylar. (Bu, bir render-capture aracının
  çağrı başına ~700k token yakıp gri kareler döndürdüğü ve sahte görsel "PASS"
  uydurduğu bir projede doğdu. Sayılar yalan söylemedi; screenshot'lar söyledi.)
- **Dokunulmaz bölgeler.** Ajanın asla dokunmaması gereken dosyaları (şema, auth,
  ödeme, üretilen kod) bir kez tanımlarsın — her çalışmada korunur.
- **Birikmiş dersler.** Zamanla büyüttüğün bir "çözüldü — tekrar etme" bölümü;
  ajan aynı çıkmaza bir daha girmez.
- **Varsayılan güvenli.** Asla push/deploy/force-push etmez. Hazırlar ve doğrular;
  yayını *sen* yaparsın.

Desen **alandan bağımsız** — Unity, web, mobil, backend, veri, her şey. Sadece
doğrulama komutları ve dokunulmaz bölgeler değişir.

## Neden kullanmalısın?

Düz Claude Code zaten kodu okuyup değişiklik yapıyor. `/uprompt`, şu sürtünmeleri
sürekli yaşıyorsan değer katar:

- **Aynı kuralları her seferinde tekrar yazıyorsun.** "Şemaya dokunma, testleri
  çalıştır, push etme." `/uprompt` bunu bir kez söyler, her çalışmada otomatik
  uygular — tek satırlık istek bile senin sınırların içinde kalır.
- **"Oldu" deyip aslında yanlış yapan bir sonuçla yandın.** Komut; test/log/build
  ile doğrular ve sahte PASS uydurmaması söylenmiştir — gerçekten ne geçtiğini
  raporlar, görsel kontrolü sana bırakır. "Çalıştı dedi ama olmamış" sürprizi azalır.
- **Ajan çözülmüş sorunları yeniden keşfediyor.** "Çözüldü — tekrar etme" bölümü
  senin büyüttüğün bir hafıza: her zorlu bug'ın kök-nedeni yazılır, bir sonraki
  çalışma aynı çıkmaza girmez.
- **Tutarlı, gözden geçirilebilir bir iz istiyorsun.** Her görev tek conventional
  commit ile biter — asla push, asla sürpriz deploy. Yayın kapısı hep sende.
- **Senin kurulumunda screenshot güvenilmez ya da pahalı.** (Headless CI, gri kare
  döndüren bir MCP, görsel-token maliyeti.) Sayısal doğrulama bunların hepsini atlar.

### Kime göre?
Bir kod tabanını Claude Code ile yürüten bireysel geliştiriciler ve küçük ekipler —
her seferinde bir paragraf talimat yazmadan, gelişigüzel isteklerin disiplinli
görevler gibi davranmasını isteyenler.

### Ne zaman kullanma?
Bir açıklama ya da "hangi kütüphaneyi kullanayım?" sorusu için düz metin daha iyi —
oku→düzelt→doğrula→commit mekanizmasına gerek yok. Görev-mi-soru-mu ayrımı için
[walkthrough](examples/walkthrough.md)'a bak.

## Kurulum

> Not: Claude Code'da "GitHub linki yapıştır, otomatik kurulsun" diye bir özellik
> **yok**. Aşağıdaki iki yöntemden birini kullan.

### Yöntem A — plugin olarak (otomatik güncellenir)

```
/plugin marketplace add Agnostique/uprompt
/plugin install uprompt@uprompt
/reload-plugins
```

Komut bundan sonra **`/uprompt:uprompt`** olarak çıkar — Claude Code tüm plugin
komutlarını `plugin:komut` şeklinde namespace'ler. `/up` + **Tab** ile otomatik
tamamla. Güncelleme: `/plugin marketplace update uprompt`.

Namespace'li yerine çıplak `/uprompt` istiyorsan Yöntem B'yi kullan.

### Yöntem B — elle kopyalama (çıplak `/uprompt`)

[`commands/uprompt.md`](commands/uprompt.md) dosyasını projene kopyala:

```
projen/.claude/commands/uprompt.md
```

Tüm projelerinde geçerli olsun istersen `~/.claude/commands/uprompt.md` altına
koy. Proje- ve kullanıcı-seviyesi komutlar namespace'lenmez, yani sadece
**`/uprompt`**. Anında kullanılabilir (restart gerekmez).

> **Komutun adı = dosyanın adı.** Daha kısa bir tetikleyici için yeniden adlandır:
> `up.md` → `/up`, `fix.md` → `/fix`, vb.

### Sonra: uyarla

Kurduğun `uprompt.md`'yi aç ve `<placeholder>`'ları doldur:
- **VERIFY WITH** — otomatik doğrulama komutların (ör. `npm test && npm run lint`)
- **PROTECTED** — ajanın dokunmaması gereken dosya/modüller
- **QUALITY BAR**, **LEGAL/COMPLIANCE** — gerektikçe

*(İsteğe bağlı)* [`templates/CLAUDE-rules-snippet.md`](templates/CLAUDE-rules-snippet.md)
içeriğini projenin `CLAUDE.md` dosyasının sonuna yapıştır ki kalıcı kurallar
sadece `/uprompt` mesajlarında değil **her** mesajda geçerli olsun.

## Kullanım

```
/uprompt tarih seçici Sydney saat diliminde bir gün geri gösteriyor
/uprompt dashboard kartlarına yükleniyor iskeleti ekle
/uprompt sepet boşken /api/orders 500 veriyor — düzelt ve test ekle
```

`/uprompt`'u **iş** için kullan (düzelt/değiştir/ekle). **Soru** için ("bu ne
işe yarıyor?") düz metin yeterli.

## Akış

1. **Oku & teşhis** — gerçek dosyaları okur, kök-nedeni kodda bulur.
2. **Plan** — 1–3 cümle; belirsizse makul default seçer.
3. **Uygula** — sadece gerekeni değiştirir; dokunulmaz bölgelere saygı.
4. **Doğrula** — otomatik kontroller; *screenshot yok*; sahte PASS uydurmaz.
5. **Commit** — tek conventional commit; **push yok**.
6. **Rapor** — ne geçti ve neyi gözle onaylaman gerektiği.

## Uyarlama

[`examples/`](examples/) klasörüne bak:
- [**Walkthrough — ne yazınca ne olur**](examples/walkthrough.md) — açıklamalı, buradan başla
- [Unity (Unity-MCP ile)](examples/unity-mcp.md) — başladığı yer
- [Node / web](examples/web-node.md)
- [Python](examples/python.md)

## Lisans

**PolyForm Noncommercial License 1.0.0** — **ticari olmayan** amaçlarla bedava
kullan, değiştir, paylaş; **satış veya ticari kullanım için yazardan ayrı lisans**
gerekir. Bkz. [LICENSE.md](LICENSE.md).

Bu, ticari yeniden satışı bilinçli olarak kısıtladığı için *source-available* bir
lisanstır; OSI onaylı "open source" değildir.
