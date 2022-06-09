Welcome to the Trendyol-Takipci-API wiki!<br/>
Kullanım / Usage <br/>
Öncellikle <br/>
$hesaplar kısmına hesapmail:sifre formatında girmelisiniz
```
hesapadimail@gmail.com:password
hesapadimail@gmail.com:password
hesapadimail@gmail.com:password
hesapadimail@gmail.com:password
```
<br/>
ardından  $urledit kısımına takip ediceğiniz mağzanın linkini koyunuz (link formatı https://www.trendyol.com/magaza/bla-bla-p-1234567 burdaki 1234567 <br/>market id si sonda market idsi olamlı sadece başka hiç bişey olamlaı bla-bla-p-1234567/ de olmaz)<br/>

sonra dosyayı çalıştırmalısınız (bazen sonuçlar anlık olarak güncellenmiyor, belli bir süre sonra güncelleniyor.) 
<br/>
Detaylı API Anlatımı
```
$use = new trendyol();
//ile $use değişkenine tanımlıyoruz,

$use->user = "";
$use->passwd = "";

//buraya mail ve şifre tanımlaması yaptıktan sonra 
$use->login();
//ile giriş yaptırıyoruz
```

```
$use->urledit("magza veya urun link", "magza ise 0 urun ise 1 yazın");
//burda dikkat edilmesi gereken linklerin sonunda hiç bişey olmaması gerekli 
```
<br/>

```
örnek doğru link :
https://www.trendyol.com/magaza/koray-spor-m-104929
burda sondaki 104929 marketin id si 

örnek yanlış linkler:
https://www.trendyol.com/magaza/koray-spor-m-104929/
104929
https://www.trendyol.com/magaza/koray-spor-m-104929&stronId=1
```

<br/>
```
//şimdi sırada takip ettirmek / favorilere eklemek kaldı
$use->takipet();
//bu komut ile takip ettirebilirsiniz
$use->favorite();
//bu komut ile ürünü favorilere ekliyebilirsiniz
```
<br/>
ardından takipci sayısını almak için
```
echo "Takipci : ".$use->takip();
//komutunu yazmamız yeterli olucaktır.
```



