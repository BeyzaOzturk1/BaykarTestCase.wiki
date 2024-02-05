Baykar Web Yazılım Test Uzmanı Case Planı Yazılım Test ve Otomasyonu
1. Manuel Testler:
1.1 Baykar Kariyer(https://kariyer.baykartech.com/) web sitesi için test senaryoları ve manuel test dökümü hazırlanması.
1. Giriş:
1.1. Test Case Planının Amacı
Bu belge, Baykar Kariyer (https://kariyer.baykartech.com/) web sitesinin test edilecek alanlarını ve bu testlerin nasıl yapılacağını açıklar.
1.2. Test Ekibi
Testleri gerçekleştirecek ekip üyeleri ve rolleri belirlenmiştir.
2. Test Amaçları:
2.1. Baykar Kariyer web sitesinin genel işlevselliği, kullanılabilirliği ve güvenilirliğini doğrulamak.
2.2. Web sitesinin farklı tarayıcılarda ve cihazlarda (örneğin; İOS, Android vb. işletim sistemlerine sahip telefon veya tablet ürünleri) uygun şekilde çalıştığını sağlamak.
2.3. Web sitesinin hata durumlarına karşı dirençli olduğunu kontrol etmek. Hataların anlaşılır ve yönetilebilir olmasının kontrolünü sağlamak.
3. Test Senaryoları:
3.1. Fonksiyon: Login Fonksiyonu
Ön Koşul: Kullanıcının login olabilmesi için, daha önceden başarılı bir üye kaydı olmalıdır.
Gereksinimler:
• Kullanıcının eposta adresini girmesi için bir textbox olmalıdır.
• Kullanıcının şifresini girmesi için bir textbox olmalıdır.
• Kullanıcının bu bilgileri server’a göndermesi için bir buton olmalıdır.
Test Senaryoları:
Test Senaryoları;
Eposta alanına fazla karakter girilmesi,
Şifre alanına fazla karakter girilmesi,
Eposta alanına eposta formatında bir değer girilmemesi,
Eposta ve şifre alanlarına doğru bir değer girilmesi, “Ben robot değilim” checkbox’ın işaretlenip Giriş butonuna tıklanması,
Eposta ve şifre alanlarına doğru bir değer girilmesi, “Ben robot değilim” checkbox’ın işaretlenmeyip Giriş butonuna tıklanması,

Epostası doğru, şifresi yanlış bir değer girilmesi, “Ben robot değilim” checkbox’ın işaretlenip Giriş butonuna tıklanması,
Epostası doğru, şifresi yanlış bir değer girilmesi, “Ben robot değilim” checkbox’ın işaretlenmeyip Giriş butonuna tıklanması
Alanlara hiçbir değer girilmeden formun gönderilmesi,
“Ben robot değilim” checkbox’ın işaretlenmeden, doğru eposta, doğru şifre ile Giriş butonuna tıklanması,
Giriş butonuna iki kere tıklanması,
Daha önce üye olmayan bir eposta ile login denemesi yapılması.
3.2. Ziyaretçi Baykar Kariyer web sitesindeki bütün navbar elementlerine tıklayabilmeli ve sayfa sorunsuz açılmalı.
3.2.1. Navbar dinamik yapıda olmalı, yeni bir element eklendiğinde otomasyonu güncellemek zorunda kalmamalıyız.
 
3.3. Ziyaretçi Baykar Kariyer web sitesinde sağlanan diller (TR, EN) doğru dil gösterilmeli. Geçişler sonrasında Navbar üzerinden diğer alanlara geçilirken dil seçimi etkin olmalı.
3.3.1. Dil otomasyonu statik yapıda olmalıdır. Site tarafından hangi dillerin sağlandığı tutulmalı, dil değişimi sırasında sayfa elementlerinde doğru gösterilip gösterilmediği kontrol edilmelidir.
3.3.1.1. Web sitesinde EN seçildiğinde Sayfanın en altında sağ altta bulunan iletişim bilgileri alanlarının İngilizce ve doğru şekilde geldiği kontrol edilmeli.
 
3.4. Ziyaretçi/Kullanıcı kariyer.baykartech sitesinde açık pozisyonlarda birim filtreleme ve pozisyon arama yapabilmeli.
Birim seçilip iş ilanı ara kısmına sözcük girilerek arandığında hem birim hem de aranılan sözcük dikkate alınarak filtre yapılmalı.
 
İş ilanı ara kısmına sözcük girilerek birim seçildiğinde sadece birime göre filtrelenip sonuçlar gelmekte. Eğer analizde bu case için beklenen sonuç hem birim hem sözcüğe göre filtreleme olması ise bug kaydı girilmeli.
 

3.4.1. Pozisyon otomasyonu dinamik yapıda olmalıdır. Mevcut birim ve pozisyonlar siteden çekilmeli ve verilen input ile eşleştirilmelidir. Otomasyonun filtreleme ve arama sonucu tıkladığı pozisyonun başlığı ile inputa girilen veri eşleşmeli veya içermelidir. Yeni açık pozisyonlar eklendikçe bu alanın doğru şekilde beslendiği görülmeli.

4. Test Çevresi:
4.1. Test Ortamı
Testler, belirli bir test ortamında (test için yeterli data olmalı) gerçekleştirilecektir.
4.2. Test Verileri
Testler, Baykar Kariyer web sitesinin gerçek kullanıcıları tarafından bilgiler karıştırılarak gerçek verilerle yapılacaktır.
5. Test İş Akışı:
5.1. Test senaryoları belirlenir.
5.2. Senaryoların manuel veya otomatik olarak uygulanması.
5.3. Sonuçların belgelenmesi ve hata durumlarının raporlanması.
6. Test Raporlama:
6.1. Test sonuçları belgelenir ve raporlanır.
6.2. Bulunan hatalar ve öneriler detaylı bir şekilde rapor edilir.

2. Otomasyon Testleri: 
2.1 Adayın Hakim Olması Gereken Diller(Biri ile en az 1 test otomasyon projesi geliştirmiş):
1. Java
2. Python
3. C#
2.2 Adayın Hakim Olması Gereken Test Araçları Yapıları:
A. Java
a. JUnit /TestNG
b. JSoup
c. Selenium /WebDriver/WebDriverWait/ExpectedConditions
d. Cucumber /Gherkin/Davranış Odaklı Geliştirme
e. Maven
B. Python [Opsiyonel]
a. Unittest/PyUnit
b. BeautifulSoup
c. Selenium /WebDriver/WebDriverWait/ExpectedConditions
d. Robot Framework
C. C# [Opsiyonel]
a. NUnit
b. HtmlAgilityPack
c. Selenium /WebDriver/WebDriverWait/ExpectedConditions
d. SpecFlow /LivingDocPlugin/Dynamic/Davranış Odaklı Geliştirme
Otomasyon testleri ile ilgili araştırmalarım oldu ancak bir projede görev almadım.
2.3 Test Senaryoları:
Senaryolar kodlanırken yukarıda bulunan üç yapıdan biri kullanılmalıdır. Kodlanırken DRY/ SOLID ve OOP yapılarına dikkat edilmelidir. Fonksiyonel ve Kara Kutu test metotlarına uygun olarak yapılmalıdır. Aday verilen senaryolara ek, kendi senaryolarını da ekleyebilir.
A. Ziyaretçi Baykartech sitesindeki bütün navbar elementlerine tıklayabilmeli ve sayfa sorunsuz açılmalı.
a. Navbar otomasyonu dinamik yapıda olmalı, navbara yeni bir element eklendiğinde otomasyonu güncellemek zorunda kalmamalıyız. Kontrol döngü halinde tek metot içinde tıklama ve doğrulama işlemleri yapılmalıdır.
B. Ziyaretçi Baykartech sitesinde sağlanan diller arasında geçiş yapabilmeli, doğru dil gösterilmeli.
a. Dil otomasyonu statik yapıda olmalıdır. Site tarafından hangi dillerin sağlandığı tutulmalı, bu dillerin değişimi sırasında sayfa elementlerinde doğru gösterilip gösterilmediği kontrol edilmelidir.
C. Ziyaretçi/Kullanıcı kariyer.baykartech sitesinde açık pozisyonlarda birim filtreleme ve pozisyon arama yapabilmeli. Data-Driven kullanımına dikkat edilmelidir
a. Pozisyon otomasyonu dinamik yapıda olmalıdır. Mevcut birim ve pozisyonlar siteden çekilmeli ve verilen input ile eşleştirilmelidir. Otomasyonun filtreleme ve arama sonucu tıkladığı pozisyonun başlığı ile inputa girilen veri eşleşmeli veya içermelidir.
3. Yük/ Performans Testleri:
3.1 Python ve Locust araçları ile Baykar Kariyer(https://kariyer.baykartech.com/) web sitesi için yük ve performans testi senaryolarının yazılması.
Yük testi senaryosu:
from locust import HttpUser, between, task
class MyUser(HttpUser):
wait_time = between(5, 15)
@task
def view_homepage(self):
self.client.get("/")

@task
def view_positions(self):
self.client.get("/positions")
@task
def view_about_us(self):
self.client.get("/about-us")
Senaryo, belirli bir bekleme süresiyle ("between" fonksiyonu ile belirlenir) belirli sayıda kullanıcının belirli görevleri gerçekleştirmesini simüle eder.
Bu senaryoda:
view_homepage fonksiyonu ana sayfayı ziyaret eder.
view_positions fonksiyonu Açık Pozisyonlar (https://kariyer.baykartech.com/tr/#services) sayfasını ziyaret eder.
view_about_us fonksiyonu "https://baykartech.com/tr/” sayfasını ziyaret eder.
Bu senaryo, kullanıcıların belirli sayıda sayfayı ziyaret etmesini ve bu sayfaları belirli bir bekleme süresi ile gösterir.
Bu senaryoyu çalıştırmak için terminalde şu komutu kullanabilirsiniz:
locust -f dosya_adı.py
Bu, Locust web arabirimini başlatarak yük testini gerçekleştirmenize olanak tanır. Locust web arabirimine http://localhost:8089 adresinden erişebilirsiniz.
3.2[Opsiyonel] JMeter ile Baykar Kariyer(https://kariyer.baykartech.com/) web sitesi için yük ve performans test planı hazırlanması. 
