<div align="center">

<img src="assets/banner.svg" alt="Osman Karabağ — Bilgisayarlı Görü ve Veri Bilimi" width="100%">

<br>

<a href="https://www.linkedin.com/in/osman-karaba%C4%9F/"><img src="https://img.shields.io/badge/LinkedIn-304B8E?style=for-the-badge&logo=linkedin&logoColor=F0EFE0" alt="LinkedIn"></a> <img src="https://img.shields.io/badge/Odak-Bilgisayarlı_Görü-4688BD?style=for-the-badge&labelColor=304B8E" alt="Odak: Bilgisayarlı Görü">

</div>

## Hakkımda

**Görüntü işleme** ve **veri bilimi** alanlarında çalışıyorum. Derin öğrenme ile görüntülerden anlam çıkaran ve veriden tahmin üreten uçtan uca projeler geliştiriyorum. Modeli eğitmekle kalmıyor, API ve arayüzle kullanılabilir hâle getiriyorum.

<table>
<tr>
<td width="50%" valign="top">🎯 <b>Odak</b><br>Nesne tespiti (YOLO), görüntü sınıflandırma (CNN), gerçek zamanlı görüntü işleme<br><br>📊 <b>Veri bilimi</b><br>Keşifsel veri analizi, öznitelik mühendisliği, gradient boosting, hiperparametre optimizasyonu</td>
<td width="50%" valign="top">🤝 <b>Ekip çalışması</b><br>YZTA Bootcamp'te Scrum Master<br><br>🔌 <b>Ek olarak</b><br>Arduino ve IoT ile gömülü sistemler</td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" alt="">

## 🛠️ Teknolojiler

<table>
<tr>
<td width="150"><b>Görüntü işleme</b></td>
<td>
<img src="https://img.shields.io/badge/TensorFlow-304B8E?style=for-the-badge&logo=tensorflow&logoColor=83D7EA" alt="TensorFlow">
<img src="https://img.shields.io/badge/Keras-304B8E?style=for-the-badge&logo=keras&logoColor=83D7EA" alt="Keras">
<img src="https://img.shields.io/badge/YOLOv8-304B8E?style=for-the-badge&logo=yolo&logoColor=83D7EA" alt="YOLOv8">
<img src="https://img.shields.io/badge/OpenCV-304B8E?style=for-the-badge&logo=opencv&logoColor=83D7EA" alt="OpenCV">
<img src="https://img.shields.io/badge/Pillow-304B8E?style=for-the-badge&logo=python&logoColor=83D7EA" alt="Pillow">
<img src="https://img.shields.io/badge/NumPy-304B8E?style=for-the-badge&logo=numpy&logoColor=83D7EA" alt="NumPy">
</td>
</tr>
<tr>
<td><b>Veri bilimi</b></td>
<td>
<img src="https://img.shields.io/badge/Python-4688BD?style=for-the-badge&logo=python&logoColor=F0EFE0" alt="Python">
<img src="https://img.shields.io/badge/pandas-4688BD?style=for-the-badge&logo=pandas&logoColor=F0EFE0" alt="pandas">
<img src="https://img.shields.io/badge/scikit--learn-4688BD?style=for-the-badge&logo=scikitlearn&logoColor=F0EFE0" alt="scikit-learn">
<img src="https://img.shields.io/badge/LightGBM-4688BD?style=for-the-badge&logo=microsoft&logoColor=F0EFE0" alt="LightGBM">
<img src="https://img.shields.io/badge/XGBoost-4688BD?style=for-the-badge" alt="XGBoost">
<img src="https://img.shields.io/badge/CatBoost-4688BD?style=for-the-badge" alt="CatBoost">
<img src="https://img.shields.io/badge/Optuna-4688BD?style=for-the-badge" alt="Optuna">
<img src="https://img.shields.io/badge/Jupyter-4688BD?style=for-the-badge&logo=jupyter&logoColor=F0EFE0" alt="Jupyter">
</td>
</tr>
<tr>
<td><b>Servis ve dağıtım</b></td>
<td>
<img src="https://img.shields.io/badge/FastAPI-83D7EA?style=for-the-badge&logo=fastapi&logoColor=304B8E" alt="FastAPI">
<img src="https://img.shields.io/badge/Docker-83D7EA?style=for-the-badge&logo=docker&logoColor=304B8E" alt="Docker">
<img src="https://img.shields.io/badge/Git-83D7EA?style=for-the-badge&logo=git&logoColor=304B8E" alt="Git">
</td>
</tr>
<tr>
<td><b>Diğer</b></td>
<td>
<img src="https://img.shields.io/badge/Java-F0EFE0?style=for-the-badge&logo=openjdk&logoColor=304B8E" alt="Java">
<img src="https://img.shields.io/badge/Flutter-F0EFE0?style=for-the-badge&logo=flutter&logoColor=304B8E" alt="Flutter">
<img src="https://img.shields.io/badge/Arduino-F0EFE0?style=for-the-badge&logo=arduino&logoColor=304B8E" alt="Arduino">
<img src="https://img.shields.io/badge/C++-F0EFE0?style=for-the-badge&logo=cplusplus&logoColor=304B8E" alt="C++">
</td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" alt="">

## 🖼️ Görüntü İşleme

<p align="center">
<a href="https://github.com/osmankarabag/realtime-face-tracking-yolov8"><img src="assets/kart-yuz-takip.svg" width="49%" alt="Gerçek Zamanlı Yüz Takibi"></a>
<a href="https://github.com/Sltsn/YZTA-Bootcamp-AgroKlinik"><img src="assets/kart-agroklinik.svg" width="49%" alt="AgroKlinik"></a>
</p>

<details>
<summary><b>🎯 YOLOv8 ile Gerçek Zamanlı Yüz Takip Sistemi</b> · ekip projesi, görüntü işleme tarafı</summary>
<br>

