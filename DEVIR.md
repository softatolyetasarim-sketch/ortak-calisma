# YGDS – TAM PROJE DEVRİ VE ÇOKLU YAPAY ZEKÂ ÇALIŞMA TALİMATI

## 1. Ana görev

YGDS projesinin geliştirme, test, güncelleme ve yayın altyapısını yeniden düzenle.

Bu projede birden fazla ekip üyesi ve farklı yapay zekâ araçları bağımsız olarak çalışabilmeli.

Her güncellemede proje sahibinden yeniden izin istenmesi, imzalama anahtarının bağlanması, tarayıcı oturumu açılması ve manuel yayın yapılması ihtiyacını mümkün olduğunca ortadan kaldır.

Önceki sohbetlere ihtiyaç duymadan bu metindeki bilgilerle çalışmaya başla.

Mevcut geliştirmeleri koru. Sadece öneri veya plan hazırlamakla kalma, erişimlerin kapsamında uygulamayı gerçekleştir ve doğrula.

## 2. Proje adresleri

- [Ana GitHub deposu](https://github.com/softatolyetasarim-sketch/YGDS)
- [Deneme ve kabul deposu](https://github.com/softatolyetasarim-sketch/YGDS-kabul-devir)
- [Deneme dalı](https://github.com/softatolyetasarim-sketch/YGDS-kabul-devir/tree/deneme-merkezi-yayin)
- [Canlı uygulama](https://ygds.softatolye.com/)
- [Merkezi yayın paneli](https://ygds.softatolye.com/ygds-yayin.html)
- [Deneme ortamı](https://early-beige-raven-29.hostingersite.com/inspection.html)
- GitHub erişim ayarları [YGDS](https://github.com/softatolyetasarim-sketch/YGDS/settings/access) ve [YGDS-kabul-devir](https://github.com/softatolyetasarim-sketch/YGDS-kabul-devir/settings/access)
- [069 kabul raporu](https://github.com/softatolyetasarim-sketch/YGDS/blob/f8d3dd5497422266e1c392824597dd3c7c53a420/saha/live069/kabul.md)
- [069 GitHub test sonuçları](https://github.com/softatolyetasarim-sketch/YGDS/actions/runs/50278825506)

## 3. Mevcut ana sorun

Projede farklı kullanıcılar ve yapay zekâlar geliştirme yapıyor.

Ancak aşağıdaki sorunlar sürekli tekrarlanıyor.

- Her yeni kullanıcıda GitHub erişimi isteniyor.
- Her yeni yapay zekâ oturumunda yetkilendirme sorunu yaşanıyor.
- Güncelleme hazırlanmasına rağmen yayın yapılamıyor.
- İmzalama anahtarı proje sahibinin tarayıcısına bağlı kalıyor.
- Hostinger yayın izni tekrar gerekebiliyor.
- Deneme ortamındaki geliştirmeler canlıya eksik aktarılabiliyor.
- Başka bir kişinin yaptığı değişiklik önceki geliştirmeleri silebiliyor.
- Aynı sürüm numarasıyla farklı paketler hazırlanabiliyor.
- Daha önce düzeltilen hatalar sonraki sürümlerde tekrar ortaya çıkıyor.
- Yeni yapay zekâ önceki çalışmaların durumunu bilmiyor.
- Her işlemde proje sahibinin yeniden müdahalesi gerekiyor.

Bu sorunları kalıcı olarak çözecek bir geliştirme ve yayın altyapısı kur.

## 4. İstenen çalışma modeli

Aşağıdaki işleyişi kur.

~~~text
Ekip üyesi veya yetkili yapay zekâ
                ↓
GitHub görev dalı
                ↓
Kod değişikliği
                ↓
Pull Request
                ↓
Otomatik testler
                ↓
Çakışma kontrolü
                ↓
Otomatik birleştirme
                ↓
Deneme ortamına otomatik yayın
                ↓
Otomatik kabul testleri
                ↓
Merkezi güvenli imzalama
                ↓
Canlıya otomatik yayın
                ↓
Web ve Windows Native doğrulaması
                ↓
Sürüm ve devir kayıtlarının güncellenmesi
~~~

Herhangi bir aşamada hata oluşursa sonraki aşamaya geçme.

Yayın sonrasında kritik hata oluşursa son sağlam sürüme güvenli geri dönüş sağla.

## 5. GitHub kalıcı erişim sistemi

Aşağıdaki yapıyı incele ve uygun olan yöntemi uygula.

- GitHub Organization
- GitHub App
- GitHub Actions
- GitHub Environments
- GitHub Teams
- GitHub Rulesets
- GitHub Secrets
- GitHub otomatik birleştirme
- Destekleniyorsa Merge Queue

Mevcut depoların kişisel hesap altında mı yoksa organizasyon altında mı olduğunu kontrol et.

Gerekliyse organizasyona geçiş için uygulanabilir yol hazırla. Depo sahipliği değişikliği gibi işlemleri gerekli yönetici yetkisiyle gerçekleştir.

### Yetkilendirme modeli

| Kullanıcı | Yetki |
|---|---|
| Proje sahibi | Yönetici |
| Yetkili ekip üyeleri | Kod geliştirme ve PR oluşturma |
| Yetkili yapay zekâ araçları | Görev dalında geliştirme, test ve PR |
| Merkezi test sistemi | Test ve kontrol |
| Merkezi yayın sistemi | İmzalama ve dağıtım |
| Normal uygulama kullanıcıları | Uygulama kullanımı |

Her ekip üyesi kendi GitHub hesabıyla çalışabilsin.

Bir ekip üyesinin iş yapabilmesi için proje sahibinin hesabına giriş yapması gerekmemeli.

Yeni bir üyeye bir kez gerekli erişimin verilmesi yeterli olmalı. Erişimin iptali de merkezi olarak yapılabilmeli.

## 6. Farklı yapay zekâların çalışabilmesi

Projede aşağıdaki araçların kullanılabilmesini destekle.

- ChatGPT
- OpenAI Codex
- Claude
- Claude Code
- Gemini
- Gemini CLI
- Cursor
- GitHub Copilot
- Diğer yetkili kodlama araçları

Her aracın desteklediği GitHub bağlantısı üzerinden çalışmasını sağla.

Yapay zekâların aynı sohbet geçmişine, aynı bilgisayara veya aynı tarayıcı oturumuna ihtiyaç duymaması gerekiyor.

Her yapay zekâ aşağıdaki işlemleri yapabilmeli.

1. Projeyi GitHub üzerinden okuyabilmeli.
2. Güncel çalışma durumunu öğrenebilmeli.
3. Mevcut sürümü kontrol edebilmeli.
4. Kendi çalışma dalını oluşturabilmeli.
5. Kod değişikliği yapabilmeli.
6. Test çalıştırabilmeli.
7. Pull Request açabilmeli.
8. Test sonuçlarını takip edebilmeli.
9. Yetkili yayın sürecini tetikleyebilmeli.
10. Sonraki yapay zekâya çalışma durumunu devredebilmelidir.

GitHub erişiminin kalıcı olması ile yapay zekâ platformlarının kendi güvenlik onaylarının farklı şeyler olduğunu dikkate al.

Platformların zorunlu tuttuğu izinleri açıkça belirt.

## 7. İmzalama anahtarı sorununun çözülmesi

Mevcut sistemde güncelleme paketi hazırlanıyor ancak imzalama anahtarının yayın paneline bağlanması gerekiyor.

Bu manuel bağımlılığı kaldır.

İmzalama işlemini güvenli bir merkezi hizmet üzerinden gerçekleştir.

Mevcut imzalama mimarisini incele.

- Kullanılan imza algoritması
- Özel anahtarın saklandığı yer
- Açık anahtar doğrulaması
- Tarayıcı bağımlılığı
- Web Crypto kullanımı
- Anahtarın dışarı aktarılabilirliği
- Güncelleme manifesti
- Paket doğrulama mekanizması
- Windows Native doğrulaması
- Mevcut kullanıcıların güven zinciri

Uygun olması halinde bulut anahtar yönetimi, güvenli imzalama hizmeti veya korumalı yayın altyapısı kullan.

Özel anahtarı geliştiricilerle veya yapay zekâlarla paylaşma.

Özel anahtarı GitHub deposuna, sohbet mesajlarına, HTML dosyasına veya işlem kayıtlarına yazma.

Mevcut anahtar dışarı aktarılamıyorsa mevcut kullanıcıların güncelleme almasını bozmayacak bir anahtar geçişi planla.

İmza doğrulamasını devre dışı bırakma.

Hedef, rutin güncellemelerin merkezi sistem üzerinden otomatik imzalanmasıdır.

## 8. Hostinger otomatik yayın

Hostinger üzerindeki mevcut yayın yöntemini incele.

- FTP veya SFTP
- SSH
- Hostinger API
- Mevcut PHP yayın servisi
- Merkezi yayın sistemi
- Paket yükleme mekanizması
- İzin verilen paket özetleri
- Manifest doğrulaması
- Sürüm kontrolü

Mevcut sistemle uyumlu otomatik yayın mekanizmasını kur.

Her sürümde Hostinger üzerinden manuel izin verilmesi gerekiyorsa bunun nedenini belirle.

Paket özetlerine bağlı izin listesi kullanılıyorsa yalnızca doğrulanmış ve imzalanmış yeni paketlerin güvenli biçimde kaydedilmesini otomatikleştir.

Hostinger erişim bilgilerini güvenli ortamda sakla.

Proje sahibinin bilgisayarının açık kalmasına ihtiyaç duyulmamalı.

## 9. Tek ana kaynak ve sürüm yönetimi

Mevcut iki depoyu incele.

- YGDS
- YGDS-kabul-devir

Hangi deponun ana kaynak olduğunu kesinleştir.

Deneme ve canlı sürüm arasındaki farklılıkları çıkar.

Önceki geliştirmeleri kaybetmeden ortak bir geliştirme sistemi oluştur.

Önerilen dal yapısı mevcut projeye uygunluğu doğrulandıktan sonra kullanılabilir.

~~~text
main
develop
feature/kart-23-duzenleme
feature/kart-2-kapsam
feature/yayin-sistemi
fix/kayit-kapsam
release/1.0.xxx
~~~

### Kurallar

- Aynı sürüm numarasıyla farklı içerikler yayımlanmasın.
- Eski bir paket yeni sürümün üzerine yazılmasın.
- Her sürümün benzersiz kimliği olsun.
- Her paketin SHA-256 özeti kaydedilsin.
- Her yayın GitHub commit kimliğiyle ilişkilendirilsin.
- Aynı anda yapılan çalışmalar birbirini ezmesin.
- Çakışan değişiklikler otomatik olarak yanlış birleştirilmesin.
- Birleştirmeden önce güncel ana kaynakla testler yeniden çalıştırılsın.
- Önceki sürümlere güvenli dönüş mümkün olsun.

## 10. Mevcut sürüm bilgileri

Aşağıdaki bilgiler önceki çalışmalar sırasında kaydedilmiştir. İşe başlarken mutlaka güncel durumlarını yeniden kontrol et.

| Bileşen | Son bilinen durum |
|---|---|
| Canlı sürüm | 1.0.252 |
| Hazırlanan canlı aday | 1.0.253 |
| Deneme sürümü | 069 |
| Deneme dalı | deneme-merkezi-yayin |
| Deneme commit | 65c4da9 |
| Canlı aday dalı | qa/saha-069-live-252 |
| Canlı aday commit | 8d88cd1 |
| Kabul raporu commit | f8d3dd5 |

### Deneme deposunda görülen geliştirmeler

| Sürüm | Çalışma |
|---|---|
| 062 | Dükkân ve asma kat kapsam güncellemesi |
| 063 | Kart 2 kapsam özetinin sadeleştirilmesi |
| 064 | Kart 23 açıklamasının sadeleştirilmesi |
| 065 | Kart 23 genişlik hesaplarının satırlara ayrılması |
| 066 | Kart 23 hesap alanının içeriğe göre boyutlandırılması |
| 067 | Kart 23 föy yüksekliği sınırının kaldırılması |
| 068 | Kart 22 çıkış mesafesi ve eksik ölçüler |
| 069 | Kart 22 ölçüleri ve yağmurlama bölümünün düzenlenmesi |

### Kritik sürüm uyarısı

Hazırlanan 1.0.253 canlı adayında yalnızca deneme 069 içerisindeki m.39/3 ve m.39/4 ölçü panelinin canlı 1.0.252 üzerine uyarlandığı bildirilmiştir.

Deneme ortamındaki tüm kart geliştirmelerinin bu pakete dahil olduğunu varsayma.

Özellikle 062–069 arasındaki değişiklikleri tek tek karşılaştır.

Canlıya eksik güncelleme gönderme.

Yeni sürüm oluşturulması gerekiyorsa mevcut en güncel sürümü kontrol ederek uygun numarayı belirle.

## 11. Önceki kabul testleri

Önceki geliştirici tarafından bildirilen sonuçlar aşağıdadır.

| Kabul testi | Sonuç |
|---|---|
| Masaüstü ölçü paneli | Geçti |
| Mobil ölçü paneli | Geçti |
| Kayıt ve yeniden açma | Geçti |
| Web korumalı testleri | 148/148 |
| Windows Native korumalı testleri | 148/148 |
| Merkezi yayın testleri | 41/41 |

Hostinger yayın izninin etkinleştirildiği bildirilmiştir.

Ancak imzalama bağlantısı bekleniyordu.

Canlı yayının tamamlandığını varsayma.

Yeni yapılacak değişikliklerden sonra bütün testleri tekrar çalıştır.

Önceki test sonuçlarını yeni sürümün test sonucu olarak kullanma.

## 12. Kart 2 – Aynı binada farklı kullanım

Bu kart daha önce çok karışık hale geldi.

Kartın sade, anlaşılır ve kompakt olması gerekiyor.

### İstenen görünüm

~~~text
Aynı binada farklı kullanım var mı?

[ Hayır ] [ Var ] [ Bilinmiyor ]

Gerekli yangın ayrımı sağlanıyor mu?

[ Evet ]

Denetim kapsamı
Otel · Dükkân kapsam dışında · Ortak kaçış yok

                                      [ Düzenle ]
~~~

Ayrıntılı alanlar yalnızca Düzenle seçildiğinde açılmalı.

- Farklı kullanım türü
- Bölüm adı
- Denetim kapsamı
- Ortak kaçış durumu
- Mahal bağlantıları
- Asma kat bağlantısı
- Gerekli teyitler

Aynı açıklamalar birden fazla yerde tekrar edilmemeli.

Mevzuat ve önceki kayıt bilgileri açılır bölümde bulunmalı.

Güvenlik açısından gerekli teyitler korunmalı.

### Kayıt kalıcılığı

Kullanıcı kaydı kaydedip kapattığında ve yeniden açtığında yaptığı bütün seçimler korunmalı.

Dükkân kapsam dışında seçilmişse tekrar kapsam seçimi istenmemeli.

Asma katın bağlı olduğu kullanım kaybolmamalı.

Kart 2 ile Kat, Alan ve Kullanıcı Yükü ekranı aynı kapsam verisini kullanmalı.

## 13. Dükkân ve asma kat örnek kabul testi

Örnek kayıt adı **062 kapsam testi · Dükkân ve asma kat · R1**

| Alan | Değer |
|---|---|
| Bina kullanımı | Otel |
| Farklı kullanım | Var |
| İkinci kullanım | Mağaza / market / çarşı |
| Bölüm adı | Dükkân |
| Dükkân kapsamı | Kapsam dışında |
| Ortak kaçış | Hayır |
| Zemin kat fiziksel alanı | 298 m² |
| Depo | 89 m² |
| Dükkân | 209 m² |
| Asma kat | 162 m² |
| Asma kat bağlantısı | Dükkân |
| Depo kullanıcı yükü | 3 kişi |

### Kontrol edilecek işlemler

1. Örnek kaydı aç.
2. Dükkânı kapsam dışında seç.
3. Asma katı Dükkân kullanımına bağla.
4. Kullanılan gerçek duruma göre gerekli teyitleri işle.
5. Kaydet.
6. Kaydı kapat.
7. Tekrar aç.
8. Kart 2 kapsam özetini kontrol et.
9. Düzenle butonuna bas.
10. Dükkân seçimini doğrula.
11. Asma kat bağlantısını doğrula.
12. Kat ve kullanıcı yükü ekranına geç.
13. Alanların doğru hesaplandığını kontrol et.
14. Aynı alanın iki kez hesaba katılmadığını doğrula.

Zemin katın fiziksel alanı ile alt mahallerin toplamı birbirine eklenmemeli.

Kapsam dışındaki mahal, denetlenen bölümün kullanıcı yüküne yanlışlıkla dahil edilmemeli.

Bina genelini ilgilendiren mevzuat kontrolleri korunmalı.

## 14. Kart 23 – Kaçış yollarının temiz genişliği

**Kaçış yollarının temiz genişliği yeterli mi?**

İlgili mevzuat m.32/2, m.33/1, m.33/2, m.33/4 ve m.33/5.

Mevcut sorun, uzun otomatik hesap açıklamalarının kartın tamamını kaplamasıdır.

Kullanıcı bütün hesap metnini görmek zorunda kalmamalı.

### İstenen sade görünüm

~~~text
Kaçış yollarının temiz genişliği yeterli mi?

Durum
İlave tespit gerekli

Eksik bilgi
Kat yükünün çıkışlara dağılımını teyit edin.

Ölçülen net genişlik
130 cm

Kısa değerlendirme
Nihai değerlendirme için çıkış dağılımı gerekli.

[ Hesap ayrıntıları ]
[ Mevzuat ]
[ Önceki kayıt ]
~~~

Hesap ayrıntıları açıldığında aşağıdaki bilgiler düzenli satırlarda gösterilmeli.

- Kat adı
- Kullanıcı yükü
- Gerekli toplam genişlik
- Tekil geçiş alt sınırı
- Dış çıkış kapıları
- Diğer kapılar
- Merdivenler
- Koridorlar
- Rampalar
- Mevcut ölçü
- Çıkışlara dağılım
- Eksik bilgiler
- Nihai değerlendirme

Uzun hesap metinleri veri kaybına uğramamalı.

Kullanıcının kendi yazdığı saha tespiti korunmalı.

Otomatik hesap açıklamaları ile kullanıcı açıklamaları birbirinden ayrılmalı.

Hesap mantığı ve mevzuat kontrolleri arayüz sadeleştirilirken bozulmamalı.

## 15. Kart 23 yerel referans kodu

Aşağıdaki kod daha önce yerel ortamda hazırlanmış alternatif bir çalışmadır.

Yerel commit **5e8eb41**

Bu çalışma 063 tabanlıdır.

Uzak depoda daha sonra yapılan 064–067 düzenlemelerini kontrol etmeden doğrudan uygulama.

~~~diff
--- a/inspection.js
+++ b/inspection.js
@@ -3223,2 +3223,12 @@
   source=compact061(source);
+  const widthEditorAnchor='c.body.append(ed.wrap);';
+  if(source.split(widthEditorAnchor).length!==2)throw Error('Kart 23 tespit alanı bulunamadı.');
+  source=source.replace(widthEditorAnchor,()=>`if(m74Field(r)&&!r.m24Review&&r.key==='width'&&ed.field.value.length>220){
+    const detail=ygdsFoyEl('details','width-finding');
+    detail.dataset.keepOpen=r.id+'-width-finding';
+    detail.open=expandedPanels.has(detail.dataset.keepOpen);
+    detail.append(ygdsFoyEl('summary','','Tam tespit ve hesap ayrıntıları'),ed.wrap);
+    c.body.append(ygdsFoyEl('p','', 'Genişlik değerlendirmesi: '+regReportStatus(r)+'.'),detail);
+   }else c.body.append(ed.wrap);`);
+
   return source;
~~~

Bu kodun amacı uzun tespit açıklamalarını açılır bölümde göstermek ve kısa değerlendirme durumunu görünür tutmaktır.

## 16. Örnek test kaydı

Aşağıdaki JSON önceki devir paketindeki başlangıç test verisidir.

Bu kayıt henüz kapsam seçimlerinin uygulanmadığı başlangıç durumunu içerir. Dükkânı kapsam dışında seçip asma katı bağladıktan sonra kayıt kalıcılığı test edilmelidir.

Dosya adı **062-kapsam-deneme.json**

~~~json
{
  "schema": "yds-offline-1",
  "building": {
    "name": "062 kapsam testi · Dükkân ve asma kat",
    "buildingType": "otel",
    "regime": "Yeni",
    "permit": "2020-01-01",
    "inspectionDate": "2026-12-17",
    "ydsT41RegimeMode": "manual",
    "ydsM135Manual": true,
    "hasMixedUse": "Var",
    "mixSecondary": "ticaret",
    "ydsT39ScopeKind": "part",
    "scope": "Otel bölümü",
    "floorPlanTotal": "2",
    "basementCount": "0",
    "basementPresence": "Yok",
    "ygdsMezzParent": "Zemin",
    "m79FloorArea_z": "298",
    "m79FloorArea_asma": "162",
    "ygdsScope58": {
      "main": "otel",
      "shared": "Hayır",
      "rev": 1,
      "floors": [],
      "rows": [
        {
          "id": "u1",
          "name": "Dükkan",
          "type": "ticaret",
          "mode": "Tamamı",
          "detail": ""
        }
      ],
      "links": [
        {
          "room": "shop",
          "use": "main",
          "out": false
        }
      ]
    }
  },
  "rooms": [
    {
      "id": "shop",
      "name": "Dükkan",
      "area": "209",
      "floor": "Zemin",
      "factor": "m133IndependentShop",
      "highRisk": "Hayır",
      "known": "",
      "confirmed": false
    },
    {
      "id": "depot",
      "name": "Depo",
      "area": "89",
      "floor": "Zemin",
      "factor": "19",
      "highRisk": "Hayır",
      "known": "",
      "confirmed": true
    },
    {
      "id": "mezz",
      "name": "Asma Kat (Zemin)",
      "area": "162",
      "floor": "Asma Kat (Zemin)",
      "factor": "m133IndependentShop",
      "highRisk": "Hayır",
      "known": "",
      "confirmed": false
    }
  ],
  "meta": {
    "inspectionMode": "field"
  },
  "checks": {},
  "additional": []
}
~~~

## 17. Otomatik test sistemi

GitHub Actions veya mevcut merkezi test altyapısıyla aşağıdaki testleri kur ve çalıştır.

### Uygulama testleri

- Web korumalı testleri
- Windows Native korumalı testleri
- Merkezi yayın testleri
- Eski kayıt uyumluluğu
- Yeni kayıt oluşturma
- Kaydetme
- Kaydı kapatma
- Yeniden açma
- Çevrimdışı çalışma
- Kayıt aktarımı
- Kullanıcı yükü hesapları
- Kapsam dışı alanlar
- Asma kat bağlantıları
- Kart 2
- Kart 22
- Kart 23
- Rapor oluşturma
- Mevzuat değerlendirmeleri
- Masaüstü görünümü
- Mobil görünüm

### Yayın testleri

- İmza doğrulaması
- Geçersiz imza reddi
- Değiştirilmiş paket reddi
- Sürüm numarası kontrolü
- SHA-256 doğrulaması
- Eski sürüme yanlışlıkla dönüşün engellenmesi
- Aynı sürümde farklı paket kontrolü
- Eksik dosya kontrolü
- Paket boyutu kontrolü
- Web ve Windows Native sürüm uyumu
- Geri dönüş testi

TEK03 paketleri için daha önce kullanılan 674.500 bayt sınırının halen geçerli olup olmadığını kontrol et.

Sınır geçerliyse otomatik testlere dahil et.

## 18. Çok kullanıcılı çalışma testi

Sistemin gerçekten çalıştığını göstermek için aşağıdaki senaryoları dene.

### Senaryo 1 – Farklı kartlar

Birinci kullanıcı Kart 2 üzerinde değişiklik yapsın.

İkinci kullanıcı Kart 23 üzerinde değişiklik yapsın.

Her iki değişiklik de korunarak birleştirilebilmeli.

### Senaryo 2 – Aynı dosya

İki farklı kullanıcı aynı dosyanın farklı bölümlerini değiştirsin.

Değişiklikler uyumluysa testlerden sonra birleştirilsin.

### Senaryo 3 – Çakışma

İki kullanıcı aynı satırı farklı şekilde değiştirsin.

Sistem çakışmayı algılamalı.

Birinin değişikliği diğerinin üzerine sessizce yazılmamalı.

### Senaryo 4 – İkinci yapay zekâ

İkinci bir yetkili yapay zekâ yeni oturumdan projeye bağlansın.

Önceki sohbeti okumadan aşağıdakileri yapabilsin.

- Projenin durumunu öğrenebilsin.
- Testleri çalıştırabilsin.
- Görev dalı oluşturabilsin.
- Değişiklik yapabilsin.
- Pull Request açabilsin.

Gerçek ikinci hesap veya ikinci araç erişimi yoksa bu testi yapılmış olarak gösterme.

### Senaryo 5 – Başarısız güncelleme

Bilerek başarısız olan bir testle yayın sürecini dene.

Hatalı sürümün canlıya ulaşamadığını doğrula.

## 19. Kalıcı proje hafızası

Projede aşağıdaki dokümantasyon yapısını mevcut dosyalarla uyumlu şekilde oluştur.

~~~text
YGDS/
│
├── README.md
├── AGENTS.md
├── DEVIR.md
├── CHANGELOG.md
├── YAYIN.md
├── TESTLER.md
├── MIMARI.md
├── YETKILER.md
│
├── docs/
│   ├── kartlar.md
│   ├── mevzuat.md
│   ├── surumler.md
│   ├── bilinen-hatalar.md
│   └── geri-donus.md
│
└── .github/
    └── workflows/
~~~

Mevcut dosyaları incelemeden üzerlerine yazma.

### AGENTS.md

Projede çalışan yapay zekâların uyması gereken ortak geliştirme kurallarını içersin.

- Kurulum komutları
- Test komutları
- Proje yapısı
- Kodlama kuralları
- Sürüm yönetimi
- Korunacak özellikler
- Güvenlik kuralları
- Yayın işlemleri
- Devir işlemleri

### DEVIR.md

Her çalışma sonunda güncellensin.

Aşağıdaki bilgileri içersin.

~~~text
Son güncelleme tarihi
Güncel canlı sürüm
Güncel deneme sürümü
Aktif çalışma dalı
Son commit
Açık Pull Request'ler
Tamamlanan işler
Devam eden işler
Bilinen hatalar
Çalıştırılan testler
Başarısız testler
Yayın durumu
Bekleyen erişimler
Sonraki yapılacak işlem
~~~

### CHANGELOG.md

Her sürümde neyin değiştiği açıkça kaydedilsin.

### YAYIN.md

Yeni sürümün hazırlanması, imzalanması, yayımlanması ve geri alınması anlatılsın.

### YETKILER.md

Yeni ekip üyesinin ve yeni yapay zekânın projeye nasıl bağlanacağı anlatılsın.

Hiçbir dokümana gerçek parola, özel anahtar veya erişim tokenı yazılmasın.

## 20. Önceki geliştirmelerin korunması

Bu projenin en önemli sorunlarından biri daha önce düzeltilen hataların tekrar ortaya çıkmasıdır.

Bundan sonra düzeltilen her hata için mümkün olduğunca kalıcı otomatik regresyon testi oluştur.

Bir hatanın tekrar ortaya çıkması durumunda yayın otomatik durdurulsun.

Özellikle aşağıdaki bilgiler korunmalı.

- Bina kayıtları
- Denetim kayıtları
- Önceki saha tespitleri
- Kullanıcı açıklamaları
- Kat bilgileri
- Mahal bilgileri
- Kullanım kapsamı
- Kullanıcı yükleri
- Asma kat ilişkileri
- Mevzuat hesaplamaları
- Fotoğraflar ve ekler
- Raporlar
- Kullanıcı ayarları

Veri şeması değişiyorsa geriye uyumlu veri dönüşümü hazırla ve yedek üzerinden doğrula.

## 21. Geri dönüş ve yedekleme

Her canlı yayın öncesinde mevcut sağlam sürümü kaydet.

Aşağıdaki bilgileri sakla.

- Sürüm numarası
- GitHub commit
- Web paketi
- Windows Native paketi
- Manifest
- İmza
- SHA-256 özeti
- Veritabanı şema sürümü
- Yayın tarihi

Yeni sürümde kritik hata oluşursa kullanıcı verilerini kaybetmeden son sağlam sürüme dönülebilmeli.

Geri dönüş sürecini deneme ortamında gerçekten çalıştırarak doğrula.

## 22. İzin ve yetkilendirme konusunda özel talimat

Proje sahibinin her işlemde yeniden izin vermek zorunda kalmasını istemiyorum.

- Kalıcı GitHub ekip erişimini yapılandır.
- Desteklenen yapay zekâ bağlantılarını kullan.
- Rutin işleri merkezi otomasyona taşı.
- Tekrarlanan manuel yayın adımlarını kaldır.
- İmzalama işlemlerini merkezi hale getir.
- Test ve yayın sonuçlarını otomatik kaydet.
- İlk kurulum için gereken yönetici işlemlerini tek listede bildir.
- Daha önce verilmiş ve halen geçerli erişimleri tekrar isteme.
- Gereksiz sorularla çalışmayı durdurma.
- Bir işlemde erişim sorunu varsa bağımsız yapılabilecek diğer işleri sürdür.
- Sağlayıcıların zorunlu güvenlik kontrollerini koru.

İlk kurulumda gerçekten gerekiyorsa aşağıdaki yetkileri topluca bildir.

| Yetki | Amaç |
|---|---|
| GitHub depo yönetimi | Ekip ve depo yapılandırması |
| GitHub Actions | Otomatik test ve yayın |
| GitHub App kurulumu | Kalıcı uygulama bağlantısı |
| GitHub Environments | Korunan yayın ortamı |
| Hostinger yayın erişimi | Otomatik dağıtım |
| Merkezi imzalama hizmeti | Güvenli paket imzalama |
| Deneme ortamı yönetimi | Kabul testleri |

Gereken erişimlerin tamamını ilk incelemede belirlemeye çalış.

## 23. Kesinlikle yapılmaması gerekenler

- Canlı uygulamadaki mevcut verileri silme.
- Önceki geliştirmeleri ezme.
- Doğrulanmamış sürümü canlıya gönderme.
- İmzalama kontrolünü kaldırma.
- Özel anahtarı GitHub deposuna koyma.
- GitHub erişim tokenını sohbet üzerinden isteme.
- Her ekip üyesine gereksiz yönetici yetkisi verme.
- Testleri geçmek için test kapsamını zayıflatma.
- Yapılmamış testi başarılı gösterme.
- Eski test sonuçlarını yeni sürüme aitmiş gibi gösterme.
- Sadece yerel değişiklik yapıp yayımlanmış gibi bildirme.
- Sadece dosya hazırlayıp sistem kurulmuş gibi davranma.
- Mevcut çalışan kodu incelemeden projeyi baştan yazma.
- Kullanıcı kayıtlarını bozacak veri dönüşümü yapma.

## 24. İş sonunda teslim edilecek rapor

Çalışma tamamlandığında aşağıdaki tabloyu gerçek sonuçlarla doldur.

| İşlem | Durum | Kanıt |
|---|---|---|
| GitHub kalıcı ekip erişimi | | |
| Farklı yapay zekâ erişimi | | |
| Tek ana kaynak | | |
| Otomatik test sistemi | | |
| Otomatik birleştirme | | |
| Çakışma kontrolü | | |
| Deneme ortamına otomatik yayın | | |
| Merkezi imzalama | | |
| Hostinger otomatik yayın | | |
| Canlıya otomatik yayın | | |
| Web doğrulaması | | |
| Windows Native doğrulaması | | |
| Kart 2 kontrolü | | |
| Kart 22 kontrolü | | |
| Kart 23 kontrolü | | |
| Dükkân kapsam testi | | |
| Asma kat bağlantı testi | | |
| Kayıt ve yeniden açma | | |
| İkinci kullanıcı testi | | |
| İkinci yapay zekâ testi | | |
| Güvenli geri dönüş | | |
| Kalıcı proje hafızası | | |

Her tamamlanan işlem için ilgili GitHub bağlantısını, commit kimliğini, test sonucunu veya doğrulama kaydını paylaş.

Tamamlanamayan işlemleri ve gerçek nedenlerini ayrıca belirt.

## 25. Son talimat

Bu projede temel hedefimiz herhangi bir kişiye, bilgisayara, tarayıcıya, sohbet geçmişine veya tek bir yapay zekâ sağlayıcısına bağımlı kalmadan çalışabilmektir.

Bugün bir ekip üyesi veya yapay zekâ geliştirme yaptığında yarın başka bir ekip üyesi veya yapay zekâ aynı projeye bağlanarak kaldığı yerden devam edebilmelidir.

Bütün çalışmalar GitHub üzerinden takip edilebilmeli.

Geçmiş geliştirmeler kaybolmamalı.

Her seferinde proje sahibinden rutin izin istenmemeli.

**Öncelikle mevcut sistemi incele, ardından gerekli altyapıyı kur, test et, doğrula ve kalıcı olarak belgele.**

**Sadece nasıl yapılacağını anlatmakla yetinme. Yetkin dahilindeki işlemleri gerçekleştir.**

**İşe şimdi başla.**
