Swift ile yeni sürüm oluşturmak için [Cocoapods](https://cocoapods.org/) kullanıyoruz. Burda işlemleri pod dosyaları üzerinden ilerliyor.

Swift ile sürüm oluşturmak Android'e göre çok kolay. Oluşturacağı kütüphaneyi public Github reposundan alıyor sürümünüde git tags üzerinden alıyor.

Example : _https://github.com/segmentify/segmentify-ios-sdk/tree/master/Example_

Pod : _https://github.com/segmentify/segmentify-ios-sdk/tree/master/Pod/Classes_

> Burada repo güncelleneceği zaman Pod/Classes klasörünün içindekileri alarak yeni versiyon oluşuturuyor. Yani SDK üzerinde yaptığımız değişiklerin burada olması gerekiyor.

Tüm değişiklikleri bitirdikten sonra(repoya commitlendikten sonra) Segmentify.podspec dosyasında **s.version**'u değiştiriyoruz.
Bu işlemi genelde Github üzerinden edit'le yapıyorum kolay olması için.

![a](https://user-images.githubusercontent.com/16626528/42094068-37f400ac-7bb7-11e8-829d-b6d1c5c11e0c.png)



Daha sonra yeni bir tag vermemiz gerekiyor.

`git tag XXX`

komutu ile yapıyoruz. 

Sonrasında bunu Github'a pushlamamız gerekiyor

`git push --tags`

komutu ile push yapıyoruz.


Bu işlemler bittikten sonra yaptığımız değişikleri analiz ettirmeden atarsak çok karışıklık çıkıyor

`pod spec lint Segmentify.podspec`

komutu ile analiz yapıyoruz eğer SDK'da hata yoksa başarılı olduğunu söyleyecektir. Sürümlemede vb hata oluncada burada görünüyor.
![b](https://user-images.githubusercontent.com/16626528/42094129-73b4bbae-7bb7-11e8-928b-23c50b84d0bf.png)

Analiz başarılı olduktan sonra bunu Cocoapods sunucuna atabiliriz

`pod trunk push Segmentify.podspec`

bu komut ile atıyoruz. Biraz sürebilir eğer başarılı olursa yeni sürüm numarası ile bize bir response veriyor.

Sorun çıkarsa bu komutlarla birlikte kullanılması gerekiyor --use-libraries --allow-warnings  (Xcode 10)