Yüzü tespit edip PID kontrollü pan-tilt kamerayla sürekli görüntünün merkezinde tutan otonom takip sistemi.
- **YOLOv8n** ile transfer learning: tek sınıflı yüz dedektörü (precision 0.88, mAP50 0.75)
- Gerçek zamanlı tespit hattı: OpenCV ile kare yakalama, kutu merkezi hesaplama, görselleştirme
- X ve Y eksenleri için PID kontrol, seri port üzerinden **Arduino + 2 servo**
- Hata, güven skoru ve servo açısı zaman serisi analizi

</details>

<details>
<summary><b>🌱 AgroKlinik: Yapay Zeka ile Bitki Hastalığı Teşhisi</b> · YZTA Bootcamp, Scrum Master</summary>
<br>

Bitki fotoğraflarından hastalık tespiti yapan web uygulaması.
- TensorFlow ile eğitilmiş **CNN tabanlı görüntü sınıflandırma** modeli
- Görüntü ön işleme hattı: RGB dönüşümü, 224×224 yeniden boyutlandırma, normalizasyon
- **FastAPI** ile `/predict` uç noktası üzerinden gerçek zamanlı tahmin
- Teşhis, şiddet ve tedavi için **Gemini tabanlı 3 ajanlı** öneri sistemi

</details>

## 📊 Veri Bilimi

<p align="center">
<a href="https://github.com/osmankarabag/telco-customer-churn-prediction"><img src="assets/kart-telco.svg" width="49%" alt="Telco Churn Tahmini"></a>
<a href="https://github.com/osmankarabag/DATATHON"><img src="assets/kart-datathon.svg" width="49%" alt="Bilişsel Performans Tahmini"></a>
</p>

<details>
<summary><b>📉 Telco Müşteri Kaybı (Churn) Tahmini</b></summary>
<br>

Telekom müşterilerinin aboneliği bırakıp bırakmayacağını tahmin eden uçtan uca makine öğrenmesi projesi.
- 7.043 müşteri, 21 özellik (IBM Telco veri seti)
- **10 model karşılaştırması**, en iyisi LightGBM: **ROC-AUC 0.84, Recall 0.79**
- Sınıf dengesizliği için `class_weight` ve eşik optimizasyonu
- FastAPI servisi, web arayüzü ve **Docker** desteği

</details>

<details>
<summary><b>🧠 Bilişsel Performans Tahmini (Datathon)</b></summary>
<br>

Uyku, stres ve yaşam alışkanlıklarından bilişsel performans skorunu tahmin eden regresyon hattı.
- Eksik değer ve aykırı değer analizi, encoding, öznitelik mühendisliği
- CatBoost, LightGBM ve XGBoost ile **stacking ensemble**
- **Optuna** ile Bayesian hiperparametre optimizasyonu, OOF RMSE **1.219**

</details>

> 🤖 **[Yapay Zeka Çalışmaları](https://github.com/osmankarabag/Artificial-Intelligence-Python)**: veri ön işleme, doğrusal ve polinom regresyon, istatistiksel model seçimi üzerine adım adım çalışmalar.

<img src="assets/divider.svg" width="100%" alt="">

## 🔌 Gömülü Sistemler ve IoT

| Proje | Açıklama |
|---|---|
| [Arduino Soğutma Sistemi](https://github.com/osmankarabag/Arduino-sogutma-sistemi) | LM35 ile sıcaklık ölçen, 25 kHz PWM ile fanı kontrol eden sistem |
| [MPU6050 + Servo + SD Kart](https://github.com/osmankarabag/IOT-mpu6050-sdkart-servo) | İvmeölçer verisine göre servo kontrolü ve SD karta kayıt (Wokwi) |

## 🧩 Diğer Projeler

| Proje | Teknoloji | Açıklama |
|---|---|---|
| [Mobil Öğrenci Bilgi Sistemi](https://github.com/osmankarabag/mobil-ogrenci-bilgi-sistemi) | Flutter, Firebase | Öğrenci, not ve devamsızlık yönetimi yapan mobil uygulama |
| [Öğrenci Otomasyonu](https://github.com/osmankarabag/Python-ile-ogrenci-otomasyonu) | Python | Öğrenci kaydı, not ortalaması ve harç hesaplama |
| [Bakkal Otomasyonu](https://github.com/osmankarabag/grocery-automation) | Python | Ürün, veresiye ve gelir takibi |
| [Python Projeleri](https://github.com/osmankarabag/beginner_and_intermediate_level_projects_python) | Python | Başlangıç ve orta seviye algoritma ve oyun projeleri |
| [Nesne Tabanlı Programlama](https://github.com/osmankarabag/Nesne-Tabanli-Programlama-OOP-) | Java | Dosya tabanlı öğrenci ve ders otomasyonu |
| [OOP Çalışmaları](https://github.com/osmankarabag/OOP-Project) | Java | Nesne yönelimli programlama ödevleri ve sınav çözümleri |

<img src="assets/divider.svg" width="100%" alt="">

## 📈 GitHub İstatistikleri

<p align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=osmankarabag&show_icons=true&locale=tr&disable_animations=true&custom_title=GitHub%20%C4%B0statistikleri&bg_color=F0EFE0&title_color=304B8E&icon_color=4688BD&text_color=304B8E&border_color=83D7EA&border_radius=14" alt="GitHub istatistikleri">
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=osmankarabag&layout=compact&locale=tr&disable_animations=true&bg_color=F0EFE0&title_color=304B8E&text_color=304B8E&border_color=83D7EA&border_radius=14&langs_count=6" alt="En çok kullanılan diller">
</p>

<img src="assets/footer.svg" width="100%" alt="">
