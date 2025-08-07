1. Projenin Amacı
Bu projenin temel amacı, drone iletişiminden toplanan verileri (sinyal gücü, paket kaybı, rakım vb.) kullanarak, drone'a yönelik siber saldırı türlerini (spoofing, jamming, ddos, vb.) makine öğrenmesi modelleri ile otomatik olarak tespit etmektir. Projenin başarısı, özellikle nadir görülen saldırı durumlarını doğru bir şekilde belirleme yeteneğine (recall değeri) bağlıydı.

2. Uygulanan Adımlar ve Kod Yorumları
Proje, veriyi keşfetmekten, doğru modelleme stratejisini bulmaya ve bu stratejiyi genelleştirmeye kadar bir dizi aşamadan oluşmuştur.

2.1. Aşama: Veri Keşfi ve Temel Modelleme 

Ne yaptık? Proje, drone_communication_dataset.csv dosyasını yükleyerek başladı. timestamp ve drone_gps_coordinates gibi ham veriler işlendi ve temizlendi.

Ne öğrendik? Keşifsel veri analizi (EDA) sonucunda, veri setinin birden fazla saldırı etiketi (label_spoofing, label_jamming, vb.) içerdiği ve her bir saldırı sınıfının Normal duruma göre aşırı dengesiz olduğu tespit edildi.

Sonuç: Temel modeller (Logistic Regression, Random Forest) bu dengesiz veri üzerinde eğitildiğinde, accuracy değerleri %95 civarında olmasına rağmen, saldırıları tespit etme yeteneği (recall) %0'da kaldı. Bu, yüksek accuracy'nin dengesiz veri setlerinde yanıltıcı olduğunu gösterdi ve projenin ana sorununu ortaya koydu.

2.2. Aşama: Veri Dengesizliği Sorununu Giderme Denemeleri

Ne yaptık? Temel modellerin başarısızlığı üzerine, farklı dengesizlik giderme teknikleri denendi.

(SMOTE): imblearn kütüphanesinden SMOTE yöntemi kullanılarak azınlık sınıfı çoğaltıldı. Bu, Logistic Regression modelinin spoofing saldırılarını tespit etme yeteneğini %32'ye çıkardı. Bu, projenin en önemli dönüm noktası oldu.

(Feature Engineering ve class_weight): timestamp verisinden hour, day_of_week gibi yeni özellikler türetildi ve class_weight='balanced' parametresi kullanıldı. Bu yaklaşım, Logistic Regression modelinin performansını korurken, Random Forest gibi diğer modellerde saldırı tespitini sağlayamadı.

(Isolation Forest): Denetimsiz bir anomali tespit modeli (IsolationForest) denendi. Bu model, teoride dengesizlik sorununu aşsa da, pratikte saldırıları tespit etmede yetersiz kaldı ve sadece %4'lük bir recall değeri elde etti.

Sonuç: Bu aşama, SMOTE ve class_weight gibi dengeleme tekniklerinin, doğru model (Logistic Regression) ile birleştiğinde, recall skorlarını ciddi oranda artırdığını gösterdi. Denetimsiz öğrenme yaklaşımı, bu problem için etkili bir çözüm olamadı.

2.3. Aşama: Başarılı Stratejiyi Genelleştirme

Ne yaptık? Önceki aşamalarda en iyi sonucu veren yaklaşım (özellik mühendisliği, Logistic Regression ve class_weight) farklı bir saldırı türü olan jamming için de uygulandı.

Ne öğrendik? jamming saldırıları için Logistic Regression modeli, %52'lik bir recall değeri elde ederek projenin en başarılı sonucuna ulaştı. Bu, seçilen stratejinin farklı saldırı türlerine de uyarlanabildiğini kanıtladı.

Sonuç: Proje, son kodda (Kod 7), bu başarılı stratejiyi otomasyona dökerek tüm siber saldırı etiketleri için (spoofing, ddos, malware vb.) ayrı ayrı modeller oluşturdu ve performanslarını karşılaştıran kapsamlı bir özet tablo sundu.

3. Proje Sonuçları ve Başarı Değerlendirmesi
Final kodunun çıktısı, projenin geldiği başarılı noktayı özetlemektedir:

Saldırı Türü	Saldırı Sayısı	Recall
label_spoofing	2258	0.48
label_mitm	1369	0.51
label_ddos	3671	0.48
label_gps_spoofing	1855	0.48
label_malware	2776	0.49
label_jamming	3186	0.52
label_protocol_exploit	955	0.46

Özet: Tüm modeller, saldırıları %46 ile %52 arasında değişen yüksek bir recall oranıyla tespit etmeyi başarmıştır.

