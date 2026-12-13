---
title: "NemesIIS (CVE-2026-142748): ASP.NET'in Kendi Derleyicisi Saldırgana Nasıl Çalıştı?"
layout: post
date: 2026-12-13 12:00
tag:
- AppSec
- ASP.NET
- IIS
- CVE-2026-142748
star: false
category: blog
author: hakanyazici
description: ASP.NET ve IIS'teki kimlik doğrulamasız RCE açığı NemesIIS'in kök nedeni, sahadaki sömürü zinciri, tespit yöntemleri ve yamadan sonra bile yapılması gerekenler.
---

> **TL;DR**
>
> - **Ne:** CVE-2026-142748 (NemesIIS), ASP.NET/IIS'te tek HTTP isteğiyle, kimlik doğrulamasız kod çalıştırma. CVSS 9.8, varsayılan kurulumda sömürülebiliyor.
> - **Neden:** ASP.NET, sayfa yolunu çalışma zamanında ürettiği VB.NET koduna kaçış uygulamadan yazıyor. Kıvrık tırnak ve U+2028 satır ayırıcısıyla saldırganın kodu IIS'in derleyicisinde derlenip çalışıyor.
> - **Durum:** 8 Aralık'ta yamalandı, aynı gece sömürülmeye başlandı, CISA KEV'de. Binlerce sunucuda sömürü, bazılarında fidye yazılımı görüldü.
> - **Kimler:** .NET Framework 3.5 ve 4.6.2–4.8.1 üzerindeki ASP.NET, Exchange ve SharePoint. Windows Server 2012/2012 R2 için yama yok. ASP.NET Core etkilenmiyor.
> - **Yapılacaklar:** 8 Aralık .NET ve 10 Aralık Windows güncellemelerini kurup sunucuyu yeniden başlatın. Yama öncesi açıkta kalan sunucularda machine key'leri ve sırları değiştirin, `w3wp.exe` → `vbc.exe` → `cmd`/PowerShell zincirini arayın.

8 Aralık 2026'da Microsoft, .NET Framework için kritik bir güvenlik güncellemesi yayınladı. Aynı gece ilk sömürü denemeleri başladı, ertesi gün CISA açığı Bilinen Sömürülen Açıklar (KEV) kataloğuna ekledi. CVE-2026-142748, keşfeden ekibin verdiği adla **NemesIIS**, tek bir HTTP isteğiyle, kimlik doğrulama ve kullanıcı etkileşimi olmadan kod çalıştırmaya izin veriyor. CVSS 3.1 puanı 9.8, vektörü `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`.

Bu yazıda açığın teknik mekanizmasını, sahada gözlenen saldırı zincirini, tespit için bakılacak yerleri ve yamadan sonra bile yapılması gereken işleri ele alacağım.

# Zaman çizelgesi

- **2 Aralık:** Searchlight Cyber araştırmacısı Adam Kues ve OpenAI, açığı birlikte Microsoft'a bildirdi. Kues, yaklaşık bir aylık IIS incelemesinde OpenAI'ın siber güvenlik odaklı **Daybreak** modellerinden yardım aldığını söylüyor.
- **8 Aralık:** Microsoft, Aralık Patch Tuesday kapsamında .NET Framework güncellemelerini yayınladı. VulnCheck aynı gün sınırlı bir PoC paylaştı. Wiz, ilk tarama denemelerini 23:22 UTC'de kaydetti.
- **9 Aralık:** Geniş çaplı sömürü dalgası başladı (GreyNoise, Wiz, VulnCheck, Huntress). CISA açığı KEV kataloğuna ekledi ve federal kurumlara 12 Aralık'a kadar süre verdi.
- **10 Aralık:** Microsoft, ilişkili iki IIS/HTTP.sys açığı (CVE-2026-105519 ve CVE-2026-145705) için acil (out-of-band) Windows güncellemesi çıkardı.
- **11 Aralık:** Microsoft, aktif sömürüye dair ayrıntılı tespit ve önlem rehberini yayınladı.
- **12 Aralık:** Huntress, fidye yazılımı vakalarının başladığını raporladı.

