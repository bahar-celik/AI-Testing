# Selenium Amazon Testleri

Bu proje, Selenium WebDriver ve Java kullanarak Amazon web sitesi için otomasyon testlerini içerir.

## Gereksinimler

- Java 11 veya üzeri
- Maven
- Chrome tarayıcı

## Kurulum

1. Projeyi klonlayın veya indirin.
2. Maven bağımlılıklarını yükleyin: `mvn clean install`

## Testleri Çalıştırma

Testleri çalıştırmak için aşağıdaki komutu kullanın:

```bash
mvn test
```

Testler headless modda çalışır ve Amazon.com.tr sitesini test eder.

## Test Senaryoları

1. **testAmazonHomePage**: Ana sayfa yüklenir ve başlık kontrol edilir.
2. **testAmazonSearch**: Arama kutusunda "selenium kitap" aranır ve sonuçlar kontrol edilir.
3. **testAddToCart**: İlk arama sonucu seçilir ve sepete eklenir.

## Sorun Giderme

- Eğer testler başarısız olursa, Amazon'un UI değişiklikleri nedeniyle locator'ları güncelleyin.
- Ağ bağlantınızı kontrol edin.
- Chrome sürücüsünün uyumlu olduğundan emin olun.

## Bağımlılıklar

- Selenium WebDriver
- TestNG
- WebDriverManager