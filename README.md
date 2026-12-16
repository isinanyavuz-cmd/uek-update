# UYAP Evrak Kaydedici — güncellemeler

Bu depo yalnız programın yayınlanmış sürümlerini taşır; kaynak kod burada değildir. Program açılışta buradaki son
sürüme bakar ve yeni sürüm varsa kişiye sorup kendini günceller.

## Yeni sürüm yayınlamak

1. EXE'yi üret (`tools/komutlar/exe_uret.cmd`). `dist` klasöründe iki dosya çıkar:
   `UyapEvrakKaydedici.exe` ve `surum.json`.
2. Bu depoda **Releases → Draft a new release**: etiket `v<sürüm>` (ör. `v0.10.0`, `surum.json`'daki numara).
3. İki dosyayı ekle, **Publish release**. "Set as the latest release" işaretli olmalı.

`surum.json` biçimi:

```json
{"surum": "0.10.0", "dosya": "UyapEvrakKaydedici.exe", "sha256": "…", "boyut": 12345678}
```

Program yalnız daha yüksek numaralı sürüme güncellenir; indirilen dosyanın boyu ve SHA-256 özeti tutmazsa
hiçbir şey değiştirmez.

## Kurallar

- Bu depoya yalnız sürüm sahibi yazar.
- Depo açıktır: buraya kişisel veri, dosya numarası, parola ya da belirteç konmaz.