Bildirimden yamaya 6 gün, yamadan ilk sömürü denemesine birkaç saat. Searchlight, IIS'in yaygınlığı ve sömürünün kolaylığı nedeniyle tam teknik detayları ilk aşamada yayınlamadı. Buna rağmen araştırmacılar ve saldırganlar yamayı tersine mühendislikle analiz ederek zinciri bir günden kısa sürede yeniden kurdu.

İşin ilginç tarafı, açığın yapay zekâ desteğiyle bulunması ve Microsoft'un saldırıların önemli bir kısmında **ARTEX** adlı, yapay zekâ ajanlarıyla çalışan bir saldırı framework'ünü doğrudan gözlemlemesi. Yani hem keşif hem sömürü tarafında makineler devrede.

# Teknik analiz: Açık nasıl çalışıyor?

## Arka plan: ASP.NET'in çalışma zamanı derlemesi

Klasik ASP.NET (Web Forms), bir `.aspx` sayfası ilk kez istendiğinde şu adımları izler:

1. `BuildManager`, sayfayı ayrıştırır ve CodeDOM ile C# veya VB.NET kaynak koduna çevirir.
2. Hata ayıklayıcı, derlenmiş kodu orijinal `.aspx` satırlarıyla eşleştirebilsin diye üretilen koda satır direktifleri (VB'de `#ExternalSource("dosya_yolu", satır)`, C#'ta `#line`) yazılır. Bu direktiflerin içinde sayfanın **sanal yolu** bulunur.
3. Kaynak, `csc.exe` veya `vbc.exe` ile derlenir. Çıktı `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files\` altına `App_Web_*.dll` olarak yazılır ve `w3wp.exe` tarafından yüklenir.

Normalde bu yol, sunucu tarafından belirlenen güvenilir bir değerdir. NemesIIS'te bu varsayım çöküyor.

## Üç mantık hatasından oluşan zincir

Searchlight'ın tanımıyla açık "tamamen mantık tabanlı", bellek bozulması yok. Bitdefender'ın analizine göre zincir üç zayıflığın birleşiminden oluşuyor:

**1. Legacy yol normalizasyonunda path traversal.** Legacy path handling modunda, üç veya daha fazla noktadan oluşan segmentler (`/.../`) "bir üst dizine çık" olarak yorumlanıyor. 259 karakteri (klasik `MAX_PATH` sınırı) aşan yollar için devreye giren yedek doğrulama bu biçimi yakalamıyor. Saldırgan, isteği bilerek uzatarak zayıf kontrol yoluna düşürüyor.

**2. Cookieless session URL yeniden yazmasında HTTP.sys atlatma.** ASP.NET, cookie kullanmayan oturumlar için `/(X(...))/` biçimindeki token'ları URL'den ayıklıyor. Bu yeniden yazma sırasında güncellenmeyen eski bir sorgu konumu işaretçisi, HTTP.sys'in çekirdek seviyesinde yaptığı yol doğrulamasının ötesine geçmeye izin veriyor.

**3. Üretilen VB.NET koduna code injection (CWE-94).** Sanal yol, `#ExternalSource` direktifinin içine **kaçış uygulanmadan** yazılıyor. VB.NET derleyicisi, ASCII çift tırnağın yanında Unicode kıvrık tırnakları (`“` U+201C, `”` U+201D) ve tam genişlikli tırnakları da string sınırlayıcı olarak kabul ediyor. U+2028 (LINE SEPARATOR) karakterini de satır sonu sayıyor. ASCII tırnağı ve satır sonunu filtreleyen kontroller bu karakterleri görmüyor.

## Bu parçalar nasıl birleşiyor?

Huntress'in sahada topladığı istek loglarında görülen yapı şöyle (çalışan bir payload değil, kalıp):

```
/:”,1)<U+2028>Shared Sub New ... HttpContext.Current.Response ... #Const P=1 ...
    /.../.../.../Windows/WinSxS/<...>aspnet_webadmin<...>/default.aspx
```

Bu kalıbı adım adım okuyalım:

