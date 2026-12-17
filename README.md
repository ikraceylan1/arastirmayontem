# Kahve tüketimi ve günlük duygu durumu

Günde farklı miktarlarda kahve tüketen kişilerin duygu durumları nasıl değişiyor? Araştırma Yöntem ve Teknikleri dersinde bu soruyu 50 kayıt üzerinden inceledik.

[Analiz defteri](Final/Final_Project.ipynb) · [Proje raporu](Final/Final_Report.pdf) · [Kullanılan veri](Final/data_mp3.csv)

Kaggle'daki *Moodify: Simulated Mood Prediction Dataset* simüle edilmiş veriler içeriyor. Bu nedenle grafikler yalnızca bu örneklemdeki dağılımları gösteriyor. Kahvenin duygu durumunda bir değişime yol açtığı sonucuna varamayız.

## Analizi tekrar çalıştırmak

Depoyu indirdikten sonra ana klasörde aşağıdaki komutları çalıştırın.

```bash
python -m pip install -r requirements.txt
cd Final
python -m notebook Final_Project.ipynb
```

Hücreleri sırayla çalıştırın. Defter, noktalı virgülle ayrılmış `data_mp3.csv` dosyasını kendi klasöründen okuyor. Pandas ile hazırlanan verilerin dağılımlarını Seaborn ve Matplotlib ile çizdik. Korelasyon tablosuna yalnızca sayısal sütunlar giriyor.

MP1–MP5 klasörlerinde çalışmanın ara teslimleri var. Son sürüm için [Final](Final/) klasörünü kullanın.

**Ekip** — İmge Merve Sertaç, İkra Ceylan ve İlayda Mat
