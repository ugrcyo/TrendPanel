# Trend Takip Paneli

Bu proje, senin verdiğin kategori ağacına göre çalışan ve Vercel'e deploy edilebilen bir web uygulamasıdır.

## Hazır gelenler
- Kategori ağacı
- Web paneli
- `/api/collect` serverless endpoint
- Google Trends bağlayıcısı
- Amazon bağlayıcısı
- Yandex bağlayıcısı
- Diğer kaynaklar için `ek entegrasyon gerekli` durumu

## Nasıl çalışır?
Ön yüz `Verileri Topla` butonuna bastığında `/api/collect` çağrılır.

- `type=search` için:
  - Google Trends resmi daily RSS kaynağı denenir
  - Yandex kaynağı denenir
- `type=ecommerce` için:
  - Amazon public arama sayfası denenir
  - Trendyol ve Hepsiburada için `ek entegrasyon gerekli` döner
- `type=hashtags` için:
  - Instagram/Facebook/TikTok için `ek entegrasyon gerekli` döner

## Local yerine direkt yayınlamak
1. GitHub'a yükle
2. Vercel'e import et
3. Deploy et

## Not
- Google Trends tarafı resmi public RSS'e dayanır.
- Amazon ve Yandex tarafı sayfa yapısına bağlıdır; çalışmıyorsa kaynak kartında zaten `ek entegrasyon gerekli` görünür.
- Bu proje, kaynağın gerçekten cevap verdiği kadar otomatik davranır; veri gelmiyorsa bunu saklamaz.

## API örneği
`/api/collect?type=search&mainCategory=Elektronik&category=Telefon&subCategory=`
