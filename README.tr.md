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

## Kurulum

1. Komutu projene kopyala:
   ```
   projen/.claude/commands/uprompt.md
   ```
   (Bu reponun `.claude/commands/uprompt.md` dosyasını kopyala.) Tüm projelerinde
   geçerli olsun istersen `~/.claude/commands/uprompt.md` altına koy.

2. `.claude/commands/uprompt.md`'yi aç ve `<placeholder>`'ları doldur:
   - **VERIFY WITH** — otomatik doğrulama komutların (ör. `npm test && npm run lint`)
   - **PROTECTED** — ajanın dokunmaması gereken dosya/modüller
   - **QUALITY BAR**, **LEGAL/COMPLIANCE** — gerektikçe

3. *(İsteğe bağlı)* [`templates/CLAUDE-rules-snippet.md`](templates/CLAUDE-rules-snippet.md)
   içeriğini projenin `CLAUDE.md` dosyasının sonuna yapıştır ki kalıcı kurallar
   sadece `/uprompt` mesajlarında değil **her** mesajda geçerli olsun.

Bu kadar — `/uprompt` anında kullanılabilir (restart gerekmez).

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
- [Unity (Unity-MCP ile)](examples/unity-mcp.md) — başladığı yer
- [Node / web](examples/web-node.md)
- [Python](examples/python.md)

## Lisans

**PolyForm Noncommercial License 1.0.0** — **ticari olmayan** amaçlarla bedava
kullan, değiştir, paylaş; **satış veya ticari kullanım için yazardan ayrı lisans**
gerekir. Bkz. [LICENSE.md](LICENSE.md).

Bu, ticari yeniden satışı bilinçli olarak kısıtladığı için *source-available* bir
lisanstır; OSI onaylı "open source" değildir.
