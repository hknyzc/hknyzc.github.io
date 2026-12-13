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
description: ASP.NET ve IIS'teki kimlik doğrulamasız RCE açığı NemesIIS'in kök nedeni, aktif sömürü bulguları ve hemen yapılması gerekenler.
---

8 Aralık 2026'da Microsoft, .NET Framework için kritik bir güvenlik güncellemesi yayınladı. Ertesi sabah açık sahada sömürülmeye başlanmıştı. CVE-2026-142748, keşfeden ekibin verdiği adla **NemesIIS**, kimlik doğrulama ve kullanıcı etkileşimi gerektirmeyen bir uzaktan kod çalıştırma (RCE) açığı. CVSS 3.1 puanı 9.8.

Bu yazıda açığın nasıl çalıştığını, neden özellikle Türkiye'deki kurumsal ortamlar için önemli olduğunu ve yamayı geçirdikten sonra bile yapılması gereken işleri ele alacağım.

# Zaman çizelgesi

- **2 Aralık:** Searchlight Cyber (Assetnote) araştırmacısı Adam Kues açığı Microsoft'a bildirdi.
- **8 Aralık:** Microsoft yamayı yayınladı.
- **9 Aralık:** VulnCheck'in tuzak sistemleri sabah saatlerinde ilk sömürü denemelerini yakaladı. GreyNoise ve Huntress da aktif sömürü raporladı. Searchlight teknik detayları yayınladı.
- **10 Aralık:** Microsoft, ilişkili bir IIS açığı (CVE-2026-105519) için ayrı bir acil (out-of-band) güncelleme çıkardı.
- **11 Aralık:** Microsoft, aktif sömürüyü ve saldırı detaylarını kendi blogunda doğruladı.

Bildirimden yamaya 6 gün, yamadan sömürüye bir günden az. Yama ile saldırı arasındaki pencerenin artık saatlerle ölçüldüğünü bir kez daha görüyoruz.

# Açık nasıl çalışıyor?

ASP.NET Web Forms, bir `.aspx` sayfası ilk kez istendiğinde o sayfayı çalışma zamanında C# veya VB.NET kaynak koduna çevirir, derler ve `App_Web_*.dll` olarak yükler. Hata ayıklama kolaylığı için üretilen koda, sayfanın dosya yolunu içeren `#ExternalSource` satır direktifleri yazılır.

Sorun tam burada: **bu dosya yolu, üretilen kaynak koda kaçış (escape) uygulanmadan yazılıyordu.** Dosya yolunu kontrol edebilen bir saldırgan, derleyicinin göreceği koda kendi kodunu ekleyebiliyordu. Bitdefender'ın analizine göre zincir üç zayıflığın birleşiminden oluşuyor:

1. **Path traversal:** Eski (legacy) yol işleme modunda üç veya daha fazla noktadan oluşan diziler "bir üst dizine çık" olarak yorumlanıyor. 259 karakterden uzun yollar için devreye giren daha zayıf kontrol bu biçimi yakalamıyor.
2. **Cookieless session URL yeniden yazma:** Bu mekanizmadaki eskimiş bir sorgu konumu işaretçisi, HTTP.sys doğrulamasının ötesine geçmeye izin veriyor.
3. **Code injection (CWE-94):** VB.NET derleyicisi kıvrık ve tam genişlikli tırnakları ile U+2028 satır ayırıcısını sınırlayıcı ve satır sonu olarak kabul ediyor. Böylece yola gömülen kod, derleme sırasında gerçek kod olarak yorumlanıyor.

Sonuçta IIS worker process (`w3wp.exe`), VB derleyicisini (`vbc.exe`) çalıştırıyor ve saldırganın kodunu uygulamanın yetkileriyle yüklüyor. Searchlight'a göre açık, varsayılan site değiştirilmemiş temiz bir IIS ve ASP.NET kurulumunda bile sömürülebiliyor.

AppSec açısından dikkat çekici olan şu: Bu bir "kullanıcı girdisi SQL sorgusuna gitti" hikâyesi değil. Girdi, framework'ün kendi kod üretim hattına gidiyor. Kaynak kod analizi yapan bir SAST aracı uygulamanızda bunu hiçbir zaman bulamazdı, çünkü hata sizin kodunuzda değil.

# Kimler etkileniyor?

- **Etkilenen:** IIS üzerinde çalışan ASP.NET, .NET Framework 3.5 ve 4.6.2–4.8.1, Windows 10/11 ve Windows Server 2016–2025. Bu altyapıyı kullanan Exchange Server, SharePoint Server ve üçüncü parti ASP.NET uygulamaları da risk altında.
- **Etkilenmeyen:** ASP.NET Core, .NET Core ve .NET 5+.
- **Yamasız kalan:** Windows Server 2012 ve 2012 R2, yazı yazıldığı sırada Microsoft'un düzeltme tablosunda yer almıyor.

VulnCheck internete açık yaklaşık 2,2 milyon IIS, ASP.NET, Exchange ve SharePoint sunucusu sayıyor. Yama seviyesi dışarıdan görülemediği için bunların kaçının savunmasız olduğu bilinmiyor.

Türkiye için bu tablo özellikle ciddi. Bankacılık, sigortacılık, kamu ve büyük holdinglerde Web Forms ile yazılmış, yıllardır çalışan ve "dokunmayalım, çalışıyor" denen çok sayıda iç ve dış uygulama var. Bunların önemli bir kısmı hâlâ eski target framework'lerle çalışıyor, bu da sömürü zincirinin tam ihtiyaç duyduğu legacy path handling'in açık olması demek.

# Sahada ne görülüyor?