- `”,1)` parçası, `#ExternalSource("` ile açılan string'i kıvrık tırnakla kapatıyor ve direktifi sonlandırıyor.
- U+2028 yeni bir kod satırı başlatıyor. Böylece saldırganın yazdığı satırlar, ASP.NET'in ürettiği sınıfın içine gerçek kod olarak yerleşiyor.
- `Shared Sub New`, VB.NET'te statik constructor. Benim yorumum şu: Sınıf yüklendiği anda, herhangi bir metot çağrısını beklemeden çalıştığı için tercih ediliyor. `HttpContext.Current.Response` ise komut çıktısını HTTP yanıtına yazmak için kullanılıyor.
- `#Const`/`#If` önişlemci direktifleri, enjeksiyondan sonra kalan üretilmiş kodu derleme hatası vermeyecek şekilde etkisizleştiriyor.
- `/.../` segmentleri ve uzun yol, isteği **Windows'un kendi dosya sisteminde, WinSxS altında varsayılan olarak bulunan bir `.aspx` dosyasına** yönlendiriyor.

Son nokta, açığın neden "varsayılan kurulumda" sömürülebildiğini açıklıyor. Saldırganın sunucudaki uygulamanızı bilmesine gerek yok. Derlenecek sayfa zaten işletim sistemiyle geliyor. Searchlight, açığı temiz bir Windows kurulumunda, ASP.NET etkin ve varsayılan site değiştirilmemiş hâlde doğruladı. Kues'in demosunda OWA, RD Web Access, WSUS ve Citrix StoreFront da var. Exchange üzerinde kod SYSTEM yetkisiyle çalışabiliyor.

## Yama neyi değiştirdi?

TrustedSec'in analizine göre güncelleme, CodeDOM'un pragma dosya adlarını temizlemesini ve şüpheli fiziksel yol kontrollerini sıkılaştırıyor. Bu korumalar uyumluluk için kapatılabiliyor. Yamalı bir sunucuda bile şu ayarlardan biri etkinse inceleme gerekir:

- `Switch.System.CodeDom.Compiler.DoNotSanitizeCodeDomPragmaFileName`
- `Switch.System.Web.UseLegacySuspiciousPhysicalPathCheck`
- `aspnet:UseLegacySuspiciousPhysicalPathCheck`

Bu yüzden yamayı geçirmek yetmez. `web.config`, `machine.config` ve `Aspnet.config` dosyalarında bu switch'lerin gerçek değerlerini kontrol edin.

## Etkilenen ve etkilenmeyen sistemler

| | Durum |
|---|---|
| ASP.NET (Web Forms) / .NET Framework 3.5, 4.6.2–4.8.1 | Etkileniyor |
| Windows Server 2016, 2019, 2022, 2025, Windows 10/11 (IIS + ASP.NET) | Etkileniyor, yama var |
| Windows Server 2012 / 2012 R2 | Etkileniyor, **yama listelenmiyor** |
| Exchange, SharePoint, Symantec Enterprise Vault ve çalışma zamanı derlemesi kullanan üçüncü parti uygulamalar | Etkileniyor |
| ASP.NET Core, .NET Core, .NET 5+ | Etkilenmiyor |

Bitdefender'a göre yayınlanan saldırı zinciri, sitenin `web.config` dosyasındaki `targetFramework` değeri 4.6.2'nin altında olduğunda ya da hiç belirtilmediğinde açık olan legacy path handling'e bağlı. Burada dikkat: Belirleyici olan sunucuya kurulu .NET sürümü değil, uygulamanın **hedeflediği** sürüm. Sunucuda 4.8.1 kurulu olsa bile `targetFramework` belirtilmemiş eski bir uygulama bu moda düşer. Yine de injection hatasının kendisi her durumda var, yani yeni bir framework hedefleyen siteler için de yama şart.

VulnCheck internete açık yaklaşık 2,2 milyon IIS, ASP.NET, Exchange ve SharePoint sunucusu sayıyor. Yama seviyesi dışarıdan görülemediği için kaçının savunmasız olduğu bilinmiyor.

