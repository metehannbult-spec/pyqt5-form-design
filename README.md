PyQt5 ile İlk Form Tasarımı

Bu çalışmada PyQt5 kullanarak basit bir masaüstü uygulamasının kullanıcı arayüzünü oluşturdum. 
Şimdilik uygulamanın işlevselliğinden çok, arayüz bileşenlerini tanımaya ve bunların pencere üzerinde nasıl konumlandırıldığını öğrenmeye odaklandım.

Uygulama içerisinde iki adet metin giriş alanı, bunları açıklayan etiketler ve kullanıcıdan alınan bilgiyi işlemek için bir buton bulunuyor.
Arayüzü oluştururken her bileşenin pencere üzerindeki yerini move() metodu ile, boyutunu ise resize() metodu ile ayarladım.
Böylece pencere içerisindeki tüm nesneleri istediğim düzene göre yerleştirebildim.

Pencerenin başlığı setWindowTitle() ile belirlendi, başlangıç boyutu setGeometry() ile ayarlandı ve uygulamaya bir simge eklemek için setWindowIcon() kullanıldı.
,Ayrıca fare belirli bir alanın üzerine geldiğinde açıklama göstermek amacıyla setToolTip() metodunu da kullandım.

Arayüz tamamlandıktan sonra "Save" butonuna bir tıklama olayı bağlandı. Bunun için PyQt5'in signal-slot yapısından yararlanarak clicked.connect() metodu kullanıldı. 
Kullanıcının girdiği ad ve soyad bilgileri QLineEdit nesnelerinden text() metodu ile okunup, QLabel üzerinde setText() kullanılarak ekrana yazdırıldı.

Bu çalışma sayesinde PyQt5 içerisinde kullanılan temel widget'ları tanımış oldum.
Aynı zamanda masaüstü uygulamalarında nesnelerin oluşturulması, pencereye eklenmesi, boyutlandırılması ve kullanıcı etkileşimlerinin nasıl yönetildiği konusunda pratik yapma fırsatı buldum. 
Sonraki aşamada bu arayüzü daha dinamik hale getirerek farklı widget'lar, yerleşim düzenleri (Layouts) ve veri doğrulama gibi konular üzerinde çalışmayı planlıyorum.
Buralar daha zor ama daha eğlenceli.
