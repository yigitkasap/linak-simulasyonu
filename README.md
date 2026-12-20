<h1 align="center">SLI-25 tipi klinik linak · 3B eğitsel simülasyon</h1>

<p align="center">
  <b>Bir elektronun tabancadan numuneye yolculuğu: 7 aşamada doğrusal hızlandırıcı.</b><br>
  Tarayıcıda çalışan, Türkçe, temsili bir klinik linak modeli. Her sayı kaynağıyla birlikte.
</p>

<p align="center">
  <a href="https://yigitkasap.github.io/linak-simulasyonu/"><img alt="Canlı site" src="https://img.shields.io/badge/canl%C4%B1%20site-a%C3%A7-1b7d44?style=for-the-badge"></a>
</p>
<p align="center">
  <img alt="Astro: 6" src="https://img.shields.io/badge/Astro-6-1d2733?style=flat-square&logo=astro&logoColor=white">
  <img alt="Three.js: 0.186" src="https://img.shields.io/badge/Three.js-0.186-1d2733?style=flat-square&logo=threedotjs&logoColor=white">
  <img alt="TypeScript: strict" src="https://img.shields.io/badge/TypeScript-strict-1d2733?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Vitest: test" src="https://img.shields.io/badge/Vitest-test-1d2733?style=flat-square&logo=vitest&logoColor=white">
  <img alt="dil: Türkçe" src="https://img.shields.io/badge/dil-T%C3%BCrk%C3%A7e-c0392b?style=flat-square">
  <img alt="içerik lisansı: CC BY-SA 4.0" src="https://img.shields.io/badge/i%C3%A7erik%20lisans%C4%B1-CC%20BY--SA%204.0-1d2733?style=flat-square">
</p>

<p align="center"><img alt="Linak 3B sahnesi: elektron tabancası, hızlandırıcı yapı, slalom bükme, tungsten hedef, kolimatör ve numune; sağda aşama paneli" src="readme/ana.jpg" width="100%"></p>

## Neler var?

Simülasyon elektron demetini yedi aşamada takip eder; her aşamada sahne ilgili parçaya odaklanır ve panel
neler olduğunu anlatır:

1. **Tabanca:** ısıtılan katottan elektron salınır, yaklaşık 50 keV ile yapıya girer.
2. **Hızlanma:** mikrodalga ile hızlanma; ilerleyen dalga ve faz.
3. **Bükme:** slalom bükme mıknatısıyla demet hedefe yönlenir.
4. **Fren ışınımı:** tungsten hedefte X-ışını (bremsstrahlung) oluşur.
5. **Filtre:** düzleştirici filtre ve kolimatör ışın alanını biçimlendirir.
6. **Numune:** foton aktivasyonu.
7. **Sayım:** aktive olan numunenin gama tepesi sayılır.

<table>
  <tr>
    <td width="300" valign="top"><img alt="Telefonda linak simülasyonu" src="readme/telefon.jpg" width="280"></td>
    <td valign="top">
      <b>Önce tahmin et</b><br>Her aşamada önce kendi tahminini kilitlersin, sonra cevabı görürsün.<br><br>
      <b>Değerin nereden geldiği belli</b><br>Her sayı etiketli: <i>kaynak</i> (yayımlanmış bir belgeden), <i>hesap</i> (o kaynaklardan hesaplanan) ya da <i>temsili</i> (simülasyonun çalışması için seçilen).<br><br>
      <b>Erişilebilir</b><br>Açık ve koyu tema, hareketi azaltma seçeneği, sözlük, telefon düzeni.
    </td>
  </tr>
</table>

## Önemli not

- **Temsili modeldir.** Belirli bir üreticinin cihazı değildir; marka ya da logo kullanılmaz.
- **Eğitim amaçlıdır.** Klinik ya da radyasyon güvenliği kararlarında kullanılamaz.

## Bu depo

Bu depoda simülasyonun **derlenmiş** dosyaları var; GitHub Pages buradan yayımlar. Kaynak kod ayrı bir depoda tutuluyor.
Fizik hesapları saf işlevler olarak yazıldı ve Vitest ile test edildi. Sorun ya da öneri için [Issues](../../issues).

## English

A Turkish, browser-based educational 3D simulation of a representative clinical linear accelerator (SLI-25 type):
follow the electron beam through seven stages from the gun to photon activation of a sample. Every number is tagged as
sourced, computed or representative. For education only.

## Lisans

**İçerik: [CC BY-SA 4.0](LICENSE).** Dersler, metinler, sorular, çizimler, şemalar ve ekran görüntüleri
Creative Commons Atıf-AynıLisanslaPaylaş 4.0 lisansıyla paylaşılır:

- **Serbestsin:** kopyalayabilir, dağıtabilir, değiştirebilir, üzerine yenisini yapabilirsin; ticari kullanım dahil.
- **Atıf zorunlu:** kaynağı belirtmeli, değişiklik yaptıysan bunu söylemelisin. Atıf: *Mehmet Yiğit Kasap, SLI-25 tipi klinik linak 3B simülasyonu, https://yigitkasap.github.io/linak-simulasyonu/*.
- **Aynı lisansla paylaşma zorunlu:** türettiğin içeriği de CC BY-SA 4.0 ile herkese açık paylaşmak zorundasın.

**Yazılım kodu: © 2026 Mehmet Yiğit Kasap, tüm hakları saklıdır.** Bu depodaki derlenmiş kod (HTML yapısı, JavaScript, CSS)
CC BY-SA kapsamında değildir; izinsiz kopyalanamaz ve yeniden kullanılamaz.

Üçüncü taraf kütüphaneler ve yazı tipleri kendi lisanslarındadır: [NOTICE.md](NOTICE.md).