Türkiye açısından bu tablo özellikle ciddi. Bankacılık, sigortacılık, kamu ve büyük holdinglerde yıllardır çalışan, `targetFramework` değeri hiç güncellenmemiş Web Forms uygulamaları ve hâlâ Windows Server 2012 R2 üzerinde duran sunucular az değil.

# Sahada ne görülüyor?

Huntress, 12 Aralık itibarıyla yaklaşık 3.066 kuruluşta en az 3.395 sunucuda sömürü gördü. Acronis'e göre ortada tek bir aktör yok, aynı açığı kullanan çok sayıda bağımsız operatör var ve bunlar çoğu zaman aynı sunucuyu paylaşıyor. Gözlenen aşamalar:

- **Keşif:** `whoami`, `hostname`, `ipconfig`, `tasklist`, `netstat -ano`, `net user`. Çıktılar `C:\Windows\TEMP\o_??????.txt` gibi dosyalara yazılıp geri okunuyor.
- **Sır toplama:** `findstr` ile `.config` dosyalarında `machineKey` ve bağlantı dizesi taraması, PowerShell reflection ile `ValidationKeyInternal`/`DecryptionKeyInternal` okuma, `curl.exe` ile AWS/Azure/GCP metadata servislerinden token çekme.
- **Kalıcılık:** `_vti_<6hex>.aspx` gibi webshell'ler, `svc_iis` ile başlayan arka kapı hesapları, zamanlanmış görevler.
- **Yetki yükseltme:** GodPotato ve print spooler named pipe teknikleri.
- **Yük:** Cobalt Strike, NukeRAT, TDGate RAT, XMRig, EDR öldürücüler. Ethereum kontratından C2 adresi alan (EtherHiding) bir Python arka kapısı da var.
- **Fidye yazılımı:** Bitdefender Mallox denemeleri gördü. Huntress, 12 Aralık'tan itibaren ağırlıklı olarak Windows Server 2012 R2'de dosyaları `.sorry` uzantısıyla şifreleyen vakalar raporladı. Bu sunucuların yaması olmaması tesadüf değil.

Acronis'in önemli bir gözlemi var: En gelişmiş kampanyanın ikinci aşaması, application pool varsayılan kimlikle (`ApplicationPoolIdentity`) çalışırken hiç devreye girememiş. En az yetki ilkesi burada doğrudan hasarı sınırlamış.

# Tespit: Nereye bakmalı?

## IIS logları

- Kıvrık tırnak (`%E2%80%9D`) veya U+2028 (`%E2%80%A8`) içeren URL'ler, `/:”,1)` ile başlayan yollar
- Yolda `Shared Sub New`, `HttpContext`, `#Const` gibi kod parçaları
- 259 karakteri aşan, art arda `/.../` segmentleri içeren istekler
- `/(X(A))/` gibi cookieless session token'larından sonra gelen `..` segmentleri
- `Windows/WinSxS` ve `aspnet_webadmin` geçen istekler

Logları incelerken URL'yi iki kez decode edin. Saldırganlar çift kodlama kullanıyor.

## Uç nokta ve süreç ağacı

En güçlü sinyal şu zincir: `w3wp.exe` → `vbc.exe` → birkaç saniye içinde `cmd.exe`, `powershell.exe` veya `sqlps.exe`. İşlem `S-1-5-82-` ile başlayan bir application pool hesabı altında çalışıyor. Tek başına `w3wp.exe` → `vbc.exe` normal sayfa derlemesi de olabilir. Yanında kabuk görmüyorsanız bunu destekleyici kanıt olarak değerlendirin.

Ayrıca `w3wp.exe` altında `certutil -urlcache`, `mshta.exe`, `rundll32`, `schtasks /create` ve `wmic process call create` arayın.

## Derleme önbelleği

Elastic'in önerdiği yöntem bence en değerli olanı: `Temporary ASP.NET Files` altındaki `.compiled` kayıt dosyalarında `virtualPath` alanını tarayın. Bu alanda VB direktifi kapatma ve satır sonu karakterleri görüyorsanız, o kaydın işaret ettiği `App_Web_*.dll` saldırganın derlenmiş kodudur. Bu kanıt, loglar silinse bile diskte kalır. Uygulamanızda `tempDirectory` özelleştirilmişse o dizini de tarayın.

