# Trader Defteri, Defter Botu ve Defter Terminal

[English](README.md) · **Türkçe**

**İşlemlerini kaydet, alarmlarını Telegram'da al, piyasayı tek hesaptan izle.**

Trader Defteri; web, Android ve iOS'ta çalışan, risk ve disiplin takibi olan bir işlem günlüğüdür.
Defter botu aynı hesaba bağlı bir Telegram asistanıdır: TradingView alarmlarını iletir,
hedef özetlerini gönderir ve onayladığın işlemi deftere kaydeder. Defter Terminal; grafik,
izleme listesi, ekonomik takvim, Backtest Lab ve Portföy Lab'ı düzenlenebilir tek bir
piyasa çalışma alanında toplar. İşlem günlüğü terminalden bağımsız çalışır.

| Bağlantı | Kullanım |
| --- | --- |
| [Trader Defteri — canlı uygulama](https://app.mehmetfatihdogan.com.tr/) | Web uygulaması; hesapla giriş |
| [Defter Terminal — canlı uygulama](https://terminal.mehmetfatihdogan.com.tr/) | Piyasa çalışma alanı; yetkili hesapla giriş |
| [Tanıtım sitesi](https://defter.mehmetfatihdogan.com.tr/) | Ürün özellikleri, ekranlar ve sık sorulan sorular |
| [Defter botu](https://defter.mehmetfatihdogan.com.tr/telegram-botu.html) | Ekranlar, kurulum adımları ve gizlilik ayrıntıları |
| [Terminal ekran görüntüleri](https://defter.mehmetfatihdogan.com.tr/defter-terminal.html) | Örnek verilerle masaüstü, mobil, Backtest Lab ve Portföy Lab ekranları |

## Trader Defteri

![Trader Defteri: masaüstünde ve iPhone'da performans özeti, açık pozisyonlar ve aylık hedef](assets/trader-defteri.webp)

- **İşlem günlüğü:** giriş/çıkış, yön, miktar, komisyon ve işlem notları; takvimden gün seçme; açık ve kapalı pozisyon takibi.
- **Toplu ekleme:** Excel, CSV veya PDF ekstresini içe aktarma, önizlemede kayıtları düzeltme ve son aktarımı geri alma.
- **Performans analizi:** kazanma oranı, kâr faktörü, düşüş, dönem filtreleri; yön, ay ve haftanın günü dağılımları.
- **Disiplin:** plan dışı işaretlemeli işlem kuralları, disiplin puanlı günlük notlar ve haftalık değerlendirme.
- **Hedef ve risk:** USD, TL veya gram altın cinsinden aylık hedefler; pozisyon büyüklüğü ve risk/ödül hesabı.
- **Cüzdan ve ödemeler:** nakit, banka, birikim, borç ve alacaklar; gelir-gider dağılımı; ödeme takvimi.
- **Rapor ve yedek:** A4 performans raporu ve kayıtların tek dosyayla yedeği.
- **Hesap güvenliği:** iki adımlı doğrulama, uygulama içinden hesap silme, açık ve koyu tema.
- **Web ve mobil:** tarayıcı arayüzü ile Flutter tabanlı Android/iOS uygulaması; aynı hesap üzerinden veri eşitleme.

## Defter botu

<p>
  <img src="assets/bot-alarm.webp" alt="Defter botu: sembol, zaman aralığı ve fiyatla TradingView alarmı" width="260">
  <img src="assets/bot-ozet.webp" alt="Defter botu: hedef ve haftalık işlem özeti" width="260">
  <img src="assets/bot-yapay-zeka.webp" alt="Defter botu: kendi notlarına dayanan grafik yorumu" width="260">
</p>

- **TradingView alarmları:** kişisel webhook adresin üzerinden alarmlar sembol, zaman aralığı ve fiyatla Telegram'a düşer; bir sembolü geçici olarak susturabilirsin.
- **Hedef ve işlem özetleri:** aylık hedefi, haftalık veya aylık sonucu sor; hafta sonu pozisyon ve seans açılışı hatırlatmaları al; sessiz saatler ayarlanır.
- **Onaylı kayıt:** işlemi tek mesajla yaz, taslağı sohbette kontrol et; onayladığında deftere, telefona ve web'e kaydedilir, onaylamadan hiçbir şey yazılmaz.
- **Notlarını okuyan yorum:** grafik fotoğrafı gönder, kendi notlarına dayanan yorum iste; yapay zekâ kısmı kendi OpenRouter hesabınla çalışır.
- **Hatırlatmalar:** `/hatirlat 18:30 stopu kontrol et` gibi hatırlatmalar ve bekleyenlerin listesi.
- **Gizlilik:** bot yalnız bağlı hesabının kayıtlarını okur; sohbet bağlamı 24 saat, alarmlar 30 gün saklanır, grafik fotoğrafları bellekte işlenir ve saklanmaz.

Bot, Trader Defteri hesabının parçasıdır; ürün emir iletmez ve al-sat önerisi vermez.

## Defter Terminal

![Defter Terminal: masaüstünde izleme listesi, grafik, defter pozisyonları, işlem performansı, haberler ve ekonomik takvim; iPhone'da alarm akışı](assets/defter-terminal.webp)

- **Özelleştirilebilir düzen:** yeniden konumlandırılabilen kartlar, kaydedilen çalışma alanı düzeni; turuncu ve mavi tema.
- **Piyasa takibi:** TradingView grafikleri, sembol izleme listeleri, haberler ve ekonomik takvim.
- **Alarm akışı:** TradingView alarmları akışa düşer; alarmdan açılan işlemin sonucu yanında görünür.
- **Defter panelleri:** işlem performansı, açık pozisyon ve disiplin bilgilerini salt okunur gösterme.
- **Mobil web düzeni:** küçük ekranda grafik, alarm ve defter panellerine sekmelerle erişim.
- **Backtest Lab:** Pine ile yazdığın ya da görsel editörde kurduğun stratejiyi geçmiş mumlarda komisyon ve kayma ayarlarıyla test et; işlemleri mum mum tekrar oynat, en iyi ayarı ara ve stratejinin görmediği dönemde sına, sermaye eğrisi ve düşüşü al-tut ile karşılaştır. Araştırma sunucuda çalışır, strateji kodu dış servise gönderilmez, ayrı erişim gerektirir. Geçmiş sonuçlar gelecekteki getiriyi garanti etmez.
- **Portföy Lab:** sanal sermayeyi varlıklara elle dağıt ve fiyat şokları altında senaryoları karşılaştır; cüzdandaki gerçek kayıtlar değişmez.

![Defter Terminal Backtest Lab: strateji sonucu, al-tut ile karşılaştırmalı sermaye eğrisi ve dönem metrikleri](assets/backtest-lab.webp)
![Defter Terminal Portföy Lab: senaryo, varlık dağıtımı ve dağılım haritası](assets/portfoy-lab.webp)

Ekran görüntüleri ürünlerin kendi arayüzlerinden, kurgusal demo verileriyle hazırlanmıştır.

## Teknoloji

| Katman | Teknoloji ve görevi |
| --- | --- |
| Trader Defteri web | HTML, CSS, JavaScript; Chart.js ile performans grafikleri |
| Trader Defteri API | Node.js, Express; hesap, işlem kayıtları ve eşitleme uçları |
| Kalıcı veri | PostgreSQL; kullanıcı ve işlem kayıtları |
| Mobil | Flutter, Dart; yerel SQLite ve API eşitlemesi |
| Telegram botu | Defter API'sinde Telegram webhook'u; TradingView alarm webhook'ları; isteğe bağlı yapay zekâ için kullanıcının kendi OpenRouter hesabı |
| Terminal | Next.js, React, TypeScript; düzenlenebilir kartlar, React Flow ile görsel strateji editörü, sunucu tarafı veri köprüleri; girişi defter üzerinden devralır |
| Backtest worker | Ağ erişimi olmayan, ayrı ve yalıtılmış konteyner; iş kuyruğu ve yerel veri kümeleriyle beslenir |
| Piyasa görünümü | TradingView, fiyat sağlayıcıları, haber/rapor akışları |
| Dağıtım | Docker, ters proxy ve HTTPS; ayrı uygulama servisleri |

## Mimari

```mermaid
flowchart LR
    Web[Trader Defteri web] --> API[Node.js / Express API]
    Mobile[Flutter mobil] --> Local[(Yerel SQLite)]
    Mobile --> API
    API --> DB[(PostgreSQL)]
    TV[TradingView alarmları] -->|Webhook| API
    API <--> Bot[Telegram sohbeti]
    API -.->|Kullanıcının kendi anahtarı| AI[OpenRouter]
    Terminal[Defter Terminal / Next.js] -->|Giriş devri, salt okunur özet ve alarmlar| API
    Terminal --> Market[Piyasa fiyat ve grafik kaynakları]
    Terminal --> Reports[Haber ve rapor kaynakları]
    Terminal --> Queue[(İş kuyruğu ve veri kümeleri)]
    Queue --> Worker[Yalıtılmış backtest worker]
```

İşlem günlüğü, bot ve terminal aynı hesabı kullanır ama ayrı servisler olarak çalışır:
bot ve TradingView webhook'u defter API'sindedir, bot işlemi veya notu yalnız onayından
sonra yazar. Terminal girişi defter üzerinden devralır, defterin özetlerini ve alarmlarını
okur; defter kayıtlarını değiştirmez, düzenlerini ve backtest verilerini kendi tarafında
tutar. Backtest'ler ağ erişimi olmayan ayrı bir worker konteynerinde çalışır; strateji
kodu sunucuda kalır. Piyasa verisi, kişisel işlem kayıtlarından ayrı tutulur. Mobil
uygulama terminalin çalışmasına bağlı değildir.

## Geliştirici

**Mehmet Fatih Doğan** — ürün tasarımı, web/mobil geliştirme, API ve veri modeli,
Telegram ve TradingView entegrasyonları, backtest motoru, otomatik kontroller ve dağıtım.

[Portfolyo ve iletişim](https://mehmetfatihdogan.com.tr/) · [GitHub](https://github.com/fatihdogann)

Bu depo ürün tanıtımı, ekran görüntüleri ve mimari özetini içerir. Gizlilik ve
kullanım koşullarına canlı uygulama ve tanıtım sitesinden ulaşılabilir.
