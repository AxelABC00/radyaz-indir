# RadYaz

Konuşarak MR raporu yazdıran Mac uygulaması. Bel, boyun, beyin ve diz için. Kurulduktan sonra internetsiz çalışır; sesin ve raporların bilgisayarından çıkmaz.

### [RadYaz'ı indir](https://github.com/AxelABC00/radyaz-indir/releases/latest/download/RadYaz.dmg)

M işlemcili Mac (M1 ve sonrası), macOS 15 ya da üstü ve 3 GB boş yer gerekir. Windows'ta ve Intel işlemcili Mac'te çalışmaz.

> **Deneme sürümü.** Hazır "normal" cümleleri radyolog onayından geçmedi. Gerçek hasta raporunda kullanma.

![RadYaz'da konuşarak yazılmış örnek bel MR raporu](ekran.png)

## Kurulum

1. İndirdiğin **RadYaz.dmg** dosyasına çift tıkla.
2. RadYaz simgesini **Uygulamalar** klasörüne sürükle ve oradan aç.
3. Mac "Apple doğrulayamadı" derse **Bitti**'ye bas. **Sistem Ayarları > Gizlilik ve Güvenlik** bölümünün en altında **Yine de Aç**'a bas. Yalnız ilk açılışta gerekir.
4. İlk açılışta ses modeli kendiliğinden iner (1,7 GB). İlerleme pencerenin altında yazar. Bağlantı koparsa kaldığı yerden sürer. Sonra internet gerekmez.
5. İlk konuşmada mikrofon iznine **İzin Ver** de.

## Kullanım

1. Rapor türünü seç, kırmızı düğmeye bas ve konuş: "dizilim normal", "el dört el beş düzeyinde sol paramedian protrüzyon izlenmektedir", "sonuç ...".
2. Düğmeye yeniden bas. Oku, yanlış yere tıklayıp düzelt.
3. **İndir**'e bas. Rapor, İndirilenler klasörüne Word belgesi olarak kaydedilir.

Önce denemek için "⋯" menüsünden **Örnek dikte**'yi seç.

## Kaldırma

RadYaz'ı Uygulamalar klasöründen çöpe at. Ses modelini de silmek için Finder'da **Git > Klasöre Git** deyip `~/Library/Application Support/RadYaz` yaz ve o klasörü çöpe at.

---

Powered by mihu. Kullanılan modellerin, yazı tiplerinin ve kütüphanelerin lisansları: [LISANSLAR.txt](LISANSLAR.txt)
