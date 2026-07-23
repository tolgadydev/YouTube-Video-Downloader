# YouTube Downloader

`yt-dlp` kullanarak YouTube videolarını indiren basit bir Python betiği. Betik çalıştırıldığında bir video bağlantısı ister ve videoyu mevcut çalışma dizinine indirir.

## Gereksinimler

- Python 3.8+
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- (Önerilir) [FFmpeg](https://ffmpeg.org/) — ayrı gelen ses/görüntü akışlarının birleştirilmesi için

## Kurulum

Sanal ortam oluşturup bağımlılığı kurun:

```bash
python -m venv .venv
```

Windows (PowerShell):

```bash
.venv\Scripts\activate
```

Linux / macOS:

```bash
source .venv/bin/activate
```

Ardından:

```bash
pip install yt-dlp
```

## Kullanım

```bash
python main.py
```

Betik bağlantıyı sorar:

```
Enter the YouTube video URL: https://www.youtube.com/watch?v=...
```

Video, betiğin çalıştırıldığı dizine `<video başlığı> [<video id>].mp4` biçiminde kaydedilir.

## Yapılandırma

İndirme ayarları [main.py](main.py) içindeki `ydl_opts` sözlüğünden değiştirilir:

```python
ydl_opts = {'format': 'best'}
```

Sık kullanılan birkaç seçenek:

| Ayar | Açıklama |
| --- | --- |
| `'format': 'best'` | Tek dosya halinde en iyi kalite (varsayılan) |
| `'format': 'bestvideo+bestaudio'` | En yüksek kalite; birleştirme için FFmpeg gerekir |
| `'format': 'bestaudio'` | Yalnızca ses |
| `'outtmpl': 'indirilenler/%(title)s.%(ext)s'` | Çıktı klasörü ve dosya adı şablonu |

Tüm seçenekler için [yt-dlp belgeleri ne](https://github.com/yt-dlp/yt-dlp#usage-and-options) bakabilirsiniz.

## Dosya yapısı

```
YouTubeDownLoader/
├── main.py      # İndirme betiği
└── README.md
```

## Not

Bu araç yalnızca kişisel kullanım ve indirme hakkına sahip olduğunuz içerikler içindir. YouTube'un hizmet şartlarına ve geçerli telif hakkı yasalarına uymak kullanıcının sorumluluğundadır.
