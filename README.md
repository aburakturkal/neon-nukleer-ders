# Neon ile nükleer dersi çalışmak

Gemini 4 Neon'u ders çalıştıran birine çeviren küçük bir paket. Nükleer mühendisliği öğrencisi için yazıldı, diğer sayısal derslerde de kullanılabilir. Kod bilmen gerekmiyor.

## Kurulum

Bilgisayardan yap, çünkü dosya yükleme şimdilik yalnız web sitesinde var. Kurduktan sonra telefonda da kullanırsın.

### 1. Neon'u gerçekten seç

[gemini.google.com](https://gemini.google.com) adresinde mesaj kutusunun altındaki model adına tıkla, **Neon**'u seç, düşünme düzeyini **Yüksek** yap.

- **Otomatik** modu Neon'u seçmez, Helium ya da daha hafif bir model kullanır.
- Neon'u seçip düzeye dokunmazsan **Düşük** gelir.
- Neon için Google AI Pro ya da Ultra planı gerekir. Listede yoksa ya da kilitliyse planında yoktur. Bu paketi Helium ile de kullanabilirsin.

### 2. Beceriyi yükle

1. [neon-ders/SKILL.md](neon-ders/SKILL.md) dosyasını aç, sağ üstteki indirme simgesine (**Download raw file**) bas.
2. Gemini'de **Menü → Özelleştir → Beceriler** sayfasına gir. "Özelleştir" görünmüyorsa önce **Diğer**'e bas.
3. **Oluştur → Yükle** de, indirdiğin `SKILL.md` dosyasını seç, sonra **Oluştur**'a bas.

Beceriler için kişisel Google hesabı ve en az 18 yaş gerekiyor.

### 3. Genel tercihleri ekle (isteğe bağlı)

**Ayarlar → Kişisel Zeka → Gemini için talimatlar → Ekle** yolunu izle, [GEMINI.md](GEMINI.md) içindeki maddeleri yapıştır.

## Kullanım

1. Yeni sohbet aç, `/` yaz ve **neon-ders**'i seç.
2. Ders notunu ya da slaytı ekle.
3. [DERS-BILGISI.md](DERS-BILGISI.md) şablonunu doldurup yapıştır.
4. Ne istediğini yaz. Hazır cümleler [PROMPTLAR.md](PROMPTLAR.md) içinde.

İlk mesaj örneği:

```
Ekteki slaytın 12–18. sayfalarını çalışalım. Çarpım katsayısı k'yi duydum ama kritik olmanın ne demek olduğunu tam bilmiyorum. Önce ana fikri ve planı ver, sonra ilk parçayı anlat ve dur.
```

## Anlaşamıyorsanız

| Sorun | Yap |
|---|---|
| Yüzeysel ya da alakasız cevap | Model Neon mu, düşünme düzeyi Yüksek mi, bak |
| Ne istediğini anlamıyor | Sayfa ya da soru numarası ver, nerede takıldığını yaz |
| Eski isteğe takılıyor | "Eski isteği bırak, şimdi yalnız şunu yap: ..." de |
| Senin kuralların birbiriyle çelişiyor | Talimatlarını azalt, çelişenlerden birini sil |
| Sohbet uzadı, karıştırıyor | Devir notu yazdır, yeni sohbet aç |
| Sayı yanlış | "Baştan ve başka bir yoldan hesapla" de |

Son söz hocanın notunda ve senin hesabında. Model hata yapabilir.

## Neon'a göre ne yapıldı

| Prensip | Bu pakette |
|---|---|
| Talimat kısa olsun. Çelişen kurallar Neon'u boşuna düşündürüyor ve çoğu zaman eski kurala uymasına yol açıyor [1] | Tek beceri dosyası, her kural bir kez yazılı, son mesajdaki istek önce gelir |
| Sürekli açık talimat az olsun, işe özel olan beceride dursun [1] | Genel tercihler ayrı ve 6 madde, ders yöntemi yalnız ders çalışırken yükleniyor |
| Görseli sözle anlatma, göster [1] | Slayt, şekil ve çözüm fotoğrafıyla çalışıyor |
| Uzun sohbeti sıkıştırmak yerine devir notuyla yenisine geç [1] | Becerinin son bölümü ve hazır devir promptu |
| Zor işte düşünme düzeyini yükselt [2][3] | Kurulumun ilk adımı |
| İstek açık ve belirli olsun, bağlam verilsin [4] | Ders bilgisi şablonu ve dört parçalı mesaj |

Paket bu kaynaklara göre yazıldı, Neon üzerinde karşılaştırmalı test yapılmadı.

## Antigravity kullanıyorsan

`neon-ders` klasörünü `~/.gemini/config/skills/` içine koy, sohbette `/neon-ders` yaz. `GEMINI.md` dosyasını ders klasörünün içine koyman yeterli.

## Kaynaklar

1. [How my context engineering changed for Gemini 4 Neon](https://www.philschmid.de/gemini-4-neon-context-engineering), Philipp Schmid
2. [What's new in Gemini Neon](https://ai.google.dev/gemini-api/docs/whats-new-gemini-4-neon), Google
3. [Gemini modelleri ve düşünme düzeyleri](https://support.google.com/googleone/answer/18648722?hl=tr), Google
4. [Prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies), Google
5. [Beceri oluşturma ve yönetme](https://support.google.com/gemini/answer/17094296?hl=tr), Google
6. [Gemini için talimat ekleme](https://support.google.com/gemini/answer/16598625?hl=tr), Google
7. [Antigravity becerileri](https://antigravity.google/docs/skills), Google
