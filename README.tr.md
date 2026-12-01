# quai-dapp-boilerplate

[English](README.md) · **Türkçe**

Quai Network dApp'leri için küçük bir Next.js başlangıç şablonu: Pelagus cüzdanını bağla, `quais` ile küçük bir sözleşmeden puanını oku ya da puan al.

> **Durum:** Arşivlendi. 2024 tarihli başlangıç şablonu; kayıt için duruyor, artık geliştirilmiyor.

Mayıs 2024'te Quai dApp'lerine başlangıç noktası olsun diye hazırladım (paketin adı hâlâ `point-system`). Enjekte edilen sağlayıcılar arasında Pelagus cüzdanını arıyor, `quai_requestAccounts` ile hesap istiyor, adresi ve QUAI bakiyesini gösteriyor ve bir puan sözleşmesinin iki fonksiyonunu çağırıyor: `getPoints(address)` ve `claimPoints()`.

Sözleşmenin kaynak kodu bu repoda yok; `src/utils/contractInfo.js`'te yalnız adresi ve ABI'si var. Adres, Quai'nin ana ağı açılmadan (Ocak 2025) önceki bir 2024 testnet dağıtımına ait. Uygulama da `quais` 0.1 kullanıyor; SDK o zamandan beri yeni bir 1.0 serisine geçti. İkisinin de değişmesi gerekeceğini hesaba kat.

## Özellikler

- Sayfa açılınca ya da düğmeyle Pelagus bağlantısı; bağlantıyı kesmek yalnız yerel durumu temizler
- Hesap adresi ve QUAI bakiyesi
- `getPoints(address)` ile puan okuma, `claimPoints()` ile puan alma

## Kullanılan teknolojiler

- Next.js 14.2.3 (App Router), React 18
- quais 0.1.17
- Tailwind CSS 3.4

## Proje yapısı

```text
src/app/layout.js                 sayfayı WalletProvider ile sarar
src/app/page.js                   yan yana cüzdan ve puan panelleri
src/context/WalletContext.js      Pelagus bağlantısı; provider, signer ve sözleşme durumu
src/components/WalletControls.js  bağlan / bağlantıyı kes, adres, bakiye
src/components/PointControls.js   puanı göster ve al
src/utils/contractInfo.js         sözleşme adresi ve ABI
```

## Yerelde çalıştırma

```bash
yarn install
yarn dev
```

Pelagus eklentisi kurulu bir tarayıcıda http://localhost:3000 adresini aç. Kendi sözleşmeni kullanmak için `claimPoints()` ve `getPoints(address)` fonksiyonları olan bir sözleşme dağıt, adresini ve ABI'sini `src/utils/contractInfo.js`'e yaz.

> 2024'te Next.js 14 ve quais 0.1 için yazıldı; güncel sürümlerde çalışması için büyük ihtimalle güncelleme gerekir.

## İlgili projeler

- [todolist-dapp](https://github.com/furkancelik/todolist-dapp) — iki ay önce `quai` dalında bir todo dApp'ini Pelagus'a bağlamıştım