## Windows olayları

- **Security 4688** (komut satırı denetimi açıkken) ve **Sysmon 1:** Yukarıdaki süreç zincirleri
- **Security 4663:** WinSxS altındaki `.aspx` dosyasına erişim (SACL tanımlıysa)
- **PowerShell 4104:** `machineKey` ve `ValidationKey` geçen script block'ları
- **Application 1316** (olay kodu 4009, "Viewstate was invalid"): Machine key'i değiştirdikten sonra bu olayların artması, birinin çalınmış eski anahtarla ViewState göndermeye devam ettiğini gösteriyor olabilir.

Tek bir şüpheli istek ihlalin kanıtı değil. Log eşleşmesini süreç ağacı ve derleme önbelleği bulgusuyla doğrulayın.

# Hemen yapılması gerekenler

**1. İki güncellemeyi de kurun ve sunucuyu yeniden başlatın.**
- 8 Aralık .NET Framework güncellemesi NemesIIS'i kapatıyor.
- 10 Aralık Windows güncellemesi CVE-2026-105519'u (Microsoft'a göre sömürülen IIS erişim kısıtı atlatma) ve IIS2Bleed'i (CVE-2026-145705, HTTP.sys bellek sızıntısı) kapatıyor.

Biri diğerinin yerini tutmuyor. IIS'i veya application pool'u yeniden başlatmak yetmez, **sunucunun tamamı yeniden başlatılmalı.** Kurulumu `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\System.Web.dll` dosyasının ProductVersion değerini Microsoft'un tablosuyla karşılaştırarak doğrulayın:

```powershell
(Get-Item "$env:WINDIR\Microsoft.NET\Framework64\v4.0.30319\System.Web.dll").VersionInfo.ProductVersion
```

**2. Yama öncesi açıkta kalan sunucularda ihlal varsayımıyla hareket edin.** Yama, içeri girmiş saldırganı dışarı atmaz ve çalınmış anahtarları geçersiz kılmaz. Elinde machine key olan saldırgan, yamadan sonra da sahte ViewState ve kimlik doğrulama cookie'si üreterek kod çalıştırabilir. Elastic'in laboratuvar testinde IIS2Bleed'in de açık machine key'i sızdırdığını hatırlayın. Bu yüzden:

- `<machineKey>` değerlerini yenileyin. `AutoGenerate` kullanıyorsanız application pool profilindeki registry'de duran `AutoGenKeys` değerlerini sıfırlayın ya da açık (explicit) yeni anahtarlara geçin. Web farm'larda bütün düğümler aynı anahtarı kullanmalı, bunu planlayın.
- Bağlantı dizelerini, `appsettings` içindeki API anahtarlarını ve bulut kimlik bilgilerini değiştirin.
- Sunucunun bütünlüğünü doğrulayamıyorsanız bilinen temiz bir imajdan yeniden kurun.

**3. Uyumluluk switch'lerini kontrol edin.** Yukarıda listelenen üç switch'in hiçbirinin `true` olmadığından emin olun.

**4. Yamayamıyorsanız geçici önlem alın, ama güvenmeyin.**
- Erişimi kısıtlayın ve WAF kurallarını devreye alın. Microsoft, Azure Front Door ve Application Gateway için kurallar yayınladı. Cloudflare ve Akamai, Searchlight'ın geliştirdiği önlemlerle kenar kuralları ekledi. Kendi WAF'ınızda U+201D/U+2028 içeren ve çok uzun, `/.../` içeren yolları engelleyebilirsiniz.
- `web.config` içinde `targetFramework` değerini 4.6.2 veya üstüne çekin. Bu legacy path handling'i kapatır ama uygulamayı bozabilir, önce test edin:

```xml
<system.web>
  <httpRuntime targetFramework="4.8" />
  <compilation targetFramework="4.8" />
</system.web>
```

