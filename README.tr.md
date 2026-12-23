# Kod ajanları için AfterAudit

[English](README.md)

Müşterileriniz ChatGPT, Google AI Mode ya da Claude'a sizin sattığınız türden bir ürün sorduğunda karşılarına sizin siteniz mi
çıkıyor, rakibiniz mi? Bu eklenti bu soruları motorlara sorar. Sizin yerinize hangi markaları ve sayfaları önerdiklerini gösterir.
Düzeltmeleri de kod ajanınıza (Claude Code, Cursor ya da Codex) verir; ajan bunları kendi deponuzda uygular. Değişiklikler yayına
girdikten 7 gün sonra aynı soruları tekrar sordurabilirsiniz.

Ücretsiz, hesap gerekmez, salt okunur: AfterAudit sitenize hiçbir şey yazmaz. Lisans MIT.

![Gerçek bir denetimin sonuç sayfası: afteraudit.com 5 sorunun hiçbirinde önerilmiyor; ChatGPT, AI Mode ve Claude onun yerine ClickUp, Google Search Console ve Trello'yu öneriyor](docs/result-tr.png)

Gerçek bir sonuç, üstelik bizi iyi göstermeyen bir sonuç: kendi sitemiz afteraudit.com, 15 Aralık 2026'da ABD pazarı için denetlendi.
Okunabilen 14 cevabın hiçbirinde önerilmedi. ChatGPT'nin bir cevabında markalar okunamadı; o hücre "hayır" değil, bilinmiyor sayılıyor.

## Kurulum

**Claude Code** (skill ve MCP sunucusu birlikte):

```bash
claude plugin install afteraudit --marketplace behlul-seo/afteraudit-plugin
```

`--marketplace` için Claude Code 2.1.292 ya da daha yenisi gerekir. Ya da Claude Code içinde: önce `/plugin marketplace add behlul-seo/afteraudit-plugin`, sonra `/plugin install afteraudit@afteraudit`.

**Codex**:

```bash
codex mcp add afteraudit --url https://mcp.afteraudit.com/mcp && npx skills add behlul-seo/afteraudit-plugin -a codex
```

**Cursor**: önce [MCP sunucusunu ekleyin](cursor://anysphere.cursor-deeplink/mcp/install?name=afteraudit&config=eyJ1cmwiOiJodHRwczovL21jcC5hZnRlcmF1ZGl0LmNvbS9tY3AifQ%3D%3D),
sonra:

```bash
npx skills add behlul-seo/afteraudit-plugin -a cursor
```

(`npx skills` açık kaynak bir [skill kurucusu](https://github.com/vercel-labs/skills); Node 22.20 ya da daha yenisi gerekir.)

## Kullanım

Ajanınıza "Yapay zeka asistanları sitemi öneriyor mu?" ya da "AfterAudit denetimini çalıştır" deyin. Ajan sırayla şunları yapar:

1. Sitenizin adresini depoda bulur ve size onaylatır.
2. `check_site` aracını çağırır. Ana sayfanız ve en çok 4 iç sayfanız okunur. Müşterilerinizin soracağı 5 soru yazılır ve her biri
   ChatGPT, Google AI Mode ve Claude'a sorulur. Bu 1-3 dakika sürer.
3. Sonucu gösterir: kaç soruda öneriliyorsunuz, yerinize kim öneriliyor, hangi sayfalar kaynak gösteriliyor.
4. `get_fixes` aracını çağırır. Her düzeltmeyi gerekçesiyle listeler: hangi soru, hangi motor, rakibin hangi sayfası. Onayladıklarınızı
   uygular. Bizim bilemeyeceğimiz her bilgiyi (fiyat, yıl, müşteri sayısı) size sorar, sonra projenizin kendi kontrollerini çalıştırır.
5. Değişiklikler yayına girdikten 7 gün sonra tekrar sordurmanızı hatırlatır.

## MCP sunucusu

`https://mcp.afteraudit.com/mcp` adresinde çalışır. Akış HTTP'si (Streamable HTTP) kullanır, giriş istemez. Üç aracı var; hiçbiri sitenize ya da hesabınıza bir şey yazmaz:

| Araç                                  | Ne yapar                                                                                                                                                                                                                                 |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `check_site(url, lang, market)`       | Denetimi başlatır ya da ilerlemesini ve sonucunu verir. `lang`: `en` ya da `tr`. `market`: US, GB, TR, DE.                                                                                                                               |
| `get_fixes(result_id, tool)`          | Biten bir denetimin düzeltmeleri. Üç biçim var: kod ajanı görevi (`claude_code`, `cursor`, `codex`), site kurucu prompt'u (`lovable`, `bolt`, `v0`, `replit`) ve CMS taslağı (`wordpress`, `other_cms`).                                 |
| `get_page_checklist(page_type, lang)` | Bir sayfa türü için genel kontrol listesi (`home`, `product`, `category`, `service`, `location`, `pricing`, `article`, `comparison`, `about`, `contact`). Her madde nedenini ve dayanağını söyler: Google'ın belgesi ya da iyi uygulama. |

## Sınırlar ve dürüstlük

Bir ağ adresinden günde 3 yeni denetim başlatılabilir; [afteraudit.com/tr/kontrol](https://afteraudit.com/tr/kontrol) sayfasındaki
form da aynı hakkı kullanır. Aynı site, dil ve pazar 24 saat içinde tekrar sorulursa kayıtlı sonuç gelir.

Skor yok. Sayılar yalnız gerçek cevaplardan gelir: cevap vermeyen motor "bilinmiyor" sayılır, asla "hayır" değil. Yapay zeka
cevapları günden güne değişir, bu yüzden her sonuç tarihli bir anlık görüntüdür. Düzeltme taslakları yalnız sizin sayfalarınızda
yazanları kullanır; bilmediğimiz her şey köşeli parantez içinde kalır, siz doldurursunuz.

Site adresini, soruları ve motorların cevaplarını saklarız, çünkü sonuç sayfası bunları gösterir. Ağ adresiniz yalnız günlük sınır
için kullanılır ve her gün değişen bir tuzla özetlenir; adresin kendisi saklanmaz.

Haftalık takip, daha fazla soru ve Search Console verisi [AfterAudit Pro](https://afteraudit.com/tr/fiyatlar)'da.
