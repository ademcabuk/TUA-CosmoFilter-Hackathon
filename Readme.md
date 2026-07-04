# 🚀 CosmoFilter | Kozmik Veri Ayıklama ve İşleme Hattı (TUA Hackathon)

**TÜRKİYE UZAY AJANSI (TUA) HACKATHON 2026 - BİRİNCİLİK PROJESİ** 🏆

Bu proje, Gümüşhane Üniversitesi öğrencileri tarafından kurulan **Kızıl Elmalılar** takımı olarak, uzay araçlarından iletilen telemetri verilerindeki SEU (Single Event Upset) ve kozmik gürültüleri gerçek zamanlı tespit ve telafi etmek amacıyla geliştirilmiştir. 

Projemiz, bireysel bir eforun ötesinde, farklı yeteneklerin bir araya geldiği uyumlu bir **ekip çalışmasının** ürünüdür. Tasarımdan algoritmaya, dokümantasyondan test süreçlerine kadar her aşama takım üyelerinin ortak vizyonuyla inşa edilmiştir.

## 🛠️ Teknik Altyapı ve Teknolojiler
Ekibimizin projede kullandığı ana teknoloji yığını:
* **Dil:** Python
* **Arayüz (Frontend):** Streamlit
* **Veri Analizi & Sinyal İşleme:** Pandas, NumPy, SciPy (Medyan & Butterworth filtreleri)
* **Görselleştirme:** Plotly (3D Yörünge, FFT Spektrum Analizi)

## 🌟 Projenin Temel İşlevleri (KVA-Pipeline)
1. **Medyan Filtreleme:** Kozmik ışın çarpması sonucu (SEU) oluşan anormal veri sıçramalarının 30 birimlik eşik değeri baz alınarak dinamik tespiti ve onarımı.
2. **Frekans Spektrum Analizi (FFT):** Zaman bazlı telemetri verisinin frekans boyutuna çevrilerek yüksek frekanslı gürültülerin filtrelenmesi.
3. **Canlı 3D Yörünge Simülasyonu:** Temizlenen verilerin eş zamanlı olarak komuta kontrol arayüzüne yansıtılması.
4. **Loglama:** Güvenlik ve geriye dönük testler için yüksek gürültülü anomali durumlarının raporlanması.

*(Daha detaylı teknik bilgi, sistem kısıtlamaları ve fonksiyonel gereksinimler için repoda bulunan `SRS_Raporu.pdf` dosyasını inceleyebilirsiniz.)*
