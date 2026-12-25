# Elek

![Elek, açık ve koyu görünüm](ekran/kapak.png)

Sunucu adresleriniz bir spam kara listesine girince size haber veren WISECP modülü. E-postalarınızın neden ulaşmadığını gösterir.

## Ne Yapar?

<table>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/ekran-1.png" width="100%" alt="Sorunlu adresler">
            <h3>Kara Listelere Bakar</h3>
            <p>Sunucularınızın IP adreslerini günde dört kez dört listeye sorar.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/ekran-2.png" width="100%" alt="Kara listedeki adres">
            <h3>Ne Yapacağınızı Söyler</h3>
            <p>Hangi listede olduğunuzu ve çıkış sayfasını gösterir.</p>
        </td>
    </tr>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/ekran-3.png" width="100%" alt="Bütün adresler">
            <h3>Ad Kaydını Denetler</h3>
            <p>Ters DNS kaydı eksik veya yanlış olan adresi ayırır.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/ekran-4.png" width="100%" alt="Haber ayarı">
            <h3>Hemen Haber Verir</h3>
            <p>Listeye girince ve çıkınca size e-posta veya Telegram’dan yazar.</p>
        </td>
    </tr>
</table>

Görüntülerdeki kişiler ve kayıtlar uydurmadır.

## Kurulum

1. Sağdaki **Releases** (sürümler) bölümünden `Elek-0.1.0.zip` dosyasını indirin.
2. WISECP’de **Araçlar → Eklentiler** sayfasını açın, **Yeni Eklenti Yükle** ile bu dosyayı seçin.
3. Modülü etkinleştirin. Sol menüde **Domatesli** başlığının altında açılır.
4. WISECP’de **Ayarlar → Otomasyon** sayfasını açın ve zamanlanmış görevlerin çalıştığını denetleyin. Modül bilgilerini bu görevlerle yeniler.

## Güncelleme

Yeni sürüm çıkınca modülün ekranında yazar. Yeni dosyayı aynı yerden, **Yeni Eklenti Yükle** ile yükleyin. Kayıtlarınız ve ayarlarınız yerinde kalır.

## Başlarken

1. WISECP’de tanımlı sunucuların adreslerini kendisi bulur. Başka adresiniz varsa **Ayarlar**’a yazın.
2. **Sorun Çıkınca Haber Ver**’i açın ve **Deneme Haberi Gönder**’e basın.
3. Spamhaus’a da bakılmasını isterseniz spamhaus.com’dan aldığınız DQS anahtarını **Ayarlar**’a yazın.
4. Sunucunuz herkese açık bir DNS kullanıyorsa bazı listeler yanıt vermez. Elek bunu ekranda söyler.

## Güvenlik

- Müşterilerinize hiçbir şey göndermez, yalnızca size haber verir.
- Adresi listeden kendisi çıkarmaz, sizi listenin sayfasına götürür.
- Ayrıntılar: [Gizlilik](PRIVACY.md)

Sorular için: merhaba@domatesli.com

WISECP, sahibinin tescilli markasıdır. Elek bağımsız bir üründür, WISECP ile bağlantılı değildir.