- `Switch.System.IO.UseLegacyPathHandling=false` konusunda kaynaklar çelişiyor. Microsoft ve VulnCheck bunu önlem olarak öneriyor, Bitdefender ise laboratuvar testlerinde etkisiz bulduğunu söylüyor. Bu belirsizlik varken buna tek başına güvenmeyin.
- IIS2Bleed için geçici çözüm HTTP/2 ve HTTP/3'ü registry üzerinden kapatmak. Bu gRPC'yi bozar.

**5. Windows Server 2012/2012 R2'yi izole edin veya kaldırın.** Yama yok ve fidye yazılımı vakalarının ağırlığı bu sürümlerde.

**6. Saldırı yüzeyini daraltın.** ASP.NET'e ihtiyaç duymayan IIS sunucularından ASP.NET özelliğini kaldırın. Application pool'ları `ApplicationPoolIdentity` ile çalıştırın, yerel veya domain admin yetkisi vermeyin. İnternete açık IIS'i domain controller üzerinde tutmayın.

# AppSec ekipleri için çıkarılacak dersler

**Framework de saldırı yüzeyidir.** Bu açık sizin kodunuzda değil, framework'ün kod üretim hattında. Kendi kodunuzu tarayan SAST aracı bunu hiçbir zaman bulamazdı. "Güvenilir" sayılan bir değer (dosya yolu) koda dönüştürülürken bağlamına uygun şekilde kaçışlanmadığı için oluşan klasik bir injection. Bu yüzden runtime ve altyapı envanterini AppSec programının dışında görmek hatalı.

**Envanter bilmediğiniz şeyi koruyamaz.** "Hangi sunucularımızda .NET Framework ve Web Forms çalışıyor, hangilerinin `targetFramework` değeri 4.6.2'nin altında, hangileri internete açık?" sorusuna dakikalar içinde cevap veremiyorsanız, bu hafta yaşadığınız sıkıntının ana kaynağı envanterdir.

**Legacy uygulamalar teknik borç değil, risk kaydıdır.** Web Forms uygulamalarını ASP.NET Core'a taşımak pahalı. Ama bu açık, o kararın maliyet tablosuna "aktif sömürülen 9.8'lik bir RCE" satırını ekledi.

**Yama SLA'larınızı gözden geçirin.** Açık yapay zekâ desteğiyle bulundu, yamadan saatler sonra sömürüldü ve saldırıların bir kısmı yapay zekâ ajanlarıyla yürütüldü. Kritik ve aktif sömürülen açıklar için 30 günlük SLA bu tempoda anlamını yitiriyor.

# Kaynaklar

- [Microsoft Security Blog: Critical ASP.NET and IIS vulnerabilities](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/)
- [Searchlight Cyber: NemesIIS](https://www.slcyber.io/research/nemesiis)
- [Bitdefender: NemesIIS Technical Advisory](https://www.bitdefender.com/en-us/blog/businessinsights/technical-advisory-nemesiis-rce-in-iis-and-aspnet-framework-cve-2026-142748)
- [Huntress: Exploitation of NemesIIS](https://huntress.com/blog/nemesiis-exploitation-iis-aspnet)
- [Elastic Security Labs: NemesIIS post-exploitation hunting](https://www.elastic.co/security-labs/threat-command/nemesiis-post-exploitation-hunting-iis)
- [TrustedSec: NemesIIS Detection and Response](https://trustedsec.com/blog/nemesiis-detection-and-response)
- [Acronis TRU: NemesIIS, 48 hours in](https://www.acronis.com/en/tru/posts/nemesiis-48-hours-in-who-is-exploiting-cve-2026-142748-and-what-they-want/)
- [VulnCheck: CVE-2026-142748 NemesIIS](https://www.vulncheck.com/blog/cve-2026-142748-nemesiis)
- [Horizon3.ai: CVE-2026-142748](https://horizon3.ai/attack-research/vulnerabilities/cve-2026-142748/)
- [BleepingComputer: NemesIIS flaw exposes Microsoft IIS servers](https://bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks)
