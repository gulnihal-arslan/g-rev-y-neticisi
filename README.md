Görev Yönetim Uygulaması Kullanım Kılavuzu
Projenin Amacı
Bu uygulama, kullanıcıların görevlerini eklemelerine, düzenlemelerine, silmelerine ve tamamlandı/tamamlanmadı olarak işaretlemelerine olanak tanıyan basit bir konsol tabanlı görev yönetim sistemidir. Görevler, Türkçe karakter desteğiyle (UTF-8) bir metin dosyasında saklanır.
Kullanıcı Arayüzü
Uygulama, konsol üzerinden çalışan bir menü sunar. Menü seçenekleri:
1.	Görevleri Listele: Tüm görevleri numaralandırılmış şekilde gösterir.
2.	Yeni Görev Ekle: Yeni bir görev ekler.
3.	Görev Düzenle: Mevcut bir görevin metnini değiştirir.
4.	Görev Sil: Seçilen görevi siler.
5.	Görev Tamamlandı/Tamamlanmadı İşaretle: Görevin durumunu değiştirir.
6.	Çıkış: Uygulamayı sonlandırır.
Temel İşlevler
•	Görev Ekleme: Görev metni girilir (boş girişlere izin verilmez). Örnek: "Ders çalış" eklenir.
•	Görev Listeleme: Görevler numaralı şekilde ve tamamlanma durumuyla listelenir. Liste boşsa uyarı gösterilir.
•	Görev Düzenleme: Görev numarası seçilir, yeni metin girilir. Geçersiz numara veya boş metin için hata mesajı verilir.
•	Görev Silme: Görev numarasıyla silinir. Geçersiz numara için hata mesajı gösterilir.
•	Tamamlandı/Tamamlanmadı İşaretleme: Görev numarasıyla durum değiştirilir (ör. Tamamlandı → Tamamlanmadı).
Kullanım Talimatları
1.	Programı çalıştırın (Google Colab veya yerel Python ortamında).
2.	Menüden 1-6 arasında bir seçenek seçin.
3.	Görev eklemek için 2’yi seçip metin girin.
4.	Görevleri görmek için 1’i seçin.
5.	Düzenleme (3), silme (4) veya durum değiştirme (5) için ilgili numarayı girin.
6.	Çıkmak için 6’yı seçin.
Veri Depolama
Görevler gorevler.txt dosyasında saklanır. Her görev, metin ve tamamlanma durumuyla kaydedilir. Dosya işlemleri sırasında hatalar (ör. dosya bulunamadı) uygun şekilde ele alınır.

