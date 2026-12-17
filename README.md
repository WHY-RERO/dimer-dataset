# Dimer Grup Türkçe Soru–Cevap Veri Seti

Dimer Grup ve grup şirketleri (Dimer Mermer, Dimin Madencilik, D Mineral, Difer Enerji, Dirisa İnşaat) hakkında **Türkçe, kaynaklı ve denetlenmiş** soru–cevap veri seti. Kurumsal bir dil modelini ince ayar (fine-tuning) ile eğitmek ve ölçmek için hazırlanmıştır.

![Dil](https://img.shields.io/badge/dil-Türkçe-red)
![Biçim](https://img.shields.io/badge/biçim-JSONL-blue)
![Örnek](https://img.shields.io/badge/örnek-30.889-green)

## Sayılar

| Bölüm | Örnek |
|---|---|
| Eğitim | 28.635 |
| Doğrulama | 1.597 |
| Test — Dimer Mermer | 520 |
| Test — grup şirketleri | 137 |

## Klasörler

| Klasör | İçerik |
|---|---|
| `egitim/` | Eğitim dosyaları |
| `dogrulama/` | Eğitim sırasında ölçüm için; eğitime karıştırmayın |
| `test/` | Eğitim sonrası son ölçüm; sorular ve yakın kopyaları eğitim verisinde yoktur |
| `kaynak_bilgileri/` | Örneklerin dayandığı doğrulanmış bilgiler ve kaynak linkleri |

### Test setleri

- `test_seti.jsonl` — Dimer Mermer (520 soru)
- `test_seti_grup.jsonl` — Dimin Madencilik, D Mineral, Difer Enerji, Dirisa İnşaat ve Dimer Grup (137 soru)

Her soruda `beklenen` cevap, cevapta geçmesi gereken `beklenen_sayilar` ve kaynak `bilgi_idleri` bulunur. Grup test setinde iki özel soru tipi vardır:

- `bilinmeyen` — model uydurmamalı, ilgili şirketin resmi kanalına yönlendirmelidir.
- `celiskili` — kaynaklar çeliştiği için model kesin değer vermemelidir.

## Biçimler

Aynı veri dört biçimde sunulur. Eğitim aracınıza uygun **tek bir biçim** seçin:

| Dosya | Yapı | Uygun araçlar |
|---|---|---|
| `chat_*.jsonl` | `{"messages":[{"role":"system"},{"role":"user"},{"role":"assistant"}]}` | Unsloth, Hugging Face TRL, Axolotl, OpenAI fine-tuning — **önerilen** |
| `sharegpt_*.jsonl` | `{"system","conversations":[{"from":"human"},{"from":"gpt"}]}` | LLaMA-Factory ve ShareGPT biçimli araçlar |
| `instruction_*.jsonl` | `{"instruction","input","output","system"}` (Alpaca) | Alpaca biçimli araçlar (çok turlu sohbetler hariç: 27.555 / 1.559) |
| `kayitlar_*.jsonl` | Mesajlar + şirket, soru tipi, kaynak URL, güven | Analiz ve filtreleme; doğrudan eğitim için değil |

## Kullanım örneği

```python
from datasets import load_dataset

ds = load_dataset("json", data_files={
    "train": "egitim/chat_train.jsonl",
    "validation": "dogrulama/chat_val.jsonl",
})
```

## Eğitim notları

- Her örnekte aynı sistem mesajı vardır; eğitilen modeli kullanırken de aynı sistem mesajını verin.
- Kaybı yalnızca asistan cevaplarından hesaplayın (sistem mesajı tokenların yaklaşık %66'sı).
- 1–2 epoch genellikle yeterlidir.
- Kaynaklar arası çelişkilerde (kuruluş yılı, ihracat ülke sayısı vb.) cevaplar kesin değer yerine aralık verir veya çelişkiyi açıkça belirtir. Liste: `kaynak_bilgileri/dimer_mermer_celiskiler.json`.
- Dönemsel bilgiler (yönetim değişiklikleri gibi) kronolojik olarak verilir.

## Not

Veri seti, şirketlerin kamuya açık kaynaklarından derlenmiştir. Şirket bilgilerinin güncelliği için resmi kanallar esas alınmalıdır.

## Geliştirici

**RERO** · Diyarbakır, Türkiye
GitHub: [@WHY-RERO](https://github.com/WHY-RERO) · Web: [why-reronuzzz.com](https://why-reronuzzz.com)
