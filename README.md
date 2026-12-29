# ödemehub Node.js SDK

ödemehub ödeme geçidini kendi uygulamanızdan kullanmak için hazırlanmış Node.js istemcisi. Kart çekmek, 3D ödeme başlatmak, sipariş, abonelik ve ödeme linki açmak, kart saklamak, iade ve iptal yapmak, taksit sormak, banka hareketlerini okumak, POS cihazına satış göndermek, iş ortağı olarak müşterilerinize çalışma alanı açıp yönetmek: hepsi burada.

İstemci her isteği gizli anahtarınızla imzalar, gelen her yanıtın imzasını doğrular. Siz imza, başlık ya da JSON ayrıntılarıyla uğraşmazsınız. Her uç nokta için bir metot vardır ve adı uç noktanın adıdır: `create-order` için `createOrder()`, `retrieve-saved-cards` için `retrieveSavedCards()`. TypeScript tipleri pakettedir; çalışma zamanı bağımlılığı yoktur.

Uç noktaların, alanların ve akışların ayrıntılı anlatımı geliştirici dokümantasyonundadır: [dev.odemehub.com](https://dev.odemehub.com/).

## Kurulum

Node.js 18 ve üzeri gerekir.

```bash
npm install @odemehub/node-sdk
```

## Yapılandırma

Üç bilgi gerekir. Hepsi paneldeki **Entegrasyon** sayfasındadır: Çalışma Alanı Kimliğiniz, API anahtarı ve gizli anahtar.

Entegrasyonu sandbox'ta (`https://sandbox.odemehub.com`) geliştirin; sandbox'ta hesap açın ve bilgileri oradaki panelden alın. Canlıya çıkarken `app.odemehub.com` üzerinde açtığınız hesabın bilgileriyle `baseUrl`'i `https://app.odemehub.com` yapın.

```ts
import { Client } from '@odemehub/node-sdk';

const client = new Client({
    baseUrl: 'https://sandbox.odemehub.com',
    team: '1000000001',                                  // Çalışma Alanı Kimliği
    apiKey: process.env.ODEMEHUB_API_KEY!,
    apiSecret: process.env.ODEMEHUB_API_SECRET!,
});
```

Gizli anahtar hiçbir zaman tel üzerinden gitmez; yalnızca imza üretmekte ve doğrulamakta kullanılır. Anahtarları kodun içine yazmayın, ortam değişkeninde tutun.

Geçit hiçbir yerde veritabanı numarası kullanmaz: ödeme hesabı, işlem, sipariş, abonelik, link, link ödemesi, kayıtlı kart, banka hesabı ve banka hareketi her zaman token'ıyla anılır.

İstek bir dakika içinde yanıt almazsa kesilir; süreyi `timeout` (milisaniye) ile değiştirebilirsiniz. İstekler Node'un kendi `fetch`'iyle gider; kendi `fetch`'inizi `fetch` seçeneğiyle verebilirsiniz.

Bütün metotlar `Promise` döner. İstekler düz nesnedir; isteğe bağlı bir alanı vermezseniz gövdeye hiç yazılmaz. İstemci alanları kendisi denetlemez; her alanı geçit denetler ve reddettiğini alan alan `ValidationError` ile söyler.

## İmza

Her istek üç başlıkla gider: `X-Api-Key`, `X-Timestamp` (Unix saniye) ve `X-Signature`. İmza, `"{timestamp}\n{METHOD}\n{path}\n{body}"` metni üzerinden gizli anahtarla alınan HMAC-SHA256'nın küçük harfli hex hâlidir. `path` adresin sorgu dizesiz yolu (`/api/1000000001/gateway/regular-payment`), `body` gönderilen JSON'ın kendisidir. Bütün uç noktalar POST'tur. Zaman damgası sunucu saatinden 5 dakikadan uzak olamaz. Geçit her yanıtı aynı yöntemle imzalar; istemci yanıtı isteğin metodu ve yoluyla, yanıtın kendi `X-Timestamp` değeriyle doğrular.

```ts
import { createHmac } from 'node:crypto';

createHmac('sha256', apiSecret)
    .update(`${timestamp}\n${method}\n${path}\n${body}`)
    .digest('hex');
```

Test vektörü: `secret_test` anahtarıyla, `1700000000` anında, `/api/1000000001/gateway/regular-payment` yoluna `POST` edilen `{"a":1}` gövdesinin imzası `4d6225c9dd46837418b40dd8140d76a24cd7520d81ff3b280bf98da8da6a8771`'dir. Aynı hesap `Signature` sınıfında da vardır (`signMessage()`, `verifyMessage()`).

## Karttan doğrudan çekim

Müşteriyi bankasına göndermeden çekim yapar. Başarılı yanıt, paranın alındığı anlamına gelir.

```ts
const customer = {
    reference: 'musteri-88',                 // sizdeki müşteri anahtarı; kart saklamak için gerekir
    billingAddress: {
        firstname: 'Ahmet',
        lastname: 'Yılmaz',
        email: 'ahmet@ornek.com',
        phone: '05551112233',
        address: 'Kızılırmak Mah. Dumlupınar Blv. No:3',
        district: 'Çankaya',
        province: 'Ankara',
        country: 'TR',
        // şirket adına alışverişte üçü birlikte: companyTitle, taxNumber, taxOffice
    },
};

const card = {
    holderName: 'AHMET YILMAZ',
    number: '5400 3600 0000 0003',           // boşluklu ya da boşluksuz
    expiryMonth: '12',
    expiryYear: '2030',
    securityCode: '000',
    shouldSave: true,                        // isteğe bağlı: başarılı ödemeden sonra kartı sakla
};

const payment = await client.regularPayment({
    reference: 'SIP-10231',           // sizdeki referans; en az bir rakam içermeli
    amount: '450.00',
    installmentNumber: 1,
    ip: req.ip,
    customer,
    card,
});

if (payment.result.successful) {
    payment.transaction.token;               // iade ve iptalde ödeme bununla adlandırılır
    payment.transaction.paymentStatus;       // paid
    payment.savedCard?.token;                // shouldSave gönderildiyse ve kart saklandıysa
}
```

Reddedilen ödeme de bir sonuçtur: `result.successful` false, `result.message` neden. Yalnızca geçit isteğin kendisini reddederse (hatalı alan, yetki, hız sınırı, bulunamayan kayıt) hata fırlatılır.

Ödeme yanıtı (`Response.Payment`) ödemeyi bütünüyle taşır: `transaction` altında `token`, `reference`, `status`, `paymentStatus`, `securityType`, `amount`, `baseAmount`, `currency`, `installmentNumber`, `isTest`, `createdAt`, ödeme bir siparişte, linkte ya da abonelikte alındıysa `orderToken` / `paymentLinkToken` / `subscriptionToken` (linkte alınan ödemede `paymentLinkToken` ile birlikte link ödemesinin `linkPaymentToken`'ı da dolu gelir); yanında ödemenin dondurduğu `customer` (`reference`, `billingAddress`), `conversion` ve kart saklandıysa `savedCard`.

Kayıtlı kartla ödemede `card` yerine `savedCardToken` verilir; ödeme kartın saklandığı hesaptan geçer, `paymentProviderToken` gönderilmez. Kart hangi müşteri referansıyla saklandıysa ödeme de aynı referansı taşımalıdır.

**Müşteriler.** `customer.reference` gönderdiğiniz ödeme başarılı olunca geçit müşteriyi o referansla çalışma alanınızın müşteri listesine yazar ya da günceller; başarısız ödeme müşteriye dokunmaz. Referans göndermezseniz ödeme yine alınır ama müşteri kaydedilmez ve kart saklanamaz. Saklanan kart müşteriye bağlanır; müşterinin son ödeme yaptığı kart varsayılan kartı olur.

**Varsayılan Ödeyen.** Ödeme ve kart saklama istekleri `Request.PaymentCustomer` alır; fatura adresinin kişi alanları zorunludur, gönderim adresi yoktur. Türkiye dışında (`country` `TR` değilse) `province` şehirdir, `district` eyalet / bölgedir ve verilmeyebilir; `postalCode` her ülkede isteğe bağlıdır. Panelde **Ödeme Ayarları → Varsayılan Ödeyen** açıksa `billingAddress`'i ve alanlarını eksik bırakabilirsiniz, ödemede `customer`'ı hiç göndermeyebilirsiniz; eksikler ödeme sağlayıcısına varsayılan ödeyenden gider, müşteri kaydına yalnızca gönderdikleriniz yazılır. Kart saklarken ve kayıtlı kartla öderken `customer.reference` yine zorunludur. SDK bu kuralı denetlemez; ayar kapalıyken eksik alanlar geçitten `ValidationError` döner.

Tutarlar nokta ayraçlı ve en çok iki ondalıklı metindir: `'100'`, `'100.1'`, `'100.10'`. İmzalanıp gönderildiği gibi kalır, yolda yuvarlanmaz. Para birimi (`'TRY'`, `'USD'`, `'EUR'`, `'GBP'`) boş bırakılırsa TRY'dir. Taksit yalnızca TRY'de 1'den büyük olabilir.

## 3D ödeme

Siz ödemeyi başlatırsınız, müşteri bankasına gider, banka müşteriyi sizin adresinize geri yollar.

```ts
const payment = await client.securePayment({
    reference: 'SIP-10232',
    amount: '450.00',
    installmentNumber: 1,
    ip: req.ip,
    callbackUrl: 'https://magazam.com/odeme/donus',
    customer,
    card,
});

if (payment.redirectUrl !== null) {
    res.redirect(payment.redirectUrl);                  // müşteriyi bankaya gönderin
}
```

Dönüş adresleri (`callbackUrl`, siparişte ve abonelikte `successUrl` / `cancelUrl`) canlıda https ile başlamalı ve internetten erişilebilir olmalıdır (localhost ve iç ağ adresleri reddedilir). Sandbox'ta http ya da https her adres kabul edilir; dönüş adresi olarak localhost kullanabilirsiniz.

Başarılı yanıt **ödeme alındı demek değildir**; müşterinin gideceği adres hazır demektir. Adres 15 dakika geçerlidir; süresinde açılmayan ödeme `expired` olur.

Banka işini bitirince müşterinin tarayıcısı `callbackUrl` adresinize şu alanları POST eder: `transaction_token`, `reference`, `successful` (`1`/`0`). Bu POST imzasızdır ve müşterinin tarayıcısından gelir; yalnızca ipucudur. Sonucu kendi imzalı bağlantınızdan sorun:

```ts
app.post('/odeme/donus', express.urlencoded({ extended: false }), async (req, res) => {
    const [payment] = (await client.retrievePayments({ token: req.body.transaction_token })).payments;

    if (payment?.isSuccessful()) {
        // siparişi ödendi olarak işaretleyin
    }
});
```

Başka bir çalışma alanının ya da var olmayan bir işlemin token'ını sorarsanız liste boş döner.

## Sipariş

Kart sizde sorulmaz. Siparişi açarsınız, geçit kendi ödeme sayfasının adresini döner, müşteri orada öder. Tutar gönderilmez: geçit kalemleri ve ödeyenin panelinizdeki listeden seçtiği gönderim yöntemini toplar. Birim tutarlar KDV dahildir.

```ts
const created = await client.createOrder({
    reference: 'SIP-10233',
    successUrl: 'https://magazam.com/odeme/donus',
    items: [
        { name: 'Kulaklık', unitAmount: '1200.00', quantity: 1, taxRate: '20', reference: 'SKU-1', saveAsProduct: true },
    ],
    customer: {                               // bilinen kadarı; kalanı sayfada sorulur. Hiç verilmeyebilir.
        reference: 'musteri-88',
        billingAddress: { firstname: 'Ahmet', email: 'ahmet@ornek.com' },
    },
    requiresShipping: true,                   // ödeyen adresini ve gönderim yöntemini sayfada seçer
    cancelUrl: 'https://magazam.com/sepet',
    emailsCustomer: true,                     // ödeme tamamlanınca fatura adresindeki e-postaya bilgilendirme gider; varsayılan false
    maxInstallments: { individual: 6, commercial: 1 }, // bireysel kartta en çok 6 taksit, ticari kartta tek çekim
});

res.redirect(created.order.checkoutUrl!);     // müşteriyi buraya gönderin
created.order.amount;                         // geçidin hesapladığı toplam
```

Bir istekte en az 1, en çok 100 kalem gönderilir (sipariş, abonelik ve linkte aynı). `saveAsProduct: true` olan kalem referansıyla ürün listenize yazılır (referans zorunlu). Gönderim yöntemleri istekte gönderilmez: panelinizdeki **Gönderim Yöntemleri** listesinden ödeyenin adresine uyanlar sunulur.

**Müşteri kilidi.** `locksCustomer: true` gönderilirse ödeme sayfası müşteri bilgisi sormaz; gönderdiğiniz müşteriyi değiştirilemez şekilde gösterir ve ödemeyi onunla alır. Bu durumda fatura adresi eksiksiz olmalıdır; `requiresShipping: true` ise gönderim adresi de (gönderilmezse fatura adresi kullanılır). Eksik alan varsa geçit 422 ile reddeder.

Referans tekil değildir: `createOrder()` her çağrıda yeni bir sipariş ve yeni bir token açar, aynı referans daha önce gönderilmiş olsa da. Var olan sipariş yeniden yazılmaz, tekrarlanan referans reddedilmez. Her yanıttaki `order.token`'ı saklayın; siparişi bundan sonra o adlandırır (`retrieveOrders({ token })`, `updateOrder({ token })`). Referansla sorgu o referanstaki bütün siparişleri getirir.

**Taksit sınırı.** `maxInstallments` ödeme sayfasında sunulacak en yüksek taksit sayısını bireysel (`individual`) ve ticari (`commercial`) kart için ayrı ayrı sınırlar: her biri 1–12, `1` yalnızca tek çekim, `null` (ya da verilmezse) o kart tipinde sınır yok. Sipariş, abonelik ve ödeme linkinde (`create*` / `update*`) aynı şekilde gönderilir. Güncellemede gönderilen sınır öncekinin yerini alır, gönderilmezse değişmez; `{ individual: null, commercial: null }` sınırı kaldırır. Yanıttaki `maxInstallments` (`Response.MaxInstallments`; `Order`, `Subscription`, `PaymentLink`) sınır yoksa `null`'dır.

Sipariş (`Response.Order`): `token`, `reference`, `description`, `paymentProviderToken`, `status` (`open` / `paid`), `requiresShipping`, `locksCustomer`, `emailsCustomer`, `maxInstallments`, `items[]`, `shippingMethod` (seçilen), `subtotal`, `shippingAmount`, `taxAmount`, `amount`, `discount`, `currency`, `isTest`, `createdAt`, `checkoutUrl` (ödenebilirken dolu), `transaction` (ödeyen işlem, açıkken `null`) ve `customer` (`reference`, `billingAddress`, `shippingAddress`).

**Kupon.** API'de kupon alanı yoktur; ödeyen kodu ödeme sayfasında girer. Kupon kullanılan siparişte `discount` (`code`, `amount`) dolu gelir, kullanılmayanda `null`. Siparişin `subtotal`, `taxAmount` ve `amount` değerleri indirim düşülmüş hâlidir; kupon gönderim ücretinden düşülmez.

Ödendiğinde müşteri `successUrl` adresinize 3D dönüşüyle aynı alanlarla POST edilir; `retrieveOrders()` kesin sonucu verir.

```ts
const [order] = (await client.retrieveOrders({ token })).orders;

order.isPaid();
order.transaction?.token;                     // iade / iptal / retrievePayments için
order.customer?.reference;                    // referanssız açılan siparişte null

// Açık siparişte yalnızca gönderilen alanlar değişir; kalemler gönderilirse tamamı yenilenir.
// null gönderilen alan boşaltılır.
await client.updateOrder({ token, description: 'Hediye paketi', cancelUrl: null });
```

Ödenmiş sipariş değiştirilemez.

## Ödeme linki

Herkesin tekrar tekrar ödeyebildiği bir sayfa. Müşteri bilgisi gönderilmez; ödeyen sayfada kendisi yazar.

```ts
const created = await client.createPaymentLink({
    items: [{ name: 'Bağış', unitAmount: '100.00', quantity: 1, taxRate: '0' }],
    currency: 'TRY',
    reference: 'LNK-1',                       // boş: geçit LINK{n} üretir
    expiresAt: '2026-12-31',                  // çalışma alanının saat dilimine göre gün
    emailsCustomer: true,                     // ödeme tamamlanınca ödeyene, sayfada verdiği adrese e-posta gider; varsayılan false
});

created.paymentLink.token;                    // linki bundan sonra bu adlandırır; saklayın
created.paymentLink.checkoutUrl;              // linkin kendisi; ödenemezken (kapalı, süresi geçmiş) null
created.paymentLink.expiresAt;                // verilen günün sonu, ISO 8601 UTC
created.paymentLink.isTest;                   // ödemeleri şu an test ortamında mı alınıyor

const [detail] = (await client.retrievePaymentLinks({ token: created.paymentLink.token })).paymentLinks;
detail.transactions;                          // son 50 deneme, yeniden eskiye
detail.transactionsCount;                     // linkteki denemelerin tamamının sayısı
detail.successful();                          // listelenenlerden başarılı olanlar

await client.updatePaymentLink({ token: created.paymentLink.token, isActive: false });
```

`createPaymentLink()` her çağrıda yeni bir link ve yeni bir token açar, aynı referans daha önce gönderilmiş olsa da; var olan link yeniden yazılmaz. Linki değiştirmek için yanıttaki token'la `updatePaymentLink()` çağırın.

**Tutar tipi.** `amountType` ödeyenin ne ödediğini belirler (`AmountType`):

| Değer | Ödeyen ne öder |
| --- | --- |
| `fixed` (varsayılan) | Sizin yazdığınız kalemleri (`items` zorunlu) |
| `custom` | Kendi yazdığı tutarı |
| `predefined` | `predefinedAmounts` içinden seçtiği tutarı |
| `predefined_and_custom` | Hazır tutarlardan birini ya da kendi yazdığını |

Seçimli tiplerde `items` gönderilmez (gönderilirse yok sayılır); ödeme `itemName` adlı tek kalem olarak alınır ve `itemName` zorunludur. `predefinedAmounts` en çok 10 tutardır ve hazır tutarlı tiplerde zorunludur. `taxRate` ödeyenin seçtiği tutarın KDV oranıdır; `taxMode` (`TaxMode`) oranın tutarın içinde mi (`inclusive`, varsayılan: 100 ödenir, 83,33 + 16,67 KDV) üstüne mi (`exclusive`: 100 yazılır, 120 çekilir) olduğunu söyler.

**Para birimi seçimi.** `currencyType: 'selectable'` (`CurrencyType`) ile ödeyen para birimini sayfada seçer; seçebileceği diğer para birimlerini `currencies` ile verirsiniz (zorunlu). `currency` her zaman listeye girer ve sayfanın ilk para birimidir. Varsayılan `fixed`'de link yalnız `currency` ile ödenir.

```ts
const donation = await client.createPaymentLink({
    amountType: 'predefined_and_custom',
    itemName: 'Bağış',
    predefinedAmounts: ['50.00', '100.00', '250.00'],
    taxRate: '0',
    currency: 'TRY',
    currencyType: 'selectable',
    currencies: ['USD', 'EUR'],
});

donation.paymentLink.amount;                  // seçimli tipte null; subtotal ve taxAmount da null
donation.paymentLink.currencies;              // ['TRY', 'USD', 'EUR']
```

Güncellemede `null` gönderilen alan boşaltılır; `itemName`, `predefinedAmounts`, `taxRate` ve `currencies` de böyle boşaltılabilir. `reference: null` linke yeni bir `LINK{n}` referansı verir, `taxMode: null` `inclusive`'e döndürür; verilmeyen alan gövdeye yazılmaz ve değişmez. Yalnızca token'la (değiştirilecek alan olmadan) çağrılan `updatePaymentLink()` `ValidationError` döner. Tipin kullanmadığı alanları geçit kaydederken bırakır. Seçimli tipten `fixed`'e dönen (ya da `fixed`'de kalıp kalemi olmayan) link kalemlerini göndermek zorundadır.

Link (`Response.PaymentLink`): `token`, `reference`, `description`, `paymentProviderToken`, `amountType`, `itemName`, `predefinedAmounts`, `taxRate`, `taxMode`, `items[]`, `subtotal`, `taxAmount`, `amount` (son üçü seçimli tipte `null`), `currency`, `currencyType`, `currencies` (`fixed`'de `null`), `emailsCustomer`, `maxInstallments`, `isActive`, `isTest`, `expiresAt`, `checkoutUrl`, `createdAt`; sorguda ayrıca `transactions` ve `transactionsCount`.

**Link ödemeleri.** Linkte yapılan her ödeme bir link ödemesidir (`LinkPayment`): ödeyen ödemeye başlayınca `LINKPAY{n}` referansıyla açılır, ödeme geçince `paid` olur. Link ödemesini ödeyen açar, siz yalnız sorarsınız:

```ts
const [linkPayment] = (await client.retrieveLinkPayments({ reference: 'LINKPAY1' })).linkPayments;

linkPayment.status;                           // open | paid
linkPayment.isPaid();
linkPayment.paymentLink;                      // { token, reference }
linkPayment.items;                            // ödendiği andaki kalemler
linkPayment.amount;                           // ödenen tutar, kupon düşülmüş
linkPayment.discount;                         // { code, amount } ya da null
linkPayment.customer?.billingAddress;         // ödeyenin sayfada yazdığı fatura adresi
linkPayment.transaction?.token;               // ödeyen işlem; iade / iptal / retrievePayments için
```

Link ödemesi (`Response.LinkPayment`): `token`, `reference`, `paymentLink` (`token`, `reference`), `paymentProviderToken`, `status`, `items[]`, `subtotal`, `taxAmount`, `amount`, `discount`, `currency`, `customer` (`billingAddress`; ödeyen yazmadıysa `null`), `isTest`, `createdAt`, `transaction` (`token`, `reference`, `paymentStatus`; açıkken `null`).

Panelden açtığınız linkler de aynı uçlarla bulunur. Linkle ödeyen kişi müşteri listenize yazılmaz ve kartı saklanmaz. Süresi geçmiş link yeni bir `expiresAt` verilince yeniden ödeme alır; yeni tarih olmadan `isActive: true` reddedilir.

## Abonelik

İlk yenileme ödeme sayfasında ödenir ve kart orada müşteriye saklanır; sonrakiler müşterinin varsayılan kartından çekilir. Müşteri referansı zorunludur. Ödeme hesabı kart saklamalı ve 3D ödeme almalıdır.

```ts
const created = await client.createSubscription({
    reference: 'ABO-1',
    period: 'monthly',                        // daily | weekly | monthly | annually
    successUrl: 'https://magazam.com/abonelik/donus',
    items: [{ name: 'Premium', unitAmount: '99.90', quantity: 1, taxRate: '20' }],
    customer: { reference: 'musteri-88' },
    renewalLimit: 12,                         // boş: iptale kadar
    emailsCustomer: true,                     // her durum değişiminde fatura adresindeki e-postaya bilgilendirme gider
});

res.redirect(created.subscription.checkoutUrl!);

const [subscription] = (await client.retrieveSubscriptions({ token })).subscriptions;
subscription.status;                          // pending | active | past_due | cancelled | completed
subscription.renewal.paidAt;                  // içinde bulunulan yenileme
subscription.nextPaymentAt;
subscription.renewalsPaid;
subscription.customer?.reference;

// Dönem, kalemler, ödeme sayısı değişir; iptal de buradan:
await client.updateSubscription({ token, status: 'cancelled' });
```

`createSubscription()` de her çağrıda yeni bir abonelik ve yeni bir token açar, aynı referans daha önce gönderilmiş olsa da; var olan abonelik yeniden yazılmaz. Yanıttaki `subscription.token`'ı saklayın.

Ödeyen ilk ödemede ödeme sayfasında kupon kullandıysa `subscription.discount` (`code`, `amount`) dolu gelir, kullanmadıysa `null`; kupon yalnız ilk ödemede geçerlidir. Aboneliğin kendi `subtotal`, `taxAmount` ve `amount` değerleri indirimsizdir; ilk ödemede çekilen indirimli tutar `renewal.amount`'tadır.

İptalde para iade edilmez; ödenmiş dönem sonuna kadar sürer, sonra abonelik biter. Ödenmiş dönem yoksa hemen `cancelled` olur.

`locksCustomer` siparişteki gibi çalışır; yanıt da siparişteki gibi `requiresShipping`, `locksCustomer` ve `emailsCustomer` taşır. `emailsCustomer` açıkken dönem ödemesi alınamazsa ödeme sayfasının bağlantısı doğrudan müşteriye gider, size ayrıca e-posta gelmez.

İlk ödemeden sonra yalnızca iptal (`status`), ödeme sayısı (`renewalLimit`), dönem (`period`) ve aynı kalemlerin birim fiyatı değişebilir; müşteri dahil başka bir alan gönderilirse geçit `ValidationError` ile reddeder. `renewalLimit` şimdiye kadar ödenen yenileme sayısının altına inemez; `renewalLimit: null` aboneliği iptale kadar sürdürür.

## Kayıtlı kartlar

Kart ödeme sırasında (`shouldSave: true`) ya da ödemesiz saklanır; ikisinde de `customer.reference` zorunludur. Kart o müşteriye bağlanır ve müşteri referansıyla bulunur; kart yanıtlarındaki `customer` yalnızca `reference` taşır. Ödemesiz saklamada müşteri, sağlayıcı kartı kabul edince gönderdiğiniz bilgilerle listenize yazılır.

```ts
const saved = await client.createSavedCard({ customer, card });   // customer.reference zorunlu; fatura adresi tam olmalı (Varsayılan Ödeyen açıksa eksik olabilir)
saved.savedCard?.token;                       // sağlayıcı saklamadıysa null, nedeni result.message

const cards = await client.retrieveSavedCards({ customerReference: 'musteri-88' });
cards.savedCards;                             // varsayılan kart önce
cards.default();                              // varsayılan kart ya da null

const [one] = (await client.retrieveSavedCards({ token: cardToken })).savedCards;

await client.updateSavedCard({ token: cardToken });   // varsayılan yap
await client.deleteSavedCard({ token: cardToken });
```

Kart saklamada güvenlik kodu, gerçek kart deposu olmayan sağlayıcılarda gerekir (kart küçük bir tutarla doğrulanıp hemen iade edilir); kart deposu olanlarda gönderilmeyebilir. Güvenlik kodu hiçbir yerde saklanmaz.

Kartı başka bir kartı varsayılan yaparak varsayılanlıktan çıkarırsınız. Silme önce sağlayıcıda yapılır; sağlayıcı bırakmazsa kart kalır ve `result.message` nedenini söyler.

## Banka hareketleri

Banka hesaplarınızı ekler, hesaplara giren ve çıkan parayı okursunuz. Uçlar **Banka Hareketleri** modülünü ister; modül kapalıysa `ForbiddenError` döner. Hesap yalnızca geçidin verdiği `token`'la anılır; sizdeki referans yoktur. Kimlik bilgileri hiçbir yanıtta dönmez.

```ts
const { banks } = await client.retrieveBanks();
banks[0].id;                                  // enpara
banks[0].fields;                              // [{ key: 'client_id', required: true, label: 'Client ID' }, ...]

const created = await client.createBankAccount({
    provider: 'enpara',                       // retrieveBanks() yanıtındaki id
    name: 'Ana hesap',
    iban: 'TR12 0001 2345 6789 0123 4567 89', // boşluklu ya da boşluksuz
    settings: {                               // bankanın istediği bütün alanlar, fields'taki key'lerle
        client_id: '...',
        client_secret: '...',
        access_token: '...',
        refresh_token: '...',
    },
});
created.bankAccount?.token;                   // banka reddettiyse null, nedeni result.message

const accounts = await client.retrieveBankAccounts();                        // bütün hesaplar, eskiden yeniye
const [one] = (await client.retrieveBankAccounts({ tokens: [accountToken] })).bankAccounts;
one.syncedAt;                                 // bankadan son okunduğu an; henüz okunmadıysa null
one.lastError;                                // son okuma neden olmadı, bankanın sözüyle; olduysa null

await client.updateBankAccount({ token: accountToken, name: 'Maaş hesabı' });
await client.updateBankAccount({ token: accountToken, settings: { access_token: '...', refresh_token: '...' } });
await client.deleteBankAccount({ token: accountToken });
```

Hesap eklenirken geçit önce bankaya bağlanmayı dener. Banka reddederse hata fırlatılmaz: `result.successful` false, `result.message` bankanın mesajı, `bankAccount` `null` döner; hesap eklenmez. IBAN boşlukları silinip büyük harfe çevrilerek saklanır; `TR` ve 24 rakam olmalıdır ve aynı IBAN çalışma alanına bir kez eklenir. Güncellemede yalnızca gönderilen alanlar değişir; ne `name` ne `settings` gönderilirse geçit `ValidationError` döner. `settings` gönderilirse yeni bilgiler önce bankada denenir, banka reddederse hiçbir şey değişmez. Banka ve IBAN değişmez. Silme hesabı, ondan okunan bütün hareketleri ve (başka hesap kullanmıyorsa) kimlik bilgilerini siler.

```ts
const movements = await client.retrieveBankTransactions({
    bankAccountTokens: [accountToken],        // 1–50 hesap
    createdFrom: '2026-10-20',                // en çok 7 gün; ikisi de verilmezse son 7 gün
    createdTo: '2026-10-26',
    page: 1,                                  // varsayılan 1
    perPage: 100,                             // 1–250; verilmezse page varken 50, ikisi de yokken 250
});

for (const movement of movements.bankTransactions) {
    movement.bookedAt;                        // bankanın kaydettiği an, ISO 8601 UTC
    movement.amount;                          // işaretli: '22164.96' giren, '-40.00' çıkan
    movement.currency;                        // TRY, USD, EUR, GBP
    movement.balanceAfter;
    movement.description;                     // bankanın açıklaması
    movement.senderDescription;               // gönderenin yazdığı açıklama
    movement.counterpartyIban;
    movement.bankAccountToken;                // birden çok hesap sorulduysa hangisinden
}

movements.pagination;                         // { page, perPage, total, lastPage }
movements.pagination.hasMorePages();

await client.retrieveBankTransactions({ token: movementToken });   // tek hareket
```

Hareketler bankadan değil, geçidin sakladığı kayıttan okunur. Geçit her hesabı saatte bir (ve paneldeki **Şimdi Güncelle** ile) bankadan çeker; veri en çok bir saat geride olabilir. Hesap eklenince son 7 günün hareketleri çekilir. Tarihler çalışma alanının saat dilimindedir ve bankanın tarihine (`bookedAt`) bakar; liste eskiden yeniye, birden çok hesap verilirse hareketler bankanın tarihine göre iç içe sıralanır. Başka bir çalışma alanının ya da var olmayan bir hesabın token'ı hiçbir şey bulmaz (404 değil, boş liste). Yeni hareketi `bank_transaction.received` ve `bank_transaction.sent` [webhook'ları](#webhook) haber verir; bildirimdeki token `retrieveBankTransactions({ token })` ile sorulur (hesap ve gün verilmez).

Banka hesabı (`Response.BankAccount`): `token`, `provider`, `name`, `iban`, `syncedAt`, `lastError`, `createdAt`. Hareket (`Response.BankTransaction`): `token`, `bankAccountToken`, `bookedAt`, `valueDate` (`YYYY-MM-DD` ya da `null`), `amount`, `currency`, `balanceAfter`, `description`, `senderDescription`, `counterpartyIban`, `counterpartyTaxNumber`.

## POS satışları

Satışı çalışma alanınızın POS cihazına gönderirsiniz; cihaz ödemeyi alır ve fişi keser. Uçlar **Fiziksel POS** modülünü ister; modül kapalıysa `ForbiddenError` döner. POS cihazları yalnız panelde (**POS Cihazları**) eklenir; cihaz için uç yoktur.

```ts
const sent = await client.createPOSSale({
    reference: 'SAT-1001',                    // en çok 64 karakter: harf, rakam, . _ -
    paymentType: 'card',                      // cash, card ya da split
    items: [                                  // 1–100 kalem
        { name: 'Çay', quantity: 2, unitAmount: '50.00', taxRate: 20, discountAmount: '10.00' },
        { name: 'Simit', quantity: 1, unitAmount: '15.00', taxRate: 1 },
    ],
    posDeviceToken: deviceToken,              // verilmezse varsayılan cihaz
});
sent.posSale.token;                           // saklayın
sent.posSale.status;                          // çoğunlukla 'pending'

// Parçalı ödeme: en çok bir nakit, 1–5 kart; parçaların toplamı satışın toplamı
await client.createPOSSale({
    reference: 'SAT-1002',
    paymentType: 'split',
    payments: [
        { type: 'cash', amount: '250.00' },
        { type: 'card', amount: '750.00' },
    ],
    items: [{ name: 'Ceket', quantity: 1, unitAmount: '1000.00', taxRate: 20 }],
});

const [posSale] = (await client.retrievePOSSales({ token: sent.posSale.token })).posSales;
posSale.status;                               // pending, processing, printed, completed, unprinted, failed, abandoned, refunded
posSale.receiptNo;                            // fiş numarası; basılana kadar null
posSale.errorCode;                            // ör. ERR_NO_PAPER
posSale.payments;                             // [{ type, amount, authorizationCode, scheme, lastFourDigit, paidAt, cancelledAt }]

await client.retrievePOSSales({ reference: 'SAT-1001' });
await client.retrievePOSSales({ createdFrom: '2026-12-01', createdTo: '2026-12-03', page: 1, perPage: 100 });

const abandoned = await client.abandonPOSSale({ token: sent.posSale.token });
cancelled.result.successful;                  // cihaz reddettiyse false, nedeni result.message
abandoned.posSale.status;                     // parçalı satışta 'failed' kaldıkça yeniden çağırın; bitince 'abandoned'
```

`amount` gönderilmez: satışın tutarı kalemlerin toplamıdır (`quantity × unitAmount − discountAmount`). `unitAmount` KDV dahildir; `taxRate` zorunludur ve 0, 1, 10 ya da 20 olur; `discountAmount` kalemin tamamından düşülen indirimdir ve kalem tutarından az olmalıdır. Ad 255 karaktere kadar gönderilir, fişe ilk 40 karakteri basılır. Yalnız Türk lirası (`currency: 'TRY'`) kabul edilir. `payments` yalnız `split`'te gönderilir, diğerlerinde dikkate alınmaz. Gönderilmeyen isteğe bağlı alan gövdeye yazılmaz.

Yanıt hemen döner; satış kuyruğa alınır ve cihaz kartı bir dakikaya kadar bekler. Sonucu `retrievePOSSales()` ya da `pos_sale.*` webhook'ları söyler. Durumlar: `pending` kuyrukta, `processing` cihazda, `printed` fiş basıldı ama Shopify siparişi henüz ödendi işaretlenmedi (yalnız Shopify POS), `completed` tamam, `unprinted` para alındı ama fiş basılmadı (aynı referansı yeniden gönderince basılır), `failed` hiçbir şey alınmadı ya da yarıda kaldı (yeniden gönderin ya da vazgeçin), `abandoned` satıştan vazgeçildi, `refunded` tamamlandıktan sonra iade edildi.

**Aynı referans iki kez çekmez.** Aynı `reference` yeniden gönderilirse: satış sürüyor ya da tamamlandıysa aynı satış olduğu gibi döner; cihazda yarıda kaldıysa (kâğıt bitti, parçalı satışın sıradaki kartı, `printed` ya da `unprinted`) aynı cihazda kaldığı yerden sürer ve gövde öncekiyle aynı olmalıdır (değilse `ValidationError`); geride hiçbir şey bırakmadan başarısız olduysa ya da satıştan vazgeçildiyse aynı kayıt üzerinde yeni gövde ve cihazla baştan başlar. Cihazda yarım belge bırakan satışta `ValidationError` döner; önce `abandonPOSSale()` çağırın. Çalışma alanında cihaz yoksa, cihaz başka bir satışı bekliyorsa (`pos_sale.pos_device_token`) ya da parçalar toplamı tutmuyorsa da `ValidationError` döner.

`abandonPOSSale()` yalnız API'den gönderilmiş ve `failed` durumundaki satıştan vazgeçer; Shopify POS satışından Shopify POS'ta vazgeçilir. Başka bir çalışma alanının satışı `NotFoundError` verir. Cihaz adımı reddederse hata fırlatılmaz: `result.successful` false, `result.message` nedenini söyler ve satış değişmez.

`retrievePOSSales()` diğer `retrieve-*` uçları gibi `token`, `reference` ya da `createdFrom` / `createdTo` ile sorulur, sayfalıdır ve eskiden yeniye döner (bkz. [Sorgulama](#sorgulama)). Shopify POS'ta cihazlarınızda kesilen satışlar da listelenir; onlarda `reference` `null`, `shopifyOrder` doludur.

POS satışı (`Response.POSSale`): `token`, `reference`, `shopifyOrder` (`id`, `name` ya da `null`), `status`, `amount`, `currency`, `paymentType`, `payments` (`Response.POSSalePayment`: `type`, `amount`, `authorizationCode`, `scheme`, `lastFourDigit`, `paidAt`, `cancelledAt`), `items` (`Response.POSSaleItem`: `name`, `quantity`, `unitAmount`, `taxRate`, `discountAmount`), `posDevice` (`Response.POSSaleDevice`: `token`, `name`), `receiptNo`, `authorizationCode`, `scheme` (ödenen kartın şeması), `lastFourDigit` (son dört hanesi), `errorCode`, `errorMessage`, `isTest`, `completedAt`, `createdAt`. `createPOSSale()` ve `abandonPOSSale()` `Response.POSSaleDetails` (`result`, `posSale`), `retrievePOSSales()` `Response.POSSaleList` (`result`, `createdFrom`, `createdTo`, `pagination`, `posSales`) döner.

## İade ve iptal

```ts
// Gün sonu almamış ödemenin tamamını geri alır
const cancel = await client.cancelPayment({ token: transactionToken });

// Tutar verilirse kısmi, verilmezse kalanın tamamı iade edilir.
// Kur çevirisiyle çekilen ödemede tutar çekilen para birimindedir.
const refund = await client.refundPayment({ token: transactionToken, amount: '50.00' });
refund.refund?.amount;                        // gerçekten geri giden tutar
refund.transaction.paymentStatus;             // partially_refunded
```

## Kart sorgusu ve taksitler

Kartın ilk 6–8 hanesiyle bankası, tipi ve tutara göre taksit seçenekleri. Hiçbir şey çekilmez.

```ts
const bin = await client.retrieveBin({ bin: '54003600', amount: '450.00' });

if (bin.result.successful) {
    bin.issuerName;     // Garanti Bankası
    bin.program;        // Bonus
    bin.scheme;         // mastercard
    bin.type;           // credit
    bin.isCommercial;

    for (const installment of bin.installments) {
        console.log(`${installment.number} x ${installment.amount} = ${installment.total}`);
    }
}
```

Sorgu başarısız dönebilir: kart tanınmıyor olabilir ya da hesabınızın sağlayıcısı taksit vermiyor olabilir. İki durumda da satışı durdurmayın, tek çekimle devam edin. TRY dışındaki para birimlerinde taksit listesi boş döner.

Taksitli satışta `retrieveBin` size o taksidin toplamını verir; onu `amount`, sattığınız tutarı `baseAmount` olarak gönderin:

```ts
await client.regularPayment({
    reference: 'SIP-10234',
    amount: '473.60',        // 3 taksitin toplamı
    baseAmount: '450.00',    // satılan tutar
    installmentNumber: 3,
    // ...
});
```

## Ödeme hangi hesaptan geçer

`paymentProviderToken` verirseniz ödeme o hesaptan geçer; sipariş, abonelik ve linkte de aynı alan vardır. Vermezseniz hesabı çalışma alanınız seçer: panelde **Ödeme Ayarları → Gate (Yönlendirme)** altındaki kurallar sırayla denenir ve ödemenin karşıladığı ilk kural hesabı belirler. Hiçbir kural tutmazsa ödeme varsayılan hesaptan geçer. Kayıtlı kartla ödeme her zaman kartın saklandığı hesaptan geçer. Taksitleri `retrieveBin()` ile gösteriyorsanız orada da hesap vermeyin: taksitler ödemenin gideceği hesaptan gelir.

## Kur çevirisi

Panelde **Ödeme Ayarları → Kur Çevirici** altında bir kural tanımladıysanız, o para biriminde gelen ödeme karttan kuralın para biriminde çekilir. İsteğinizde hiçbir şey değişmez; yanıttaki `conversion` karttan ne çekildiğini söyler (`amount`, `currency`, `rate`). Çevrilmeyen ödemede `conversion` `null` gelir. İade tutarını çekilen para biriminde gönderin.

## Sorgulama

Her kaynak tek bir `retrieve-*` ucuyla sorulur ve yanıt her zaman bir listedir (eskiden yeniye); eşleşen yoksa boş liste döner. Kayıt üç yoldan biriyle adlandırılır: `token`, sizdeki `reference` ya da açıldığı günler (`createdFrom` / `createdTo`). Aralık en çok 7 gündür ve çalışma alanının saat dilimindedir; hiçbiri verilmezse son 7 gün. Banka hesapları ve hareketleri bu kalıba uymaz: `retrieveBankAccounts()` token listesiyle (ya da boş) sorulur, `retrieveBankTransactions()` hareketin kendi token'ıyla ya da hesap token'larıyla, günlerle ve her zaman sayfa sayfa (bkz. [Banka hareketleri](#banka-hareketleri)).

```ts
// Yanıtı alınamayan bir ödemenin akıbeti: referanstaki bütün denemeler
await client.retrievePayments({ reference: 'SIP-10231' });

// Belli günlerdeki bütün denemeler, reddedilenler dahil, durumu ve tutarıyla
const list = await client.retrievePayments({ createdFrom: '2026-09-26', createdTo: '2026-10-02' });

for (const transaction of list.payments) {
    transaction.status;                       // started, redirected_to_secure_page, returned_from_secure_page, timeout, failed, expired, successful
    transaction.paymentStatus;                // unpaid, paid, cancelled, refunded, partially_refunded
    transaction.errorMessage;
    transaction.orderToken ?? transaction.paymentLinkToken ?? transaction.subscriptionToken;
    transaction.linkPaymentToken;             // linkte alınan denemede link ödemesi
}

list.successful();                            // geçen denemeler

await client.retrieveOrders({ reference: 'SIP-10233' });
await client.retrieveOrders();                                 // son 7 gün
await client.retrieveSubscriptions({ reference: 'ABO-1' });
await client.retrievePaymentLinks({ createdFrom: '2026-09-26', createdTo: '2026-10-02' });
await client.retrieveLinkPayments({ reference: 'LINKPAY1' });   // link ödemesinin referansı geçidin verdiği LINKPAY{n}
await client.retrieveSavedCards({ customerReference: 'musteri-88' });
```

**Sayfa sayfa sorgu.** Bütün sorgular sayfalıdır ve yanıtta her zaman `pagination` (`page`, `perPage`, `total`, `lastPage`) gelir. Yedi sorgu metodu (`retrievePayments`, `retrieveOrders`, `retrieveSubscriptions`, `retrievePaymentLinks`, `retrieveLinkPayments`, `retrieveSavedCards`, `retrievePOSSales`) filtrelerin yanında isteğe bağlı `page` (1'den başlar) ve `perPage` (1–250) alır. `page` verilip `perPage` verilmezse sayfa 50 kayıttır; ikisi de verilmezse ilk sayfa 250 kayıtla gelir. Yoğun bir çalışma alanında 7 günde binlerce kayıt olabilir: `pagination.total` 250'yi aşıyorsa listenin yalnız başını almışsınızdır, sayfa sayfa dolaşın. Sıralama değişmez.

```ts
let page = 1;
let list;

do {
    list = await client.retrievePayments({ createdFrom: '2026-09-26', createdTo: '2026-10-02', page, perPage: 100 });

    for (const transaction of list.payments) {
        // ...
    }

    page++;
} while (list.pagination?.hasMorePages());
```

Referans tekil olmadığından `reference` ile sorgu birden çok kayıt dönebilir; tek bir kaydı `token` ile sorun. Linkte alınan bir denemenin `reference`'ı link ödemesinin `LINKPAY{n}` referansıdır; linkin kendi referansıyla `retrievePayments` denemeleri getirmez, linkin denemeleri `retrievePaymentLinks` yanıtındaki `transactions`'ta ya da `retrieveLinkPayments` ile bulunur.

## Webhook

Sipariş ödendiğinde, link ödemesi alındığında, abonelik durum değiştirdiğinde, API ödemesi bittiğinde, bir ödeme iade ya da iptal edildiğinde, POS satışı tamamlandığında, başarısız olduğunda ya da satıştan vazgeçildiğinde ve banka hesabına para girdiğinde ya da hesaptan çıktığında geçit imzalı JSON POST eder. Adresler kodda verilmez; panelde **Ödeme Ayarları → Webhook** sayfasında tanımlanır. Bir adres birden çok olayı dinleyebilir; **Tüm olaylar** seçilirse her olay o adrese gelir. Aynı olay birden çok adreste seçilirse bildirim her adrese ayrı gider.

| Kaynak | Olaylar |
| --- | --- |
| Sipariş | `order.paid`, `order.payment_refunded`, `order.payment_cancelled` |
| Ödeme linki | `payment_link.paid`, `payment_link.payment_refunded`, `payment_link.payment_cancelled` |
| Abonelik | `subscription.active`, `subscription.past_due`, `subscription.cancelled`, `subscription.ended`, `subscription.completed`, `subscription.payment_refunded`, `subscription.payment_cancelled` |
| API ödemesi | `transaction.successful`, `transaction.failed`, `transaction.expired`, `transaction.payment_refunded`, `transaction.payment_cancelled` |
| POS satışı | `pos_sale.completed`, `pos_sale.failed`, `pos_sale.abandoned` |
| Banka hareketi | `bank_transaction.received` (gelen para), `bank_transaction.sent` (giden para) |

Sipariş, link ya da abonelikte alınan ödeme için `transaction.*` gelmez; o kaynağın kendi olayı gelir. `pos_sale.*` olayları **Fiziksel POS** modülüyle gelir; hem API'den gönderilen hem Shopify POS satışları için gönderilir. Yeniden gönderilip yine başarısız olan satış `pos_sale.failed`'ı yeniden gönderir; `pending`, `processing`, `printed` ve `unprinted` için bildirim gelmez. Gövdede `transaction` yoktur, yalnız satışın token'ı (`posSaleToken`) gelir.

`bank_transaction.*` olayları **Banka Hareketleri** modülünü ister. Geçit hareketi bankadan okuduğunda gelir; her hesap saatte bir okunur. Hesap eklenirken okunan son 7 günün hareketleri için gelmez. Gövde yalnızca hareketin token'ını (`bankTransactionToken`) taşır; tutarı ve karşı tarafı `retrieveBankTransactions()` verir.

**Webhook nihai sonuç değildir.** Gövde yalnızca kaynağın token'ını (para hareketi varsa yanında ödemenin token'ını, `payment_link.*` olaylarında link ödemesinin token'ını) taşır; `discount` gibi ayrıntılar gövdede yoktur. Kararı, token ile geçide sorduğunuz yanıta göre verin ve yanıtı kendi kaydınızla (referans, tutar, durum) karşılaştırın. Gövdeyi **ham** okuyun; `express.json()` gibi gövdeyi ayrıştırıp yeniden yazan bir ara katman imzayı bozar.

```ts
import express from 'express';
import { SignatureError } from '@odemehub/node-sdk';

app.post('/odemehub/webhook', express.raw({ type: 'application/json' }), async (req, res) => {
    let webhook;

    try {
        webhook = client.webhook(req.method, req.path, req.body, req.get('X-Timestamp'), req.get('X-Signature'));
    } catch (error) {
        if (error instanceof SignatureError) {
            return res.sendStatus(401);
        }

        throw error;
    }

    webhook.id;      // aynı bildirim tekrar gelebilir; bununla ayıklayın
    webhook.event;   // 'order.paid', 'subscription.active' ...

    if (webhook.orderToken !== null) {
        const [order] = (await client.retrieveOrders({ token: webhook.orderToken })).orders;
        order.status;                        // 'paid'
        order.transaction?.paymentStatus;    // 'refunded', 'partially_refunded' ...
    } else if (webhook.linkPaymentToken !== null) {   // payment_link.*; paymentLinkToken da dolu
        const [linkPayment] = (await client.retrieveLinkPayments({ token: webhook.linkPaymentToken })).linkPayments;
        linkPayment.status;                  // 'paid'
        linkPayment.paymentLink.token;       // webhook.paymentLinkToken ile aynı
        linkPayment.transaction?.paymentStatus;
    } else if (webhook.subscriptionToken !== null) {
        const [subscription] = (await client.retrieveSubscriptions({ token: webhook.subscriptionToken })).subscriptions;
    } else if (webhook.transactionToken !== null) {   // transaction.*
        const [transaction] = (await client.retrievePayments({ token: webhook.transactionToken })).payments;
    } else if (webhook.posSaleToken !== null) {       // pos_sale.*
        const [posSale] = (await client.retrievePOSSales({ token: webhook.posSaleToken })).posSales;
        posSale.status;                      // 'completed', 'failed', 'abandoned'
    } else if (webhook.bankTransactionToken !== null) {   // bank_transaction.*
        const [movement] = (await client.retrieveBankTransactions({ token: webhook.bankTransactionToken })).bankTransactions;
        movement.amount;                     // '22164.96' giren, '-40.00' çıkan
    }

    res.sendStatus(204);
});
```

Sipariş, link ve abonelikte para hareket eden olaylarda `transactionToken` da gelir; `payment_link.*` olaylarında ayrıca `linkPaymentToken`. `retrievePayments()` yanıtındaki `orderToken` / `paymentLinkToken` / `linkPaymentToken` / `subscriptionToken` ödemenin gerçekten o kaynağa ait olduğunu gösterir. Yalnızca doğrulamak için `client.verifyWebhook(...)` `boolean` döner. Adres https ve herkese açık olmalıdır.

İlk gönderim olaydan 30 saniye sonra yapılır. Geçit 2xx yanıt alana kadar 60 sn, 5 dk, 15 dk ve 30 dk arayla toplam 5 kez dener; yönlendirmeleri izlemez. Adres panelden kapatılır ya da silinirse otomatik gönderimler durur. Denemeleri biten bildirim panelde ilgili kaydın sayfasından elle yeniden gönderilebilir; elle gönderim beklemeden, aynı `id` ve gövdeyle, bildirim kaydındaki adrese gider.

## İş ortakları

ödemehub'ı kendi uygulamanızın arkasında, kendi müşterilerinize açtığınız çalışma alanlarıyla kullanıyorsanız iki anahtarınız vardır. **İş ortağı anahtarı** (panelde Ayarlar → İş Ortaklığı) yalnız çalışma alanlarının kendisi içindir: açmak, sorgulamak, modüllerini değiştirmek, silmek. Çalışma alanının içindeki her iş (ödeme hesabı, webhook adresi, ödeme sayfası, ödemeler) o çalışma alanının kendi anahtarıyla, sıradan `Client` üzerinden yapılır; `createTeam()` ve `retrieveTeams()` bu anahtarları verir.

```ts
import { readFile } from 'node:fs/promises';
import { PartnerClient } from '@odemehub/node-sdk';

const partner = new PartnerClient({
    baseUrl: 'https://sandbox.odemehub.com',
    apiKey: process.env.ODEMEHUB_PARTNER_API_KEY!,
    apiSecret: process.env.ODEMEHUB_PARTNER_API_SECRET!,
});

const { team } = await partner.createTeam({
    name: 'Kuzey Kafe',
    timezone: 'Europe/Istanbul',
    modules: ['api', 'orders', 'bank_transactions'],
});
team.slug;                                    // 1000000042, çalışma alanının numarası
team.apiKey;                                  // çalışma alanının kendi anahtarları: saklayın
team.apiSecret;
team.gatewayUrl;                              // https://sandbox.odemehub.com/api/1000000042/gateway

const client = partner.teamClient(team);      // aynı baseUrl, team = slug, çalışma alanının anahtarları

const { paymentProvider } = await client.createPaymentProvider({
    provider: 'iyzico',                       // retrieveProviders() yanıtındaki id
    name: 'iyzico',
    settings: { test_api_key: '...', test_api_secret: '...' }, // fields'taki key'ler, testinki test_ önekiyle
});

await client.createWebhookEndpoint({
    url: 'https://ornek.com/odemehub/webhook',
    events: ['order.paid', 'transaction.successful'],
});

const { url } = await client.createLogo({ content: await readFile('logo.png') }); // bayt ya da base64
await client.updateCheckoutDesign({ logo: url, accentColor: '#0f766e', submitType: 'pay' });
```

Çalışma alanları `retrieveTeams({ slugs, page, perPage })` ile sorgulanır (yanıtta `pagination`), `updateTeamModules({ slug, modules })` çalışma alanını tam olarak gönderilen modüllerle bırakır (boş liste hepsini kapatır), `deleteTeam({ slug })` içindekilerle birlikte kalıcı olarak siler; anahtarları anında geçersiz olur. Modüller: `api`, `orders`, `subscription`, `payment_links`, `saved_cards`, `bank_transactions`, `pos`; `custom_domain` ve `shopify_pos` yanıtta görünebilir ama gönderilirse `ValidationError` döner. Sandbox'ta her modül açıktır: `createTeam()` `modules`'u yok sayar, `updateTeamModules()` `ForbiddenError` döner. Sizin açmadığınız bir çalışma alanının slug'ı `NotFoundError` verir. Çalışma alanı sınırınız doluysa `createTeam()` `team` alanında `ValidationError` döner.

Aşağıdaki uçlar **yalnız iş ortağının açtığı çalışma alanlarında** çalışır; başka bir çalışma alanı `ForbiddenError` alır:

- Ödeme hesapları: `retrieveProviders()` (hesap eklenebilecek sağlayıcılar ve istedikleri `fields`), `createPaymentProvider()`, `retrievePaymentProviders({ tokens })`, `updatePaymentProvider({ token, name, settings, isDefault: true })`, `deletePaymentProvider({ token })`. Her ayar iki kez sorulur, testinki `test_` önekiyle; yalnız çalışma alanının çalıştığı ortamınkiler zorunludur. Ayarlar hiçbir yanıtta dönmez. Bağlantı denenmez; ilk ödeme dener. Gate kuralının kullandığı hesap silinmez (`ValidationError`).
- Webhook adresleri: `createWebhookEndpoint({ url, events, isActive })`, `retrieveWebhookEndpoints({ tokens })`, `updateWebhookEndpoint({ token, ... })`, `deleteWebhookEndpoint({ token })`. Bildirimler çalışma alanının kendi gizli anahtarıyla imzalanır.
- Çalışma alanı ve ödeme sayfası: `updateTeam({ name, timezone })`, `retrieveCheckoutDesign()`, `updateCheckoutDesign({ ... })` (yalnız gönderilen değişir; `logo: null` ve `termsUrl: null` kaldırır), `createLogo({ content })` (JPG, PNG ya da WEBP; en çok 2 MB ve 3000 piksel; dönen `url` tasarımda `logo` olarak verilir).

Ödeme hesabı (`Response.PaymentProvider`): `token`, `name`, `provider`, `isDefault`, `createdAt`. Webhook adresi (`Response.WebhookEndpoint`): `token`, `url`, `events`, `isActive`, `createdAt`. Ödeme sayfası (`Response.CheckoutDesign`): `logo`, `layout`, `isReversed`, `summaryColor`, `accentColor`, `font`, `formStyle`, `takesCoupons`, `offersShippingMethods`, `submitType`, `paymentMethodStyle`, `requiresTerms`, `termsUrl`, `takesCompany`. İş ortağının çalışma alanı (`Response.PartnerTeam`): `slug`, `name`, `timezone`, `isTest`, `modules`, `gatewayUrl`, `apiKey`, `apiSecret`, `createdAt`.

İş ortağı uçları iş ortağı başına dakikada 60 istek alır; `createLogo()` ayrıca dakikada 30 ile sınırlıdır.

## Sabit değerler

Sabit değer kümeleri string-literal union tipleridir ve paketten dışa açılır: `Currency`, `Period`, `OrderStatus`, `SubscriptionStatus`, `LinkPaymentStatus`, `AmountType`, `CurrencyType`, `TaxMode`, `TransactionStatus`, `PaymentStatus`, `SecurityType`, `RefundType`, `CardScheme`, `CardType`, `POSSaleStatus`, `POSPaymentType`, `WebhookEvent`.

```ts
import type { SubscriptionStatus } from '@odemehub/node-sdk';

const status: SubscriptionStatus = 'past_due';
```

İsteklerde yalnız listelenen değerler kabul edilir. Yanıtlarda alanlar `Known<…>` tipindedir: geçit ileride yeni bir değer eklerse SDK çökmez, değeri olduğu gibi metin olarak verir.

## Hatalar

Bütün hatalar `OdemehubError`'dan türer; tek bir `instanceof` kontrolü hepsini yakalar.

| Hata | Durum | Anlamı |
| --- | --- | --- |
| `AuthenticationError` | 401 | API anahtarı yanlış, imza tutmuyor ya da zaman damgası aralık dışında |
| `ForbiddenError` | 403 | Çalışma alanı işlem yapamıyor (ödenmemiş bakiye) ya da ucun modülü kapalı; açtırmak için bizimle iletişime geçin. İş ortağı uçları başka bir çalışma alanında da bunu döner |
| `NotFoundError` | 404 | Token'ıyla güncellenmek, silinmek, iade ya da iptal edilmek istenen kayıt çalışma alanınızın değil (`updateBankAccount` ve `deleteBankAccount` dahil); `PartnerClient`'ta slug'ı verilen çalışma alanı sizin açtığınız değil. Sorgular (token, referans ya da tarihle) bulunamayan kayıtta hata fırlatmaz, boş liste döner |
| `ValidationError` | 422 | Alan hataları; `error.errors` noktalı alan adıyla (`transaction.amount`, `order.items.0.name`) |
| `RateLimitError` | 429 | İstek sınırı; `error.retryAfter` saniye |
| `SignatureError` | — | Yanıtın ya da webhook'un imzası doğrulanamadı; içeriğe güvenmeyin |
| `TransportError` | — | Geçide ulaşılamadı; ödemenin akıbetini `retrievePayments({ reference })` ile sorun |
| `UnexpectedResponseError` | diğer | Okunamayan yanıt; `error.status` HTTP kodunu verir |

```ts
import { OdemehubError, ValidationError } from '@odemehub/node-sdk';

try {
    await client.regularPayment(payment);
} catch (error) {
    if (error instanceof ValidationError) {
        console.log(error.errors['transaction.amount']?.[0]);
    } else if (error instanceof OdemehubError) {
        console.log(error.message);   // Türkçe
    } else {
        throw error;
    }
}
```

Reddedilen ödeme, iade ya da kart saklama hata değildir; `result.successful` false ve `result.message` dolu döner. Ağ hatasında ödemeyi körlemesine tekrarlamayın: `TransportError` "olmadı" demek değil, "bilmiyorum" demektir.

## İstek sınırları

Sınırlar çalışma alanı başına ve dakikalıktır: bütün uçlar için toplam 300 istek; para hareket ettiren uçlar (`secure-payment`, `regular-payment`, `refund-payment`, `cancel-payment`, `create-saved-card`, `delete-saved-card`, `create-pos-sale`, `abandon-pos-sale`) için ayrıca 60 istek. Banka hareketleri uçları yalnızca genel sınıra girer. Sınır aşılırsa `RateLimitError` fırlatılır; `retryAfter` saniye bekleyip yeniden deneyin.

## 1.0.11'deki değişiklikler

Kırıcı değişiklik (geçitteki adla birlikte):

- **POS satışından vazgeçme:** `cancelPOSSale()` artık `abandonPOSSale()`, `Request.CancelPOSSale` artık `Request.AbandonPOSSale`; uç `abandon-pos-sale/{token}`. Eski uç geçitten kalktığı için önceki sürümlerdeki çağrı çalışmaz. Durum `cancelled` artık `abandoned`, olay `pos_sale.cancelled` artık `pos_sale.abandoned` (`WebhookEvent`).

Eklenenler:

- **Banka hareketi webhook olayları:** `bank_transaction.received` ve `bank_transaction.sent` (`WebhookEvent`); `Webhook` hareketin token'ını `bankTransactionToken` ile verir.
- **Tek hareket sorgusu:** `retrieveBankTransactions({ token })`; `bankAccountTokens` bu yüzden artık isteğe bağlı. Token'la sorulan yanıtta `createdFrom` ve `createdTo` `null`.
- **POS satışında kart:** `Response.POSSale` ve `Response.POSSalePayment`'a `scheme` (`CardScheme`) ve `lastFourDigit`; cihaz bildirmezse boş.
- **`refunded` durumu:** tamamlanmış ve sonradan iade edilmiş POS satışı.

## 1.0.10'daki değişiklikler

- **Posta kodu:** `Request.Person` / `Request.Address` / `Request.BillingAddress`'e isteğe bağlı `postalCode` (`postal_code`), `Response.Address`'e `postalCode` eklendi. Türkiye dışında (`country` `TR` değilse) `district` (eyalet / bölge) de isteğe bağlıdır, `province` şehirdir. Kırıcı değişiklik yok.

## 1.0.9'daki değişiklikler

Eklenenler:

- **Fiziksel POS satış uçları:** `Client`'ta yeni `createPOSSale()`, `retrievePOSSales()` ve `cancelPOSSale()` metotları (**Fiziksel POS** modülü gerekir). Yeni `Request.CreatePOSSale` (`POSSaleItem`, `POSSalePayment`), `Request.RetrievePOSSales`, `Request.CancelPOSSale` istekleri ve `Response.POSSaleDetails`, `Response.POSSaleList` (`POSSale`, `POSSalePayment`, `POSSaleItem`, `POSSaleDevice`, `ShopifyOrder`) modelleri; yeni sabit değerler `POSSaleStatus` ve `POSPaymentType`.
- **POS satış webhook olayları:** `WebhookEvent`'e `pos_sale.completed`, `pos_sale.failed` ve `pos_sale.cancelled`; `Response.Webhook`'ta yeni `posSaleToken` (POS satışı dışındaki olaylarda `null`).

Var olan çağrılar değişmeden çalışır; kırıcı değişiklik yok.

## 1.0.8'deki değişiklikler

Eklenenler:

- **İş ortağı istemcisi:** yeni `PartnerClient` (`PartnerOptions`: `baseUrl`, `apiKey`, `apiSecret`, `timeout`, `fetch`; `team` yok) ve `createTeam()`, `retrieveTeams()`, `updateTeamModules()`, `deleteTeam()` metotları; `teamClient(team)` çalışma alanının `Client`'ını kurar. Yeni `Request.CreateTeam`, `Request.RetrieveTeams`, `Request.UpdateTeamModules`, `Request.DeleteTeam` istekleri ve `Response.PartnerTeamDetails`, `Response.PartnerTeamList` (`PartnerTeam`, `Pagination`), `Response.DeletedTeam` modelleri.
- **Yalnız iş ortağı çalışma alanlarına açık uçlar:** `Client`'ta yeni `retrieveProviders()`, `createPaymentProvider()`, `retrievePaymentProviders()`, `updatePaymentProvider()`, `deletePaymentProvider()`, `createWebhookEndpoint()`, `retrieveWebhookEndpoints()`, `updateWebhookEndpoint()`, `deleteWebhookEndpoint()`, `updateTeam()`, `retrieveCheckoutDesign()`, `updateCheckoutDesign()` ve `createLogo()`; istekleri `Request` altında aynı adlarla, yanıtları `Response.ProviderList` (`Provider`, `ProviderField`), `PaymentProviderDetails`, `PaymentProviderList`, `DeletedPaymentProvider` (`PaymentProvider`), `WebhookEndpointDetails`, `WebhookEndpointList`, `DeletedWebhookEndpoint` (`WebhookEndpoint`), `TeamDetails` (`Team`), `CheckoutDesignDetails` (`CheckoutDesign`) ve `LogoDetails`. Başka bir çalışma alanında `ForbiddenError` döner.

Var olan çağrılar değişmeden çalışır; kırıcı değişiklik yok.

## 1.0.7'deki değişiklikler

Eklenenler:

- **Taksit sınırı:** sipariş, abonelik ve ödeme linki oluşturma/güncelleme isteklerinde `maxInstallments` (`{ individual, commercial }`); `Order`, `Subscription` ve `PaymentLink` yanıtlarında `maxInstallments` (`MaxInstallments` ya da `null`). Güncellemede `{ individual: null, commercial: null }` sınırı kaldırır.

## 1.0.6'daki değişiklikler

Eklenenler:

- **Banka hareketleri:** yeni `retrieveBanks()`, `createBankAccount()`, `retrieveBankAccounts()`, `updateBankAccount()`, `deleteBankAccount()` ve `retrieveBankTransactions()` metotları; yeni `Request.CreateBankAccount`, `Request.UpdateBankAccount`, `Request.DeleteBankAccount`, `Request.RetrieveBankAccounts`, `Request.RetrieveBankTransactions` istekleri ve `Response.BankList` (`Bank`, `BankField`), `Response.BankAccountDetails`, `Response.BankAccountList`, `Response.DeletedBankAccount`, `Response.BankTransactionList` (`BankTransaction`, `Pagination`) modelleri. Banka bağlantıyı reddederse `createBankAccount()` ve `updateBankAccount()` hata fırlatmaz; `result.successful` false ve `bankAccount` `null` döner. `retrieveBankTransactions()` her zaman sayfalıdır (`page`, `perPage`; yanıtta `pagination`). Uçlar **Banka Hareketleri** modülünü ister.
- **Sorgularda sayfalama:** `retrievePayments()`, `retrieveOrders()`, `retrieveSubscriptions()`, `retrievePaymentLinks()`, `retrieveLinkPayments()` ve `retrieveSavedCards()` isteğe bağlı `page` ve `perPage` (1–250) alır (`Request.Retrieve`). `PaymentList`, `OrderList`, `SubscriptionList`, `PaymentLinkList`, `LinkPaymentList` ve `SavedCardList` yeni `pagination` alanını (`Response.Pagination`) taşır; geçit onu her zaman gönderir. `page` verilip `perPage` verilmezse sayfa 50 kayıttır, ikisi de verilmezse ilk sayfa 250 kayıttır. Geçitte davranış değişikliği: sayfa istemeyen bir sorgu artık bütün kayıtları değil ilk 250'yi döner; daha fazlası varsa `pagination.total` gösterir, kalanını sayfa sayfa isteyin. Var olan çağrılar SDK tarafında değişmeden derlenir ve çalışır.

Değişenler:

- **`UpdatePaymentLink.reference` ve `taxMode` `null` alır:** `null` gövdeye `null` olarak gider; `reference: null` linke yeni bir `LINK{n}` referansı verir, `taxMode: null` `inclusive`'e döndürür. Verilmeyen alan eskisi gibi gövdeye yazılmaz.
- **Açıklamalar düzeltildi:** `NotFoundError` yalnızca token'la adlanan güncelleme, silme, iade ve iptal çağrılarında atılır; sorgular bulunamayan kayıtta boş liste döner. `Item.image` http ya da https adres olabilir. Dönüş adresleri canlıda https ve internetten erişilebilir olmalıdır, sandbox'ta localhost dahil her adres kabul edilir. Bir istekte en çok 100 kalem gönderilir. Yalnızca token'la çağrılan `updatePaymentLink()` ve `updateBankAccount()` `ValidationError` döner.

Kırıcı değişiklik:

- `RefundStatus` kaldırıldı; geçit iade durumu döndürmediği için hiçbir yanıtta kullanılmıyordu.

## 1.0.5'teki değişiklikler

- **Varsayılan Ödeyen: fatura adresi isteğe bağlı.** `regularPayment()`, `securePayment()` ve `createSavedCard()` artık fatura adresi eksik ya da hiç olmayan müşteriyi alır: `Request.PaymentCustomer.billingAddress` ve `CreateSavedCard.customer.billingAddress` isteğe bağlı, ödemede `Payment.customer` da isteğe bağlıdır. Adresin alanları da tek tek verilmeyebilir: ikisi de `Person & Company` yerine `Request.BillingAddress` alır. Verilmeyen alan istek gövdesine yazılmaz. Panelde **Varsayılan Ödeyen** açıksa eksikler varsayılan ödeyenden tamamlanır; kapalıysa sekiz kişi alanı yine zorunludur ve geçit `ValidationError` döner. `CreateSavedCard.customer.reference` zorunlu kalır. Var olan çağrılar değişmeden çalışır.
- **403 anlatımı:** `ForbiddenError` artık ödenmemiş bakiyeyi ya da ucun modülünün kapalı olduğunu anlatır (planlar kalktı; modülleri ödemehub açar, açtırmak için bizimle iletişime geçin).

## 1.0.4'teki değişiklikler

- **Sandbox'la başlayan kurulum:** README ve `Options.baseUrl` açıklaması entegrasyonu `https://sandbox.odemehub.com` üzerinde geliştirip canlıya çıkarken `baseUrl`'i `https://app.odemehub.com` yapmayı anlatır.
- **Webhook anlatımı güncellendi:** menü **Ödeme Ayarları → Webhook**, bir adres birden çok olay (ya da **Tüm olaylar**), ilk gönderim olaydan 30 saniye sonra, kapatılan ya da silinen adrese otomatik gönderim yapılmaz, elle yeniden gönderim bildirim kaydındaki adrese gider.
- **Dokümantasyon bağlantısı:** README ve `package.json` `homepage` geliştirici dokümantasyonunu ([dev.odemehub.com](https://dev.odemehub.com/)) gösterir.

Kodda davranış değişikliği yoktur.

## 1.0.3'teki değişiklikler

- **Müşteri kilidi ve müşteriye e-posta:** `createOrder()`, `updateOrder()`, `createSubscription()` ve `updateSubscription()` `locksCustomer` ve `emailsCustomer` alır. `Response.Order` ve `Response.Subscription` `requiresShipping`, `locksCustomer` ve `emailsCustomer` döner.
- **Kırıcı: ödeme linkinde `emailsPayer` → `emailsCustomer`.** `createPaymentLink()`, `updatePaymentLink()` ve `Response.PaymentLink`'te alanın adı değişti; geçit eski `emails_payer` adını artık kabul etmez.

## 1.0.2'deki değişiklikler

1.0.2, SDK'yı geçidin bugünkü API'sine eşitler. Eklenenler:

- **Link ödemeleri:** yeni `retrieveLinkPayments()` metodu (`token`, `LINKPAY{n}` referansı ya da `createdFrom` / `createdTo`), yeni `Response.LinkPayment` ve `Response.LinkPaymentList` modelleri, yeni `LinkPaymentStatus` (`open` | `paid`). `PaymentTransaction`, `Transaction` ve `Webhook` yeni `linkPaymentToken` alanını taşır.
- **Ödeme linkinin yeni alanları:** `createPaymentLink()` ve `updatePaymentLink()` `amountType`, `itemName`, `predefinedAmounts`, `taxRate`, `taxMode`, `currencyType`, `currencies` ve `emailsPayer` alır; `Response.PaymentLink` aynı alanları döner. Yeni sabitler: `AmountType`, `CurrencyType`, `TaxMode`. Güncellemede `itemName`, `predefinedAmounts`, `taxRate` ve `currencies` `null` ile boşaltılabilir.
- **Kupon:** `Order`, `Subscription` ve `LinkPayment` yanıtları `discount` (`Response.Discount`: `code`, `amount`; kupon yoksa `null`) taşır. Webhook gövdesinde `discount` yoktur.

Küçük kırıcı değişiklikler:

- **`create*` artık idempotent değil:** `createOrder()`, `createSubscription()` ve `createPaymentLink()` her çağrıda yeni kayıt ve yeni token açar, aynı `reference` daha önce gönderilmiş olsa da. Açık kayıt yeniden yazılmaz; tekrarlanan referans için `ValidationError` dönmez. Referans tekil değildir; her yanıttaki token'ı saklayıp kaydı onunla adlandırın. Yanıtı alınamayan bir çağrıyı tekrarlamak ikinci bir kayıt açar.
- **`CreatePaymentLink.items` isteğe bağlı:** yalnız `fixed` tipte gerekir; seçimli tiplerde gönderilmez.
- **`PaymentLink.subtotal`, `taxAmount` ve `amount` artık `string | null`:** seçimli tipte geçit `null` döner ve SDK onu `null` olarak verir (eskiden `''` okunuyordu).
- **Linkte alınan deneme:** işlemin `reference`'ı link ödemesinin `LINKPAY{n}` referansıdır; linkin kendi referansıyla `retrievePayments()` linkin denemelerini getirmez.

## 1.0.1'deki kırıcı değişiklikler

1.0.1, SDK'yı geçidin bugünkü API'sine taşır ve 1.0.0 koduyla uyumlu değildir. 1.0.0'dan geçerken dikkat edilecekler:

- **İmza:** İstekler ve yanıtlar artık `X-Timestamp` ile, `"{timestamp}\n{METHOD}\n{path}\n{body}"` üzerinden imzalanır. 1.0.0 istemcileri bugünkü geçitle konuşamaz.
- **Kaldırılan metotlar:** `orderPayment`, `subscriptionPayment`, `saveProduct`, `cancelSubscription`, `retrieveTransactions`, `saveCard`, `savedCards`, `defaultSavedCard`. Yerlerine `createOrder`, `createSubscription`, `updateSubscription({ status: 'cancelled' })`, `retrievePayments`, `createSavedCard`, `retrieveSavedCards`, `updateSavedCard` gelir. Ürün kataloğu yoktur; kalemler adı ve fiyatıyla gönderilir.
- **Yeni metotlar:** ödeme linki uçları, bütün güncelleme uçları ve her kaynakta tek `retrieve*` sorgusu.
- **Token parametresi:** Tek bir kaydı adlandıran istek alanı her yerde `token`'dır. `transactionToken`, `orderToken`, `subscriptionToken`, `paymentLinkToken` ve `savedCardToken` parametreleri kalktı.
- **Müşteri:** `customer.channelReference` yerine `customer.reference` gelir. Adres alanları `billingAddress` ve `shippingAddress` altındadır. Şirket bilgisi `tax` nesnesi yerine fatura adresindeki `companyTitle`, `taxNumber` ve `taxOffice` alanlarıdır.
- **Yanıtlar API JSON'unu birebir izler:** `payment.transaction.token`, `details.order.checkoutUrl`, `details.subscription.status`, `details.paymentLink.checkoutUrl` gibi. Düz `payment.transactionToken` ve `customerChannelReference` alanları kalktı. `OrderDetails` ve `SubscriptionDetails`, `customer`'ı hem üst seviyede hem varlığın üzerinde taşır.
- **Hatalar:** güncellenen, silinen, iade ya da iptal edilen kaydın token'ı bulunamazsa `NotFoundError` (404) atılır; eskiden bu durum 422 dönüyordu. Sorgular bulunamayan kayıtta boş liste döner. Yeni istisnalar: `ForbiddenError` (403), `NotFoundError` (404), `RateLimitError` (429, `retryAfter`).
- **Webhook:** `orderWebhook()`, `subscriptionWebhook()`, `transactionWebhook()` yerine tek `webhook(method, path, body, timestamp, signature)` (ve `verifyWebhook()`); imza istek ve yanıtlarla aynı şemadadır. Gövde yalnızca token taşır (`orderToken`, `paymentLinkToken`, `subscriptionToken`, `transactionToken`); durum `retrieve*()` ile sorulur. Adresler panelde tanımlandığı için `securePayment`, `createOrder`, `updateOrder`, `createSubscription`, `updateSubscription` artık `webhookUrl` almaz. `Signature`'ın yalnız gövdeyi imzalayan `sign()` / `verify()` metotları kalktı.
- **İstemci tarafı denetim yok:** Kart ile kayıtlı kartın birlikte verilmesi gibi durumları artık geçit `ValidationError` ile reddeder; SDK `TypeError` fırlatmaz.
- **Kanal kalktı.** `Options.channelToken` ve isteklerdeki `channelToken` yoktur. Referans alanları `channelReference` yerine `reference` adını taşır (ödeme, sipariş, abonelik, link, kalem); yanıtlarda `channelToken` yoktur. Geri dönüşte tarayıcı `channel_reference` değil `reference` POST eder.
- **Sorgular tek uçta.** Her kaynakta tek sorgu metodu vardır: `retrievePayments`, `retrieveOrders`, `retrieveSubscriptions`, `retrievePaymentLinks`, `retrieveSavedCards`. İstek `{ token }`, `{ reference }` (kartta `{ customerReference }`), `{ createdFrom, createdTo }` ya da boş nesnedir; yanıt her zaman listedir, bulunamayan kayıt `NotFoundError` değil boş listedir.
- **Gönderim:** sipariş ve abonelik `requiresShipping` ile ödeme sayfasında gönderim adresi ister; gönderim yöntemleri panelde tanımlanır, istekte gönderilmez. Yanıtta yalnızca ödeyenin seçtiği yöntem (`shippingMethod`: `reference`, `title`, `amount`, `taxRate`) gelir.
- **Kalemler:** `taxRate` isteğe bağlı; yeni `saveAsProduct`.
- **Müşteri:** referans gönderilmeyebilir; o zaman müşteri kaydedilmez ve kart saklanamaz. Abonelikte ve kart saklamada zorunludur. `reference` ve `billingAddress` `null` olabilir.
- **Ödeme linki:** son 50 deneme ve `transactionsCount` `retrievePaymentLinks` yanıtında her `PaymentLink` üzerindedir; `PaymentLinkDetails` yalnızca linki taşır.
- **Kayıtlı kart:** listede her kart kendi `customer`'ını taşır; `SavedCardList.customer` kalktı. Listelenen ödemede `savedCard`, kartın saklanması istendiyse saklanan kartı verir.