Microsoft, saldırıların önemli bir kısmında **ARTEX** adlı, yapay zekâ ajanlarıyla çalışan bir saldırı framework'ünü doğrudan gözlemlediğini söylüyor. Yani keşif, sömürü ve sonrası aşamaların bir kısmı otomatikleşmiş durumda. Bu, yamayı "bir sonraki bakım penceresine" bırakmanın neden artık geçerli bir strateji olmadığını gösteriyor.

Bitdefender'ın raporladığı sömürü sonrası aktiviteler:

- Cobalt Strike beacon'ları ve bellek içi shellcode
- Mallox fidye yazılımı denemeleri (SYSTEM yetkisiyle)
- Kripto madenciliği
- Güvenlik yazılımlarının devre dışı bırakılması
- Ortam değişkenleri, `appsettings` dosyaları ve **ASP.NET machine key'lerinin** çalınması
- `svc_iis` ile başlayan arka kapı yönetici hesapları
- Bağlantı dizeleri üzerinden SQL Server'a geçiş ve `xp_cmdshell`'in açılması

# Hemen yapılması gerekenler

**1. Her iki güncellemeyi de kurun ve sunucuyu yeniden başlatın.** 8 Aralık .NET Framework güncellemesi NemesIIS'i, 10 Aralık Windows güncellemesi CVE-2026-105519'u kapatıyor. Biri diğerinin yerini tutmuyor. IIS'i veya application pool'u yeniden başlatmak yetmez, **sunucunun tamamı yeniden başlatılmalı.** Kurulumu `System.Web.dll` dosyasının ProductVersion değerini Microsoft'un tablosuyla karşılaştırarak doğrulayın.

**2. Yama öncesi açıkta kalmış sunucularda ihlal varsayımıyla hareket edin.** Yama, içeri girmiş saldırganı dışarı atmaz. Machine key'leri, bağlantı dizelerini ve uygulama sırlarını değiştirin. Çalınmış bir machine key, yamadan sonra bile ViewState üzerinden kod çalıştırmaya imkân tanıyabilir.

**3. İzleri arayın.**
- `w3wp.exe` sürecinin `vbc.exe`, ardından saniyeler içinde `cmd`, PowerShell veya `sqlps.exe` başlatması
- IIS loglarında çok uzun ve nokta dizileri içeren yollar, `/(X(A))/` gibi cookieless session token'ları ve URL kodlanmış kıvrık tırnaklar veya satır ayırıcılar
- Beklenmeyen yönetici hesapları ve System32 altında `svchost.` ile başlayan tuhaf adlı dosyalar

Tek bir şüpheli istek, ihlal olduğunun kanıtı değil. Asıl güçlü sinyal `w3wp.exe` altında beklenmeyen alt süreçler.

**4. Yamayamıyorsanız geçici önlem alın, ama ona güvenmeyin.** Erişimi kısıtlayın, WAF kurallarını devreye alın (Microsoft, Azure Front Door ve Application Gateway için kurallar yayınladı). `targetFramework` değerini 4.6.2 veya üstüne çekmek saldırı zincirini kırıyor ama uygulamayı bozabilir. `UseLegacyPathHandling=false` ayarı konusunda kaynaklar çelişiyor: Microsoft ve VulnCheck bunu önlem olarak öneriyor, Bitdefender ise laboratuvar testlerinde etkisiz bulduğunu söylüyor. Bu belirsizlik varken asıl çözüm yamadır.

**5. Windows Server 2012/2012 R2 sunucularını izole edin veya kaldırın.** Bunlar için yama listelenmiyor.

**6. ASP.NET'e ihtiyaç duymayan IIS sunucularından ASP.NET'i kaldırın.** Saldırı yüzeyini daraltmanın en ucuz yolu bu.

# AppSec ekipleri için çıkarılacak dersler

**Envanter bilmediğiniz şeyi koruyamaz.** "Hangi sunucularımızda .NET Framework 4.x ve Web Forms çalışıyor, hangileri internete açık?" sorusuna dakikalar içinde cevap veremiyorsanız, bu hafta yaşadığınız sıkıntının ana kaynağı yama değil envanterdir.

**Framework de saldırı yüzeyidir.** Kodunuzu ne kadar iyi tararsanız tarayın, altında çalışan runtime'daki bir hata hepsini geçersiz kılabilir. SCA ve altyapı varlık yönetimini AppSec programının dışında görmek bu yüzden hatalı.

**Legacy uygulamalar teknik borç değil, risk kaydıdır.** Web Forms uygulamalarını ASP.NET Core'a taşımak pahalı bir iş. Ama bu açık, o kararın maliyet tarafına "aktif sömürülen 9.8'lik bir RCE" satırını ekledi.

**Yama SLA'larınızı gözden geçirin.** Kritik ve aktif sömürülen açıklar için 30 günlük SLA, saldırganın bir günde, üstelik yapay zekâ destekli araçlarla harekete geçtiği bir dünyada anlamını yitiriyor.

# Kaynaklar

- [Microsoft Security Blog: Critical ASP.NET and IIS vulnerabilities](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/)
- [Bitdefender: NemesIIS Technical Advisory](https://www.bitdefender.com/en-us/blog/businessinsights/technical-advisory-nemesiis-rce-in-iis-and-aspnet-framework-cve-2026-142748)
- [VulnCheck: CVE-2026-142748 NemesIIS](https://www.vulncheck.com/blog/cve-2026-142748-nemesiis)
- [Horizon3.ai: CVE-2026-142748](https://horizon3.ai/attack-research/vulnerabilities/cve-2026-142748/)
