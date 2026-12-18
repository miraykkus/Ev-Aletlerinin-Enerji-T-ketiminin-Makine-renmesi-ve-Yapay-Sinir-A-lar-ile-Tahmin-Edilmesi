# Ev-Aletlerinin-Enerji-T-ketiminin-Makine-renmesi-ve-Yapay-Sinir-A-lar-ile-Tahmin-Edilmesi
Proje Hakkında

Bu proje, bir konut ortamında ev aletlerinin enerji tüketimini tahmin etmek amacıyla farklı makine öğrenmesi algoritmalarının ve yapay sinir ağı modellerinin performansını karşılaştırmayı amaçlamaktadır.

Çalışmada geçmiş enerji tüketimi verileri, zamansal özellikler ve çevresel ölçümler kullanılarak bir sonraki zaman adımındaki ev aletleri enerji tüketimi tahmin edilmiştir. Modellerin tahmin performansları ortak bir veri bölme yaklaşımı ve farklı değerlendirme metrikleri üzerinden incelenmiştir.

Veri Seti

Projede UCI Machine Learning Repository üzerinde yayımlanan Appliances Energy Prediction veri seti kullanılmıştır.

Kaynak: UCI Machine Learning Repository

Veri seti: Appliances Energy Prediction

Yazarlar: Luis M. Candanedo, Véronique Feldheim ve Dominique Deramaix

Yayın: Energy and Buildings, 2017

DOI: https://doi.org/10.24432/C5VC8G

Veri seti, bir konutun enerji tüketimini ve iç/dış ortam koşullarını belirli zaman aralıklarında kaydeden ölçümlerden oluşmaktadır.

Kullanılan Modeller

Projede altı farklı model değerlendirilmiştir:

Model

Açıklama

Linear Regression

Doğrusal regresyon

Random Forest

Rastgele orman regresyonu

K-Nearest Neighbors (KNN)

K-en yakın komşu regresyonu

Support Vector Regression (SVR)

Destek vektör regresyonu

Multi-Layer Perceptron (MLP)

Çok katmanlı algılayıcı yapay sinir ağı

Long Short-Term Memory (LSTM)

Zamansal bağımlılıkları öğrenebilen tekrarlayan sinir ağı

Yöntem

Çalışmada aşağıdaki işlem adımları uygulanmıştır:

Veri setinin yüklenmesi ve incelenmesi

Eksik değerlerin ve veri yapısının kontrol edilmesi

Zamansal özelliklerin ve gecikmeli enerji tüketimi değişkenlerinin oluşturulması

Tahmin hedefinin belirlenmesi

Verilerin kronolojik olarak eğitim, doğrulama ve test kümelerine ayrılması

Ölçeklendirme işlemlerinin yalnızca eğitim verisi üzerinden öğrenilmesi

Makine öğrenmesi ve yapay sinir ağı modellerinin eğitilmesi

Modellerin MAE, RMSE ve R² metrikleriyle değerlendirilmesi

Model performanslarının karşılaştırılması ve sonuçların görselleştirilmesi

Değerlendirme Metrikleri

MAE (Mean Absolute Error): Tahminler ile gerçek değerler arasındaki ortalama mutlak fark

RMSE (Root Mean Squared Error): Büyük tahmin hatalarını daha fazla cezalandıran hata metriği

R² (Coefficient of Determination): Modelin hedef değişkendeki varyansı açıklama düzeyi

Proje Sonuçları

Test sonuçlarına göre:

MLP modeli en düşük MAE değerini elde ederek ortalama mutlak hata açısından en başarılı model olmuştur.

Linear Regression modeli en düşük RMSE ve en yüksek R² değerini elde etmiştir.

LSTM modeli zamansal bilgiyi kullanan bir yaklaşım sunmasına rağmen bu çalışmada MLP modelinden daha yüksek tahmin başarısı göstermemiştir.

Random Forest ve SVR modellerinin test performanslarında düşüş gözlenmiştir.

Bu sonuçlar, enerji tüketimi tahmininde model seçiminin ve veri yapısının performans üzerindeki önemini ortaya koymaktadır.

Kullanılan Teknolojiler

Python

Google Colab

NumPy

Pandas

Matplotlib

Seaborn

Scikit-learn

TensorFlow / Keras

Proje Dosyaları

Notebook içerisinde veri analizi, ön işleme, özellik mühendisliği, model eğitimi, performans değerlendirmesi ve görselleştirme adımları yer almaktadır.

Akademik Kaynak

Candanedo, L. M., Feldheim, V., & Deramaix, D. (2017). Data driven prediction models of energy use of appliances in a low-energy house. Energy and Buildings, 140, 81–97. https://doi.org/10.1016/j.enbuild.2017.01.083

Veri seti: https://doi.org/10.24432/C5VC8G

Not

Bu proje, Yapay Sinir Ağları dersi kapsamında akademik dönem projesi olarak gerçekleştirilmiştir.
