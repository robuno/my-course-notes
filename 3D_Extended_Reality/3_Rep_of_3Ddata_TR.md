# 3D Verinin Temsili (Representation of 3D Data) — Ders Notları

**Ders:** COMP.SGN.320 – 3D and Extended Reality (Introduction to 3D and XR)
**Kaynak:** L3 – 3D Data slaytları (111 slayt)
**Dil:** Türkçe (terimlerin İngilizcesi korunmuştur)

> **Nasıl okunmalı?**
> - Slayt numaraları **PDF sayfa numarasıdır** (Slayt X). Slaytın sağ altındaki numara 52. sayfadan sonra bir fazla görünür; karışmasın.
> - Her bölümde sırasıyla: **Kavram → Detaylar → Örnek → Ana Çıkarım (Main Takeaway) → Sınav Odağı (Exam Focus)** vardır.
> - Tanımlar şu biçimdedir: **Pixel (Piksel):** ...
> - 🔎 = Slaytta olmayan, benim eklediğim açıklama. ⚠️ = Slaytta dikkat edilmesi gereken tutarsızlık/ince nokta.

---

## İçindekiler

0. Büyük Resim: Ders Planı ve 3D Hattı (Pipeline) — Slayt 1–8
1. 2D Veri: Raster ve Vektör Grafik — Slayt 9–19
2. 3D Uzayda Bir Nokta: Öteleme, Dönme, Birleşik Dönüşüm — Slayt 20–42
3. 3D'den 2D'ye: İzdüşüm (Projection) ve Pinhole Kamera — Slayt 43–51
4. Bilgisayar Grafiği (Model Tabanlı) Temsiller — Slayt 52–76
   - 4.1 Nokta Bulutları ve Registration (ICP)
   - 4.2 Poligon Ağı (Polygon Mesh)
   - 4.3 Hacimsel (Volumetric) Temsil ve Voxel
   - 4.4 Açık (Explicit) vs Örtük (Implicit) Geometri, SDF
5. Görüntü Tabanlı (Image-Based) Temsiller — Slayt 77–97
   - 5.1 Geometri–Görüntü Dengesi
   - 5.2 Stereo Formatları
   - 5.3 View + Depth
   - 5.4 Multi-view ve Multi-view + Depth
   - 5.5 Light Field
6. 360° Video — Slayt 98–105
7. Computer-Generated Hologram (CGH) — Slayt 106
8. Neural Radiance Field (NeRF) — Slayt 107–109
9. Özet — Slayt 110–111
10. Süper Özet Tablosu, Formül Kartı ve Sınav Soruları
11. Slayt Kapsama Tablosu

---

# 0. Büyük Resim: Ders Planı ve 3D Hattı (Slayt 1–8)

## Slayt 1 & 2 — Başlık ve Genel Bakış (Overview)

Ders, 3D verinin **nasıl temsil edildiğini** (representation) anlatır. Slayt 2'deki plan, aslında dersin tüm haritasıdır:

| Grup | İçindeki temsiller |
|---|---|
| **Giriş** | 2D görüntü temsilleri, koordinat uzayı ve dönüşümler, pinhole kamera modeli |
| **Bilgisayar grafiği (model tabanlı)** | Point cloud, polygon mesh, volumetric data |
| **Görüntü tabanlı (saf ve hibrit)** | Stereo, multi-view, light field; view(s)+depth(s) (hibrit); 360° video; CGH |
| **Örtük (implicit)** | NeRF |

**Model-based (Model tabanlı)** = Sahneyi geometrik bir modelle (nokta, üçgen, voxel) anlatırsın, sonra görüntüyü hesaplarsın.
**Image-based (Görüntü tabanlı)** = Sahneyi fotoğraflarla/görüntülerle anlatırsın; geometri az veya hiç yoktur.
**Hybrid (Hibrit)** = İkisinin karışımı (ör. görüntü + derinlik haritası).

## Slayt 3, 4 & 5 — 3D Hattı (3D Pipeline)

Slayt 4–5'teki şema 3D sistemin tüm yaşam döngüsüdür:

```
 Gerçek (Real)        ──Sensing──▶ ┐
                                   ├─▶ Representation ──▶ Rendering ──▶ Display ──▶ 3D image
 Sentetik (Synthetic) ──Modeling─▶ ┘        │
                                          Coding
```

- **3D scene/object (3D sahne/nesne):** Ya **gerçek** (kameralar, lazer tarayıcılarla algılanır = *sensing*) ya da **sentetik** (bilgisayarda modellenir = *modeling*).
- **3D data / Representation (Temsil):** Sahnenin dijital olarak nasıl saklandığı. **Bu dersin konusu burası.**
- **Coding (Kodlama/Sıkıştırma):** Depolama ve iletim için veriyi sıkıştırma.
- **Rendering (Görüntü sentezi / Çizim):** Temsilden ekranda gösterilecek görüntüyü üretme.
- **Display (Ekran):** Görüntünün kullanıcıya sunulması.
- **3D image:** Sonuçta kullanıcının algıladığı 3D izlenim.

Slayt 5'te iki soru sorulur (bunlar sınav mantığıdır):
- *Algılama/modelleme ve işleme kısıtları neler?* (kaynak tarafı)
- *Ne gösterilebilir?* (ekran tarafı)

Temsil bu iki ucun arasında bir **köprü**dür; seçim iki taraftaki kısıtlara bağlıdır.

> 🔎 **Örnek:** Telefonla bir heykelin fotoğraflarını çekersen (sensing) → 3D mesh'e çevirirsin (representation) → sıkıştırıp web'e yüklersin (coding) → tarayıcı mesh'i ekrana çizer (rendering) → telefon ekranında görürsün (display).

## Slayt 6 & 7 — 3D Veri Türlerine Genel Bakış (Overview: type / viewpoint support)

Slayt 6'da tüm 3D veri türleri tek bir sahne (kırmızı silindir) üzerinden gösterilir:

| Tür | Slayttaki görünümü | Kısaca |
|---|---|---|
| **Stereo** | 2 görüntü (sol-sağ) | En basit 3D; iki göz = iki görüntü |
| **Multiview** | N görüntü sırası | Yatay bir sırada çok kamera |
| **Light field** | Görüntülerin 2D ızgarası (N×M) | Hem yatay hem dikey çok bakış |
| **View + depth** | Renkli görüntü + gri derinlik haritası | Hibrit |
| **Point cloud** | Dağınık noktalar | Ham geometri |
| **Mesh** | Tel kafes (üçgenler) | Yüzey modeli |
| **NeRF** | Sinir ağı çizimi | Sahne bir ağın içinde |
| **CGH** | Girişim deseni (fringe) | Holografi |
| **360° video** | Silindir/küre şeklinde panorama | İçeriden bakış |
| **3D scene** | Gerçek sahne | Her şeyin kaynağı |

**Slayt 7 (viewpoint support = bakış açısı desteği):** Aynı harita renklerle yeniden boyanmıştır:
- **Yeşil kutular (Stereo, Multiview, View+depth, Light field):** Bakış açısı **sınırlıdır**; izleyici bir düzlemsel "göz kutusu" (*eyebox*, sağ üstteki küçük şekil) içinde kafasını biraz oynatabilir. Yani **dışarıdan bakış (outside-in)**, ama **dar bir açı aralığı**.
- **Mor (Point cloud, Mesh, NeRF, 3D scene):** Nesnenin **etrafında tam dolaşabilirsin** (okla çevrili nesne ve gülen yüzler) → **geniş/tam outside-in bakış**.
- **Kırmızı (360° video):** İzleyici **ortada**, her yöne bakar (**inside-out / içeriden dışarı**).

> 🔎 Slayt görseline göre CGH gri kutuda ayrı durur: özel bir kategoridir (dalga tabanlı).

## Slayt 8 — 3D Veri = Sürekli Sahnenin Ayrık (Discrete) Temsili

- **Gerçek dünya = sürekli (continuous).** Bilgisayar = **ayrık (discrete)** örneklenmiş temsil.
- Burada her zaman bir **takas (trade-off)** var: **Doğruluk (accuracy)  ↔  Veri boyutu ve karmaşıklığı.**
- Kısıtlar şu aşamalarda ortaya çıkar: algılama/modelleme, depolama (storage), işleme (processing), iletim (transmission), görselleştirme (visualization).

> **Örnek:** Bir daire gerçekte sonsuz noktadan oluşur. Onu 8 köşeli çokgenle (ayrık) yaklaşık gösterirsen az veri harcarsın ama "köşeli" görünür; 1000 köşe verirsen pürüzsüz ama ağırdır.

### ✅ Ana Çıkarım (Bölüm 0)
1. 3D hattı: **Sensing/Modeling → Representation → (Coding) → Rendering → Display.**
2. Her 3D temsil **ayrık bir yaklaşımdır**; doğruluk ile veri boyutu arasında denge kurulur.
3. Temsil ailesi: **model-based**, **image-based**, **hybrid**, **implicit**.

### 🎯 Sınav Odağı (Bölüm 0)
- 3D pipeline'ın aşamalarını sıralayabil.
- Model-based vs image-based farkını bir cümleyle söyle.
- "Neden ayrık temsil?" → bilgisayarlar sonlu veriyle çalışır; doğruluk/boyut takası.
- Outside-in (dışarıdan) vs inside-out (içeriden, 360°) ayrımı.

---

# 1. 2D Veri: Raster ve Vektör Grafik (Slayt 9–19)

3D'yi anlamadan önce 2D görüntünün nasıl saklandığını bilmek gerekir; çünkü **sonuçta her şey 2D ekrana basılır.**

## Slayt 10 — 2D Bilgisayar Grafiği

- Çoğu ekran **hâlâ kesinlikle 2 boyutludur**. Günlük iletişimde saf 2D kullanırız: metin, çizim, resim, fotoğraf, video, baskı.
- Yani **3D veriyi bir şekilde 2D'ye dönüştürmek zorundayız** (bkz. Bölüm 3, izdüşüm).

## Slayt 11 — Raster 2D Grafik

**Raster graphics (Raster grafik / Bitmap):** 2D düzenli bir ızgarada (regular grid) dizilmiş piksellerin 2D dizisinden oluşan dijital görüntü.

**Pixel (Piksel):** Raster görüntünün en küçük birimi; ekrandaki aktif bir hücreye karşılık gelir ve ona **ışık şiddetini gösteren sayısal bir değer** atanır.

Önemli noktalar:
- **Basit ve yaygın.**
- **Çoğu ekranın grafik gösterebilmesinin tek yolu** budur.
- **Diğer tüm grafik türleri raster'a çevrilmek zorundadır.** Bu işleme **rendering** denir (derste daha sonra işlenecek).

## Slayt 12 — Çözünürlük (Image Resolution)

**Image resolution (Görüntü çözünürlüğü):** Belirli bir fiziksel alana sığan piksel sayısı.

| Ölçü | Kısaltma | Anlamı | Tipik değer |
|---|---|---|---|
| **Dots Per Inch (İnç başına nokta)** | DPI | **Baskı** çözünürlüğü | ~300 DPI |
| **Pixels Per Inch (İnç başına piksel)** | PPI | **Ekran** çözünürlüğü | 42" HDTV: ~20 PPI; masaüstü monitör: 72 PPI; mobil: 300+ PPI |

⚠️ **"Resolution in PPI vs Pixels!"** (slayt uyarısı): **Çözünürlük (PPI) ≠ piksel sayısı.** Piksel sayısı toplam adettir (ör. 1920×1080); PPI ise bunun *fiziksel boyuta bölünmüş* halidir. Aynı 1920×1080 görüntü küçük ekranda yüksek PPI, büyük ekranda düşük PPI olur.

**"Kaç PPI yeterli?"** Cevap insan gözünün **görme keskinliği (visual acuity)** ile gelir:
- Normal görme ≈ **30 CPD** (**Cycles Per Degree**, derece başına çevrim) ≈ **60 PPD** (**Pixels Per Degree**, derece başına piksel).
- 🔎 Neden 30 → 60? Bir "çevrim" (cycle) = bir açık + bir koyu çizgi = en az **2 piksel**. Dolayısıyla 30 CPD'yi göstermek için derece başına 60 piksel gerekir (Nyquist örnekleme teoremi mantığı).
- Sonuç: Ekranı uzaktan izliyorsan (TV) düşük PPI yeter; yakından bakıyorsan (telefon) yüksek PPI gerekir. İşte bu yüzden **PPI tek başına anlamsızdır, izleme mesafesiyle birlikte düşünülür.**

## Slayt 13 — Piksel Derinliği (Pixel Depth)

Piksel değerleri genelde **tamsayıdır** → bu bir **quantization (nicemleme)** işlemidir.

**Pixel depth (Piksel derinliği / bit derinliği):** Tüm olası piksel değerlerini kodlamak için gereken bit sayısı.

**Formül:** n bit → **2ⁿ** farklı değer.

| Bit | Değer sayısı | Örnek |
|---|---|---|
| 1 bit | 2 | Siyah-beyaz |
| 2 bit | 4 | 4 gri seviye |
| 4 bit | 16 | |
| 8 bit | 256 | Standart gri/renk kanalı |
| 16 bit | 65 536 | Tıbbi/HDR görüntüler |

Slayttaki 1-bit, 2-bit, 8-bit resimleri aynı fotoğrafın giderek daha pürüzsüz tonlarını gösterir: **bit arttıkça ton geçişleri yumuşar, banding (bantlanma) azalır.**

## Slayt 14 — Renk Kanalları (Color Channels)

- **Grayscale (Gri tonlamalı):** **Tek bir matris**; her piksel toplam (ortalama) ışık yoğunluğu.
- **Color image (Renkli görüntü):** Temel renklerin yoğunluk kanalları: **Red (Kırmızı), Green (Yeşil), Blue (Mavi) = RGB** → 3 matris.

> **Örnek (hesap):** Full HD (1920×1080) RGB, 8 bit/kanal bir görüntü:
> 1920 × 1080 = 2 073 600 piksel × 3 kanal × 1 bayt = **6 220 800 bayt ≈ 5,9 MB** (sıkıştırılmamış).
> Tek kanallı gri olsa ≈ 2 MB. Ve 30 fps video için saniyede ≈ 187 MB → **sıkıştırma (coding) neden şart, işte bu.**

## Slayt 15 & 16 — Vektör Grafik (Vector Graphics)

**Vector graphics (Vektör grafik):** Görüntünün, **matematiksel formüllerle tanımlanmış/ilişkilendirilmiş elemanlar hiyerarşisi** olarak saklanması. Elemanların özellikleri (**attributes**) vardır: konum (position), boyut (size), dönme (rotation), renk (color), çizgi kalınlığı (line width)...

Slayttaki örnek: **Circle** (daire) → X=250 mm, Y=150 mm, r=50 mm; **Fill** (dolgu): solid, Color="Yellow"; **Outline** (kenar): Width=1 mm.

Yani 1 milyon pikselin yerine sadece birkaç sayı saklanır.

**Uygulamalar (Slayt 16):**
- Teknik çizimler (**CAD**)
- Tipografi: **Yazı tipleri (fonts) neredeyse her zaman vektördür**
- İllüstrasyonlar, grafikler, şemalar (graphs, charts, plots)
- 📌 *Pratik ipucu (slaytta):* Makale/raporlarda şekilleri mümkün olduğunca **vektör** formatta (SVG, PDF) kullan.

## Slayt 17 — Vektör vs Raster

| Özellik | Vector (Vektör) | Raster |
|---|---|---|
| Ölçekleme | **Çözünürlükten bağımsız (scalable)**; büyütünce keskin kalır | **Çözünürlüğe bağımlı**; büyütmek için *resampling* (yeniden örnekleme) gerekir, bulanıklaşır/bloklaşır |
| Düzenleme | Daha kolay (eleman seçip değiştirirsin) | Zor |
| Fotoğraf | Temsil edemez/etmesi zor | **Fotoğrafı temsil etmenin tek yolu** |
| Ekranda gösterme | Önce raster'a çevrilmeli | **Monitörde göstermenin tek yolu** |

## Slayt 18 & 19 — Dönüşüm (Conversion)

- **Rasterization (Rasterleştirme):** Vektör → raster. **Kolay** yön (formülü piksellere "çiz"). Rendering'in temeli.
- **Vectorization (Vektörleştirme):** Raster → vektör. **Zor** yön (pikselden "şekil/formül" çıkarmak gerekir; bilgi yorumlanır).
- Slayt sorusu: *"Hangi yön daha kolay?"* → **Rasterization.**
- Slayt 19'daki örnek (Kopf & Lischinski, "Depixelizing Pixel Art"): Piksel sanatını (pixel art) akıllı algoritmayla vektör şekillere dönüştürür; zor ama mümkün.

> 🔎 **Benzetme:** Vektör = *yemek tarifi*, raster = *pişmiş yemeğin fotoğrafı*. Tariften yemeği yapmak (rasterization) kolaydır; fotoğraftan tarifi çıkarmak (vectorization) zordur.

### ✅ Ana Çıkarım (Bölüm 1)
1. Ekranlar raster çalışır → **her grafik sonunda raster'a çevrilir (rendering/rasterization)**.
2. Raster = piksel dizisi; kalite = **çözünürlük + piksel derinliği + kanal sayısı**. Vektör = formül + özellik; ölçeklenebilir.
3. Piksel derinliği: **n bit → 2ⁿ seviye.**

### 🎯 Sınav Odağı (Bölüm 1)
- Raster ve vector tanımları + karşılaştırma tablosu (**çok klasik soru**).
- DPI vs PPI; PPI ≠ piksel sayısı.
- 30 CPD ≈ 60 PPD ilişkisi.
- 8 bit = 256, 16 bit = 65536.
- Rasterization mı vectorization mı kolay? → Rasterization.
- Mini hesap: görüntü boyutu = genişlik × yükseklik × kanal × bit/8.

---

# 2. 3D Uzayda Bir Nokta: Dönüşümler (Slayt 20–42)

Burası dersin **matematiksel çekirdeği**. Tüm 3D grafik, kameralar, point cloud birleştirme bu dönüşümlere dayanır.

## Slayt 21 & 22 — 3D Uzayda Bir Nokta

3D uzayda bir nokta, **koordinat sistemi (coordinate system)** seçilince 3 sayıyla (x₀, y₀, z₀) belirlenir. Bunu bir **sütun vektörü (column vector)** olarak yazarız:

```
        ┌ x₀ ┐
p₀  =   │ y₀ │
        └ z₀ ┘
```

Slayttaki eksenler: x (sağ), y (yukarı), z (ekrana/bize doğru). 🔎 Eksen yönleri kütüphaneye göre değişir (sağ-el / sol-el koordinat sistemi); soruda hangisinin kullanıldığına dikkat et.

## Slayt 23 — Öteleme (Translation)

**Translation (Öteleme):** Noktanın şeklini/yönünü değiştirmeden **kaydırılması**. Her eksendeki kayma miktarı eklenir:

```
 ┌ xₙ ┐   ┌ x₀ ┐   ┌ tx ┐
 │ yₙ │ = │ y₀ │ + │ ty │        yani   pₙ = p₀ + t
 └ zₙ ┘   └ z₀ ┘   └ tz ┘
```

- p₀ = eski nokta ("old"), pₙ = yeni nokta ("new"), **t = öteleme vektörü**.
- **Adım adım:** xₙ = x₀ + tx, yₙ = y₀ + ty, zₙ = z₀ + tz.

> **Örnek:** p₀ = (1, 2, 3), t = (4, 0, −1) → pₙ = (5, 2, 2).

## Slayt 24–27 — 2D'de Dönme (Rotation) ve Türetimi (Derivation)

Slayt 24'te 3D dönme için "?" ile bir matris sorulur; cevabı bulmak için önce **2D dönmeyi** türetir.

**Kurulum (Slayt 25):** Orijinden uzaklığı **r** olan "eski" nokta, x ekseniyle α açısı yapsın:

```
x₀ = r cos α
y₀ = r sin α
```

Bu noktayı orijin etrafında **β** kadar döndürürsek açısı α+β olur, r değişmez (dönme uzaklığı korur):

```
xₙ = r cos(α + β)
yₙ = r sin(α + β)
```

**Adım adım açılım (Slayt 26) — toplam formülleri kullanılır:**
- cos(α+β) = cos α cos β − sin α sin β
- sin(α+β) = sin α cos β + cos α sin β

1. xₙ = r (cos α cos β − sin α sin β)
2. xₙ = **r cos α** · cos β − **r sin α** · sin β
3. r cos α = x₀ ve r sin α = y₀ yerine koy → **xₙ = x₀ cos β − y₀ sin β**
4. Aynı şekilde → **yₙ = y₀ cos β + x₀ sin β** (= x₀ sin β + y₀ cos β)

**Matris biçimi (Slayt 27):**

```
 ┌ xₙ ┐   ┌ cos β   −sin β ┐ ┌ x₀ ┐
 │    │ = │                │ │    │      yani   pₙ = R_z · p₀
 └ yₙ ┘   └ sin β    cos β ┘ └ y₀ ┘
```

**Rotation matrix (Dönme matrisi) R:** Bir noktayı orijin etrafında belirli açıyla döndüren matris.

> **Sayısal örnek:** (1, 0) noktasını β = 90° döndür.
> xₙ = 1·cos90° − 0·sin90° = 0; yₙ = 1·sin90° + 0·cos90° = 1 → **(0, 1)** ✓ (x ekseninden y eksenine).
>
> **Sezgi:** Pozitif β, **saat yönünün tersine (counter-clockwise)** dönmedir. z ekseni etrafında dönerken z koordinatı değişmez; bu yüzden 2D dönme aslında "z etrafında dönme"dir (R_z).

## Slayt 28 — 3D'de Dönme

**Temel fikir:** 3D dönme, **üç eksen etrafındaki 2D dönmelerin bir dizisi (sequence)** olarak ifade edilebilir. Slayttaki bileşik:

```
R = R_z(γ) · R_y(β) · R_x(α)
```

Üç temel matris:

```
          ┌ 1     0       0    ┐        ┌  cos β   0   sin β ┐        ┌ cos γ  −sin γ  0 ┐
R_x(α) =  │ 0   cos α  −sin α  │ R_y(β)=│    0     1     0   │ R_z(γ)=│ sin γ   cos γ  0 │
          └ 0   sin α   cos α  ┘        └ −sin β   0   cos β ┘        └   0       0    1 ┘
```

**Nasıl okunur?**
- **R_x:** x koordinatı sabit (ilk satır/sütun 1,0,0); y–z düzleminde dönme.
- **R_y:** y sabit; x–z düzleminde dönme (⚠️ işaretlerin R_x ve R_z'ye göre yer değiştirdiğine dikkat: −sin β sol altta).
- **R_z:** z sabit; x–y düzleminde dönme (2D dönme matrisinin 3×3'e genişletilmişi).
- α, β, γ: sırasıyla x, y, z eksenleri etrafındaki açılar (**Euler açıları**).

**Çarpma sırası önemlidir:** R = R_z R_y R_x, matris çarpımı **değişmeli (commutative) değildir**. Vektöre uygulanırken **en sağdaki matris önce** uygulanır (önce x, sonra y, sonra z etrafında).

> 🔎 **Örnek:** Telefonu önce 90° x etrafında, sonra 90° y etrafında çevirmek ile önce y sonra x etrafında çevirmek **farklı** son yönelim verir. Bunu elindeki telefonla dene!

**Önemli özellik (slaytta "Note"):**

```
R^T = R^(-1)       (R ortogonaldır)
```

- **Orthogonal matrix (Ortogonal matris):** Sütunları birbirine dik ve birim uzunlukta olan matris; ters matrisi = **devriği (transpose)**.
- Neden önemli? Ters almak (hesaplaması pahalı) yerine sadece **devriğini** alırsın (bedava).
- Ek bilgi (🔎 + Slayt 61'de geçer): geçerli bir dönme matrisinde **det(R) = +1** olur. det = −1 ise bu bir **yansıma (reflection)**'dır, dönme değildir.

## Slayt 29 — Dönme + Öteleme Birleşimi

**Rigid transformation (Katı dönüşüm / rijit dönüşüm):** Dönme + öteleme. Şekli/boyutu bozmaz, sadece konum ve yönelimi değiştirir. (Slayt 56'da "rigid transformation" olarak geçecek.)

```
 ┌ xₙ ┐       ┌ x₀ ┐   ┌ tx ┐
 │ yₙ │  = R  │ y₀ │ + │ ty │      yani   pₙ = R p₀ + t
 └ zₙ ┘       └ z₀ ┘   └ tz ┘
```

**Sıra:** Önce **döndür**, sonra **ötele**. (Bu sıra sonraki slaytlarda hayati olacak.)

> **Sayısal örnek:** R = R_z(90°), t = (1, 2, 3), p₀ = (1, 0, 0).
> Adım 1 (dönme): R p₀ = (0, 1, 0).
> Adım 2 (öteleme): (0, 1, 0) + (1, 2, 3) = **(1, 3, 3).**

## Slayt 30–40 — Hareketi Geri Alma (Reversing a Motion)

**Neden gerekir?** A'dan B'ye ölçtün ama B'den A'ya gitmek istiyorsun (ör. bir kameranın pozu ölçüldü, dünyaya göre nesneyi bulmak için tersi lazım).

**Ayrı ayrı geri alma (Slayt 30):**
- **Öteleme geri alma:** İşareti ters çevir: x + t − t = x.
- **Dönme geri alma:** Matrisin tersi: R R⁻¹ x = I x = x. R ortogonal olduğundan **R⁻¹ = Rᵀ**.

**Klasik tuzak (Slayt 31–37):** Hareket = "z etrafında 45° dön, sonra x boyunca 1 ötele".
Geri almak için *aynı sırayla* "−45° dön, −1 ötele" yaparsan **yanlış yere** gelirsin (Slayt 37: *"Neden yanlış yere vardık?"*).

**Sayısal gösterim:** Başlangıç noktası (1, 0).
- İleri: 45° dön → (0,707; 0,707). x'te 1 ötele → **(1,707; 0,707).**
- ❌ **Yanlış geri alma** (önce −45° dön): (1,707; 0,707) → (1,707; −0,707); sonra −1 ötele → **(0,707; −0,707)** ≠ (1, 0).
- ✅ **Doğru geri alma (Slayt 38–39):** Önce **−1 ötele** → (0,707; 0,707); sonra **−45° dön** → **(1, 0)** ✓.

**Kural:** Bir dizi işlemi geri almak için **işlemleri ters sırada** ve **her birinin tersiyle** uygula. (Çorap ve ayakkabı: giyerken önce çorap sonra ayakkabı; çıkarırken önce ayakkabı sonra çorap!)

**Formülle türetim (Slayt 40) — adım adım:**

1. İleri hareket: **pₙ = R p₀ + t**
2. t'yi sol tarafa at: pₙ − t = R p₀
3. İki tarafı R⁻¹ ile çarp: p₀ = R⁻¹ (pₙ − t)
4. R ortogonal → R⁻¹ = Rᵀ: **p₀ = Rᵀ (pₙ − t)**
5. Parantezi aç: **p₀ = Rᵀ pₙ − Rᵀ t**
6. Bu, yine "dönme + öteleme" biçimindedir: **p₀ = R_rev pₙ + t_rev**

```
R_rev = Rᵀ
t_rev = −Rᵀ t
```

⚠️ Dikkat: **t_rev = −t değildir!** Çünkü öteleme, dönmeden **sonra** uygulanmıştı; geri alırken ötelemeyi dönmenin "içinden" geçirmek gerekir (−Rᵀ t).

> **Sayısal doğrulama:** Önceki örnek: R = R_z(90°), t = (1, 2, 3), pₙ = (1, 3, 3).
> Rᵀ = [[0, 1, 0], [−1, 0, 0], [0, 0, 1]].
> Rᵀ t = (2, −1, 3) → **t_rev = (−2, 1, −3)**.
> Rᵀ pₙ = (3, −1, 3). p₀ = (3, −1, 3) + (−2, 1, −3) = **(1, 0, 0)** ✓.

## Slayt 41 & 42 — Homojen Koordinatlar (Homogeneous Coordinates): Öteleme de Matris Çarpımı Olsun

**Problem:** Dönme = *çarpma*, öteleme = *toplama*. İkisini ardışık yapmak/ters çevirmek zahmetli.

**Çözüm:** Noktaya **4. bir bileşen "1"** ekle (slayt: *"Add a dimension to the point with a value of 1"*) :

```
 ┌ x₀ ┐              ┌ x₀ ┐
 │ y₀ │              │ y₀ │
 │ z₀ │   →          │ z₀ │
 └    ┘              └ 1  ┘
```

Matrisi de 4×4 yap (kare olması için alta bir satır eklenir: [0 0 0 1]):

```
 ┌ xₙ ┐   ┌          │    ┐ ┌ x₀ ┐
 │ yₙ │   │  R(3×3)  │ t  │ │ y₀ │
 │ zₙ │ = │──────────┼────│ │ z₀ │  =  T · (x₀, y₀, z₀, 1)ᵀ
 └ 1  ┘   │ 0  0  0  │ 1  │ └ 1  ┘
           └          │    ┘
```

**Neden çalışır?** Üst satırlar: R·p₀ + t·1 = R p₀ + t ✓. Alt satır: 0·x + 0·y + 0·z + 1·1 = 1 ✓ (4. bileşen 1 kalır).

Faydaları:
- Öteleme **artık matris çarpımı** → birden çok dönüşüm tek bir matrise çarpılıp birleştirilebilir (T₃ T₂ T₁).
- Slayttaki not: *"No other reason than convenience"* → Başka bir sebep yok, **kolaylık** için.
- **Geri alma:** T'yi **tersle** (T⁻¹). ⚠️ T artık **ortogonal değildir**, yani T⁻¹ ≠ Tᵀ. Tersi bloklu formülle hesaplanır: T⁻¹ = [[Rᵀ, −Rᵀt],[0, 1]] (Slayt 40'ta bulduğumuzla aynı).

> 🔎 **Bağlantı:** Bilgisayar grafiğinde (OpenGL/DirectX) her şey 4×4 matrislerle yapılır; bu yüzden homojen koordinatlar standarttır.

### ✅ Ana Çıkarım (Bölüm 2)
1. **Katı dönüşüm:** pₙ = R p₀ + t. (Önce döndür, sonra ötele.)
2. R ortogonal: **R⁻¹ = Rᵀ**, det R = 1.
3. Ters dönüşüm: **R_rev = Rᵀ, t_rev = −Rᵀ t.** (Sadece "−t" değil!)
4. Homojen koordinatlarla (4×4 T matrisi) dönme + öteleme **tek çarpım** olur; T⁻¹ ≠ Tᵀ.
5. 3D dönme = **R_z R_y R_x**; sıra önemli.

### 🎯 Sınav Odağı (Bölüm 2)
- **2D dönme matrisini türetmek** (toplam formülleriyle) – slayt bunu adım adım gösterdiği için sınavda çıkabilir.
- R_x, R_y, R_z matrislerini yazabilmek.
- "Hareketi neden aynı sırayla ters çevirince yanlış yere varırız?" → dönüşümler değişmeli değil; **ters sırada** uygulanmalı.
- **R_rev = Rᵀ, t_rev = −Rᵀt** türetimi.
- Homojen koordinatın amacı ve 4×4 yapısı.
- R'nin özellikleri: ortogonal, Rᵀ = R⁻¹, det = +1.

---

# 3. 3D'den 2D'ye: İzdüşüm ve Pinhole Kamera (Slayt 43–51)

## Slayt 43 — Neden İzdüşüm?

Ekranlar (çoğunlukla) 2D'dir. 3D bir temsilden görüntü elde etmek için **projections (izdüşümler)** gerekir.

**Projection (İzdüşüm):** 3D noktaları 2D düzleme eşleyen dönüşüm. (**Many-to-one / çoktan-teke**: derinlik bilgisi kaybolur.)

## Slayt 44 — Ortografik İzdüşüm (Orthographic Projection)

**Orthographic projection (Ortografik izdüşüm):** **Bir boyutu atarsın.** Örneğin z'yi atarsan:

```
 ┌ x ┐   ┌ 1 0 0 ┐ ┌ x₀ ┐
 │   │ = │       │ │ y₀ │      yani   (x, y, z) → (x, y)
 └ y ┘   └ 0 1 0 ┘ └ z₀ ┘
```

- Uzaklık ne olursa olsun nesne **aynı boyutta** görünür → **perspektif yoktur**.
- Slayt hatırlatması: *perspektif insanın bir **derinlik ipucudur (depth cue)***. Ortografik görüntüde bu ipucu kaybolur → "yapay/düz" görünür.
- Kullanım: Teknik çizimler (CAD'deki üst/yan/ön görünüm).

## Slayt 45 & 46 — Pinhole Kamera Modeli (Perspektif İzdüşüm)

**Camera obscura / Pinhole camera (İğne deliği kamera):** Merceği olmayan, ışığın küçücük bir delikten geçip karşı yüzeye ters bir görüntü oluşturduğu kamera. **Perspective projection (Perspektif izdüşüm)** üretir.

Gerçek pinhole kameranın özellikleri (Slayt 45):
- **Lens yok.**
- Delik boyutu, **kırınımı (diffraction)** minimize edecek şekilde seçilir (çok küçük delik → kırınım bulanıklığı; çok büyük → geometrik bulanıklık).
- **Uzun pozlama süreleri** (az ışık girer).
- **Neredeyse hiç defocus (odak dışı) bulanıklığı yok** → **sonsuz alan derinliği (~infinite depth of field)**.

**"İdeal" pinhole modeli** (grafikte ve 3D görüntülemede yaygın):
- Lens yok, yalnızca **projeksiyon merkezi (center of projection)**.
- Defocus bulanıklığı yok (sonsuz DoF).
- Kırınım yok.

Slayt 46:
- Sahnedeki bir **nokta → görüntü düzleminde bir nokta**. **Çoktan-teke (many-to-one)** eşleme (aynı ışın üzerindeki tüm noktalar aynı piksele düşer; derinlik kaybolur).
- Görüntüler **mükemmel keskindir**.
- Gerçek kameraya **uygun bir yaklaşıktır**, eğer **diyafram (aperture) küçükse**, yani **f-sayısı (f-number) büyükse** (numerik açıklık küçükse).

**Aperture (Diyafram/Açıklık):** Işığın geçtiği deliğin çapı. **F-number (F-sayısı):** f / (açıklık çapı); büyük f-sayısı = küçük diyafram = derin alan derinliği = pinhole'a yakın davranış.

## Slayt 47–51 — Pinhole Model Denklemi (adım adım)

Şekildeki bileşenler:
- **Center of projection (pinhole) / Projeksiyon merkezi:** Işınların geçtiği nokta (koordinat sisteminin orijini).
- **Optical axis (Optik eksen):** Merkezden geçen, görüntü düzlemine dik eksen (z ekseni).
- **Image plane (Görüntü düzlemi):** Görüntünün oluştuğu düzlem; merkezden **f** uzaklıkta.
- **f = focal length (odak uzaklığı)**.
- **P(x, y, z):** Sahnedeki 3D nokta. **I(u, v):** Görüntü düzlemindeki 2D nokta.

Slayt 50'deki not: Gerçekte görüntü düzlemi pinhole'un **arkasındadır ve görüntü ters çıkar**; ama **işaret karışıklığı olmasın diye** düzlemi pinhole'un **önüne** alırız (ters görüntü oluşmaz).

**Türetim (Slayt 51) — benzer üçgenler:**

1. Yandan bakınca iki **benzer üçgen** oluşur: küçük üçgen (kenarlar: f ve u), büyük üçgen (kenarlar: z ve x).
2. Benzerlikten oran eşit: **u / f = x / z**
3. Her iki tarafı f ile çarp: **u = f · x / z**
4. Aynı mantık y ekseni için: **v = f · y / z**

```
 (u, v) = ( f·x/z ,  f·y/z )
```

**Yorum:**
- **z (derinlik) paydadadır** → nesne uzaklaştıkça (z↑) görüntüsü **küçülür**. **Perspektifin matematiksel özü budur.**
- f artarsa (zoom) görüntü büyür.
- Bölme olduğu için dönüşüm **doğrusal değildir** (non-linear); bu yüzden homojen koordinatlarla 4×4/3×4 matris biçiminde yazılır (🔎 daha sonra).

> **Sayısal örnek:** f = 50 mm, P = (x = 2 m, y = 1 m, z = 10 m).
> u = 50 mm × 2/10 = **10 mm**, v = 50 × 1/10 = **5 mm**.
> Nesneyi z = 20 m'ye uzaklaştırırsak: u = 5 mm, v = 2,5 mm → **uzaklık iki katına çıkınca görüntü yarıya iner.**

### ✅ Ana Çıkarım (Bölüm 3)
1. Ortografik: derinliği at (x,y,z)→(x,y); perspektif yok.
2. Pinhole: **u = f x / z, v = f y / z** (benzer üçgenler).
3. İdeal pinhole: lens yok, kırınım yok, sonsuz DoF, görüntü her yerde keskin.
4. Pinhole projeksiyon **çoktan-teke**; derinlik kaybolur → 3D'yi geri kazanmak için stereo, depth vb. gerekir.

### 🎯 Sınav Odağı (Bölüm 3)
- **u = f·x/z türetimi** (benzer üçgenler) — çok olası.
- Ortografik vs perspektif farkı.
- Pinhole'un varsayımları ve gerçek kameradan farkı (lens, DoF, difraksiyon).
- Küçük diyafram = büyük f-sayısı = pinhole'a yakın.
- Hesap: z iki katına çıkarsa u yarıya iner.

---

# 4. Bilgisayar Grafiği (Model Tabanlı) Temsiller (Slayt 52–76)

## Slayt 52 & 53 — Karmaşık Nesneleri Temsil Etmek

Tek bir noktayı biliyoruz; peki karmaşık bir nesneyi nasıl temsil ederiz? Cevabın ilk basamağı: **Çok sayıda nokta** (many points) → **point cloud**.

---

## 4.1 Nokta Bulutları (Point Clouds) — Slayt 54–61

### Slayt 54 — Tanım

**Point cloud (Nokta bulutu):** Sadece 3D uzaydaki noktalardan (**vertices / köşe noktaları**) oluşan "ham" geometri temsili.

- Noktalar arasında **bağlantı (connectivity) yoktur**.
- Noktalar genellikle nesnenin **yüzeyindedir** (ama hacimsel bilgi de temsil edebilir, ör. tıbbi görüntüler).
- Noktalara **renk** atanabilir.
- 3D tarayıcılardan gelen **ara format** olarak sık kullanılır; sonra birleştirilip **mesh'e** dönüştürülür.

### Slayt 55 — Örnek

Hervanta kampüsü arka bahçesinin lazer taraması: her 3D noktaya bir kamerayla ölçülen renk eşlenmiş.
- **Blind spots (kör noktalar):** Tarayıcının göremediği alanlar (ör. nesnelerin arkası) → boşluklar.
- Yine de nokta yoğunluğu o kadar yüksektir ki gözle **yüzey gibi** görünür.

> 🔎 **Nokta bulutu kaynakları:** LiDAR (arabalarda, telefonlarda), fotogrametri, derinlik kameraları (Kinect/RealSense).

### Slayt 56 – 58 — Point Cloud Registration (Nokta Bulutu Hizalama)

**Problem:** Bir nesneyi iki farklı taraftan ölçtün (CIVIT volumetric capture studio örneği). İki ölçümü nasıl **tek bir modelde birleştirirsin?**

**Registration (Kayıt/Hizalama):** İki 3D ölçüm arasındaki **katı dönüşümü (rigid transformation)** bulmak = **R (dönme) ve t (öteleme)**.

**Matematiksel hedef (Slayt 58):**

```
              N
 argmin    1  Σ  ‖ bᵢ − (R aᵢ + t) ‖²
 R, t      N i=1
```

**Adım adım okuma:**
- **A ve B:** İki nokta bulutu. **aᵢ ve bᵢ:** A ve B'deki **karşılıklı (corresponding)** noktalar (aynı fiziksel noktanın iki ölçümü).
- (R aᵢ + t): A'daki noktayı dönüşümle B'nin koordinat sistemine taşı.
- bᵢ − (R aᵢ + t): Taşınan nokta ile gerçek B noktası arasındaki **hata vektörü**.
- ‖·‖²: Hatanın **kare uzunluğu** (en küçük kareler / least squares).
- (1/N) Σ: Tüm N çiftin **ortalama kare hatası**.
- argmin: Bu hatayı **en küçük yapan R, t**'yi seç.

**Asıl zorluk (slayt sorusu):** *"Hangi noktalar birbirine karşılık gelir?"* — Hangi aᵢ hangi bᵢ ile eşleşiyor bilmiyoruz! Eşleşmeler bilinseydi problem çözülebilir. → **ICP**.

### Slayt 59 — Iterative Closest Point (ICP, İteratif En Yakın Nokta)

**Iterative Closest Point (İteratif En Yakın Nokta):** Nokta bulutu hizalamanın **en popüler (ve en eski)** yöntemlerinden biri. Bir **döngüdür**:

1. **Aday eşleşmeleri tahmin et** (çiftler oluştur).
2. Bu çiftler için aradaki mesafeyi **en aza indiren dönüşümü** bul.
3. Kalan fark ne kadar büyük? (**Yakınsadı mı / converged?**)
   - **Çok büyük** → 1. adıma dön.
   - **Yeterince küçük** → bitti.

> 🔎 **Benzetme:** Karanlıkta iki yap-boz parçasını birleştirmeye çalışıyorsun: "bence şu iki köşe eşleşir" diye tahmin edersin, parçaları buna göre hizalarsın, sonra bakarsın uyuyor mu; uymuyorsa tahmini düzeltip tekrar denersin. ICP'nin zayıflığı: **iyi bir başlangıç tahmini** yoksa yanlış yerel minimuma takılabilir.

### Slayt 60 — Aday Çiftleri Bulmak

- **Nearest neighbor (NN, En yakın komşu):** Diğer bulutta en yakın noktayı eşle. Çalışır ama **verimli/akıllı değil**.
- **Normal shooting (Normal ile atış):** Eşleşme, **yüzey normali** doğrultusunda aranır. (Noktadaki yüzeyi/normali bilmek ve normalin diğer bulutu nerede kestiğini bilmek gerekir.)
- **Sparse feature matching (Seyrek özellik eşleme):** Anahtar noktalar (key points), çizgiler, düzlemler gibi özelliklerle eşleme.

### Slayt 61 — ICP'de Minimizasyon (kapalı form çözüm, adım adım)

Eşleşmeler biliniyorsa en küçük kareler problemi **kapalı formda** çözülür (Arun ve ark., IEEE PAMI, 1987):

1. **Ağırlık merkezlerini (center of mass) hesapla:**
   μₐ = (1/N) Σ aᵢ , μ_b = (1/N) Σ bᵢ
2. **Noktaları merkeze al (centering):** a′ᵢ = aᵢ − μₐ , b′ᵢ = bᵢ − μ_b
   (Böylece öteleme etkisi yok edilir; geriye sadece dönme kalır.)
3. **Çapraz korelasyon (cross-correlation) matrisini kur (3×3):**
   **W = Σᵢ (aᵢ − μₐ)(bᵢ − μ_b)ᵀ**
4. **SVD (Singular Value Decomposition, Tekil Değer Ayrışımı):** **W = U Σ Vᵀ**
5. **Dönme:** **R\* = U Vᵀ**
6. **Öteleme:** **t\* = μₐ − R\* μ_b**

**Varsayım:** det(R\*) = +1 (gerçek bir dönme). det(R\*) = −1 çıkarsa algoritma başarısız olur (yansıma bulmuş olur); çözümü orijinal makalede vardır.

⚠️ **Slayt notu:** Slayt 58'deki hedef bᵢ ≈ R aᵢ + t biçimindeydi, fakat Slayt 61'deki son formüller (R\* = UVᵀ, t\* = μₐ − R\* μ_b) **a ≈ R b + t** yönü içindir (yani B'yi A'ya hizalar). Sınavda "yön" önemli değilse formülleri slaytta yazıldığı gibi ezberle; mantığı bil: **önce merkezle → R'yi SVD ile bul → t'yi ağırlık merkezlerinden bul.**

> **Sezgi:** Eşleşmeler doğruysa iki bulutun **ağırlık merkezleri** birbirine karşılık gelir; öteleme farkı budur. Merkezleri çakıştırınca iki bulut sadece **döndürülerek** üst üste gelir; en iyi dönmeyi SVD verir.

### ✅ Ana Çıkarım (4.1)
1. Point cloud = bağlantısız 3D noktalar (+ renk); tarayıcıların ham çıktısı; veri ağır.
2. **Registration** = iki bulut arasındaki R ve t'yi bulmak.
3. **ICP** = eşleştir → dönüşümü bul → yakınsadı mı? → tekrarla.
4. Eşleşmeler biliniyorsa: **merkezle → W → SVD → R = UVᵀ → t = μₐ − Rμ_b.**

### 🎯 Sınav Odağı (4.1)
- Point cloud tanımı, avantaj/dezavantajı (basit ama ağır, bağlantı yok, kör noktalar).
- ICP'nin 3 adımı ve neden "iteratif" olduğu.
- NN vs normal shooting vs feature matching.
- SVD adımlarını sıralamak (merkezleme, W, SVD, R, t).
- "det = −1 olursa ne olur?" → Algoritma başarısız (yansıma).

---

## 4.2 Poligon Ağı (Polygon Mesh) — Slayt 62–70

### Slayt 62 & 63 — Daha Az Nokta, Daha Çok Bağlantı

- Point cloud'lar **veri bakımından ağırdır** → daha verimli temsil lazım: **daha az nokta, daha çok bağlantı (connectivity)**.
- Çözüm: Sahneyi **analitik** (matematiksel) tanımlamak. Üç aile:
  - **Polygonal mesh** (3D grafikte en yaygın)
  - **Volumetric (Hacimsel):** Voxel'ler (3D pikseller)
  - **Implicit (Örtük):** Signed distance function, parametrik modeller vb.

### Slayt 64 — 3D Nesne

**3D object (3D nesne):** Şunları tanımlayan bir **eleman hiyerarşisi**:
- **Geometri:** konum (position), boyut (size), şekil (shape), yönelim (orientation).
- **Görünüm (appearance):** renk (color), doku (texture) vb.

> Bu, 2D vektör grafikteki "nesne + özellik" mantığının 3D hâlidir.

### Slayt 65 & 66 — Tanımlar

- **Vertex (Köşe noktası):** 3D uzayda bir nokta (point cloud'daki nokta ile aynı).
- **Polygon (Çokgen):** Kapalı bir yol (closed path) ile sınırlanmış **düzlem**. En sık: **üçgen (triangle)**.
- **Mesh (Ağ):** Bir nesnenin **yüzeyini**, bir dizi çokgenle tanımlayan temsil.

**Neden üçgen?** 🔎 Üç nokta her zaman **tek bir düzlem** belirler (düzlemsel olma garantisi), GPU'lar üçgen çizmek için optimize edilmiştir, her çokgen üçgenlere bölünebilir.

**Veri yapısı (🔎 bilmen faydalı):** Mesh iki listeyle saklanır:
- **Vertex listesi:** [(x₁,y₁,z₁), (x₂,y₂,z₂), ...]
- **Face (yüz) listesi:** Her yüz, köşe **indekslerini** tutar, ör. (1, 2, 3) → 1., 2., 3. köşelerden oluşan üçgen.
Böylece ortak köşeler tekrar saklanmaz → point cloud'dan daha verimli.

### Slayt 67 — Renk

Nesne yalnızca **uzaysal olarak (şekil)** değil **yoğunluk/renk bakımından da ayrıklaştırılır**: köşelere veya yüzlere renk verilir (Gao ve ark. şekli).

### Slayt 68 — Doku (Texture)

**Problem:** Mesh **şekli** iyi temsil eder ama **yüzey detaylarını** değil. Kum veya ahşap yüzeyi renkli üçgenlerle temsil etmek için **muazzam sayıda** poligon gerekir (point cloud'daki sorun gibi).

**Çözüm — Texture (Doku):** Yüzey detaylarını **yardımcı bir raster görüntüyle** temsil etmek; bu görüntü mesh yüzeyine **kaplanır (texture mapping)**.

Dokular sadece renk taşımaz; şunları da temsil edebilir:
- Yansıtıcılık (reflectivity)
- Pürüzlülük (coarseness/roughness)
- **Mikro yüzeylerin normalleri** (normal map) vb.

> **Örnek:** Düz bir küp (12 üçgen) + tuğla fotoğrafı dokusu = tuğla duvar gibi görünür. Aynı detayı üçgenle yapsan milyonlarca üçgen gerekir. (Slayttaki kaşık örneği: basit şekil + doku.)

### Slayt 69 & 70 — Ayrıntı Düzeyi (Level of Detail, LoD)

**Level of Detail (LoD, Ayrıntı düzeyi):** Mesh'in gerçek yüzeye ne kadar sadık olduğu / kullanılan poligon sayısı.

Mesh'ler gerçek yüzeylerin **sonlu sayıda poligonla yaklaşık temsilidir (örnekleme/sampling)**. **Poligon sayısı arttıkça:**
- ✅ Daha iyi yaklaşım, yüksek detay
- ❌ Hesaplama (computing) daha ağır
- ❌ Depolama alanı daha çok

Slayt 70:
- Her üçgenin ekrana çizilmesi hesaplama ister.
- **Yüksek detay her zaman gerekmez.** Nesnenin izleyiciye **uzaklığı** önemlidir (**görsel keskinlik / visual acuity ve görsel açı** — Bölüm 1'deki PPD fikri): uzaktaki nesnenin ince detayı gözün çözemeyeceği kadar küçüktür.
- **Dinamik LoD:** Uzaklığa göre detay düzeyini değiştir → **"Çaba, gerçekten önem taşıdığı yere harcanır."**

> **Örnek (oyunlar):** Yakındaki ağaç 50 000 üçgen; 500 m ötedeki ağaç 200 üçgen. Gözünüz fark etmez ama GPU yükü çok azalır.

### ✅ Ana Çıkarım (4.2)
1. Mesh = **vertex + polygon (genelde üçgen)**; yüzey temsili.
2. **Doku** ince yüzey detayını az veriyle sağlar.
3. **LoD:** Poligon ↑ → kalite ↑ ama hesap ve depolama ↑. Uzaktakine az detay.

### 🎯 Sınav Odağı (4.2)
- Vertex, polygon, mesh, texture, LoD tanımları.
- "Neden texture kullanırız?" → mesh'in yüzey ayrıntısını verimsiz temsil etmesi.
- "Poligon sayısı arttıkça ne olur?" (artı/eksi).
- Dinamik LoD'nin mantığı (visual acuity bağlantısı).

---

## 4.3 Hacimsel (Volumetric) Temsil — Slayt 71

**Volumetric representation (Hacimsel temsil):** Sahne **voxel**'lerle (3D pikseller) temsil edilir.

**Voxel (Voksel):** "Volume pixel"; 3D ızgaradaki küçük bir küp hücre. 2D'de piksel ne ise 3D'de voxel odur.

**Kullanım alanları:**
- Tıbbi görüntüleme (**CT taraması**) — içerideki yapı önemlidir.
- Yıkılabilir veya katmanlı nesneler (**Minecraft**).

**Dezavantajı: Çok bellek tüketir**
- Çözünürlük, bellek bitmeden önce sınırlıdır.
- Slayt hesabı: **1 m³'ü 1 mm çözünürlükte** → 1000 × 1000 × 1000 = 10⁹ voxel → **~1 GB** (yalnız geometri için; voxel başına 1 bayt varsayımıyla). 🔎 Voxel başına 1 **bit** (dolu/boş) olursa 10⁹ bit ≈ 125 MB.
- **Octree** gibi yapılarla uzay bölünüp azaltılabilir (boş bölgeler tek düğüm), ama **hesaplama karmaşıklığı** artar.

> **Octree (Sekizli ağaç):** Küpü 8 alt küpe böler; boş/homojen alt küpleri bölmez. Kalabalık yerlere detay, boş yerlere az veri.

**Görüntüleme:** **Volume rendering** (hacim çizimi) kullanılır, **ray tracing** yerine (ışın izleme yüzeyi bulur; hacimde ışın boyunca örnek toplanır).

> 🔎 **Karşılaştırma örneği:** Boş bir odayı düşün: mesh sadece 4 duvar+tavan+zemin = ~12 üçgen. Voxel ile 1000³ hücreyi boş da olsa saklarsın! Voxel "içi de dolu" bilgiyi tutar (ör. beyin içindeki tümör), mesh yalnızca kabuğu.

### ✅ Ana Çıkarım (4.3)
- Voxel = 3D piksel. İçi/hacmi temsil eder (CT, Minecraft). **Bellek maliyeti küp kuralıyla (N³) büyür.**

### 🎯 Sınav Odağı (4.3)
- Voxel tanımı; bellek hesabı (1 m³ @ 1 mm = 10⁹ voxel); octree ne işe yarar; volume rendering vs ray tracing.

---

## 4.4 Açık (Explicit) vs Örtük (Implicit) Geometri — Slayt 72–76

### Slayt 72 — Karşılaştırma

| | **Explicit (Açık)** | **Implicit (Örtük)** |
|---|---|---|
| Örnekler | Polygon mesh, point cloud, voxel | Parametrik şekiller, **Signed Distance Function** |
| Fikir | Her özellik/detay veride **belirli bir elemanla** temsil edilir; **örneklenmiş sinyal** gibidir | Yüzeyin **nasıl davrandığı bir modelle (fonksiyonla)** tanımlanır; geometri gerektiğinde **hesaplanır/örneklenir** |

Slayttaki benzetme: **f(t) = ¼ sin t** → fonksiyon (örtük/analitik) vs. bu fonksiyonun örneklenmiş noktaları (açık).

> 🔎 **Müzik benzetmesi:** Açık = MP3 dosyası (örneklenmiş değerler). Örtük = nota/formül ("A notasını 440 Hz sinüs olarak çal"): saklaması az, ihtiyaç anında üretilir.

### Slayt 73 — Parametrik Şekiller (Parametric Shapes)

- **Parametrelerden geometri üretir.**
- **Çok kompakt:** Sadece parametreleri saklarsın, geometri **anında (on the fly)** oluşturulur.
- **Örnek: Daire:** **f(x, y) = x² + y² − r²**
  - f(x,y) = 0 → nokta tam daire **üzerinde**.
  - f < 0 → daire **içinde**.
  - f > 0 → daire **dışında**.
  - Tüm daireyi tanımlamak için tek sayı yeter: **r**.

### Slayt 74 & 75 — Signed Distance Function (SDF, İşaretli Uzaklık Fonksiyonu)

**Signed distance function (SDF):** **Hacimsel, örtük** bir geometri temsili. Izgaradaki **her hücre, o hücrenin yüzeye uzaklığını** tutar:
- **Pozitif:** Yüzeyin **önünde** (modelin **dışında**).
- **Negatif:** Yüzeyin **arkasında** (modelin **içinde**).
- **Yüzey** = mesafe fonksiyonunun **sıfır geçişi (zero crossing)**, yani değerin 0 olduğu yer — **örtük** olarak saklanır.

Slayt 75'teki sayı ızgarası bir mesh'in SDF karşılığıdır: soldaki sütunlar pozitif (2, 1), ortada 0'lar çapraz bir hat oluşturur (yüzey), sağ taraf negatif (−1, −2, −3, −4).

> **Mini örnek:** Bir satırda `2 1 0 −1 −2` → soldan sağa giderken yüzeyden 2 hücre dışarıdayız, 1 hücre, tam yüzeydeyiz (0), sonra içeriye giriyoruz. **İşaret değiştiği yerde yüzey vardır.** (Yüzeyin ızgara hücrelerinin arasında kalması durumunda iki komşu hücreyi **enterpole** ederek sıfırı buluruz → alt-voxel (sub-voxel) hassasiyeti.)

### Slayt 76 — SDF'nin Artıları/Eksileri ve Ray Marching

- **Ray marching (sphere tracing):** Işın boyunca ilerlerken **SDF değeri kadar** güvenle adım atılır (o kadar yakınında yüzey yok demektir). **SDF(pᵢ) < eşik** olduğunda **dur** → yüzeye ulaşıldı. Böylece **volume rendering** yapılır. (Slayttaki görsel: GPU Gems 2.)
- ❌ **Dezavantaj: Çok fazla depolama.** Slayta göre: 1000×1000×1000 hücre, tek duyarlıklı float (32 bit) → **32** (bkz. aşağıdaki not); artık **hücre başına 1 bit yetmez**.
- ✅ **Avantaj: Birleştirmesi kolay.** İki SDF'nin birleşimi = **hücre bazında ortalamalarıdır** (cell-wise average). (Örn. iki farklı ölçümden gelen SDF'yi ortalayarak gürültüyü azaltıp birleştirirsin.)

⚠️ **Sayısal not (slayttaki hesap tutarlılığı):** 1000³ hücre × 32 bit = 32 × 10⁹ bit = **32 Gbit = 4 GB**. Slayt "32GB" der; bu, "32 bit/hücre" ifadesinin bayta çevrilmeden yazılması gibi görünüyor. Ayrıca slayt hem "~50 cm küp @ 1 mm" der, oysa 1000 hücre × 1 mm = **1 m** kenar eder (Slayt 71'deki 1 m³ ile uyumlu). **Sınavda slaytta yazan değeri bilmek gerekebilir; ama mantığı doğru kur:** voxel/hücre sayısı × hücre başına bit ÷ 8 = bayt. SDF'nin voxel'e göre **32 kat** daha fazla bit (1 bit → 32 bit) gerektirdiği asıl mesajdır.

### ✅ Ana Çıkarım (4.4)
1. **Explicit** = elemanları tek tek sakla (mesh, point cloud, voxel); **Implicit** = formül/model sakla, gerektiğinde üret.
2. **Parametrik:** çok kompakt (daire için sadece r).
3. **SDF:** her hücre = işaretli uzaklık; **yüzey = sıfır geçişi**; + dışarıda, − içeride; birleştirmesi kolay (ortalama), ama bellek ağır.

### 🎯 Sınav Odağı (4.4)
- Explicit vs implicit farkı + örnekler.
- SDF'de işaret kuralı ve yüzeyin nerede olduğu (**zero crossing**).
- Daire için f(x,y) = x² + y² − r² ve iç/dış yorumu.
- SDF avantajı (merge = ortalama) ve dezavantajı (bellek).
- Ray marching durma koşulu.

---

# 5. Görüntü Tabanlı (Image-Based) Temsiller (Slayt 77–97)

## 5.1 Görüntü vs Geometri Dengesi — Slayt 78 & 79

Slayt 78'in başlığı: **"Image vs. geometry"**. Temsil seçimi bir **spektrumdur**:

```
 Daha çok geometri (Daha az görüntü)  ◀──────────────▶  Daha az geometri (Daha çok görüntü)

 Explicit geometry        Implicit geometry              No geometry
 ─────────────────        ─────────────────              ───────────
 • Doku kaplı/renkli      • Geometri (derinlik)          • Örn. light field
   poligon mesh             tam/doğrudan mevcut değil    • Yeterince yoğunsa
 • Görüntü(ler)+          • Yazılı değil; yazışmalar       tam bir temsil
   derinlik(ler)            (correspondences) ile
   (3D warping)             dolaylı hesaplanır/kullanılır
                          • Örn. görünüm interpolasyonu
                            (view interpolation)
```

- **Sol uç:** Geometri açık (explicit). Az görüntü yeter (ör. mesh + doku).
- **Orta:** Geometri **örtüktür**; doğrudan elde yoktur, **görüntüler arasındaki eşleşmelerden** (correspondences) dolaylı kullanılır (ör. ara görünüm üretimi).
- **Sağ uç:** **Hiç geometri yok**, sadece çok sayıda görüntü (light field). Görüntüler **yeterince yoğunsa tam bir temsil** olur.
- (Shum ve ark., "A Review of Image-Based Rendering Techniques" kaynaklı.)

Slayttaki iki ipucu sorusu (3D hattı şemasıyla):
- *"Ne gösterilebilir?"* (ekran/render tarafı)
- *"Algılama/modelleme ve işleme kısıtları neler?"* (kaynak tarafı)

> 🔎 **Temel takas:** Geometri ağır model/hesaplama ister ama az görüntü yeter; görüntü tabanlı yaklaşımda model basit, ama **çok görüntü (veri)** gerekir.

## Slayt 79 — Görüntü Tabanlı Formatlar Haritası

- **Saf stereo (pure stereo) formatları:** Simulcast, interleaved stereo, asymmetric (mixed-resolution) stereo
- **Multi-view**
- **Derinlik destekli (depth-assisted):** View + depth, Multi-view + multi-depth
- **Light field**
- **360 video**
- **Hologram**

---

## 5.2 Stereo Formatları — Slayt 80–87

### Slayt 80 & 81 — Stereo Çifti (Stereo Pair)

**Stereo pair (Stereo çift):** Aynı sahnenin, iki göz mesafesi kadar ayrık iki kameradan (sol/sağ) çekilmiş **iki görüntüsü**.

Slayt 81'deki **"0 disparity"** vurgusu:
**Disparity (Aykırılık / Ayrışıklık):** Aynı 3D noktanın sol ve sağ görüntülerdeki **yatay konum farkı**.
- **Yakın nesne** → büyük disparity; **uzak nesne** → küçük disparity.
- **0 disparity:** Sol ve sağ görüntüde aynı konumdaki nokta → nokta **ekran düzleminde** (zero-parallax plane) algılanır.

> 🔎 **Disparity–Derinlik ilişkisi:** Z = f · B / d (f: odak uzaklığı, B: kameralar arası mesafe = *baseline*, d: disparity). Slayt 88'deki "disparity → depth" dönüşümü budur. Pinhole denklemi u = f x/z'den türetilir: sol ve sağ kameranın u farkı = f·B/z.

Stereo'yu **taşıma/saklama** için farklı yollar vardır:

### Slayt 82 & 83 — Konvansiyonel Stereo (Simulcast)

**Simulcast (Eşzamanlı bağımsız yayın):** İki kanal (sol, sağ) **bağımsız kodlanıp iletilir**.
- ✅ **Basit** — rectification (düzeltme/hizalama) ve renk düzeltmeden sonra ek işlem yok.
- ✅ Mevcut **kodlama ve taşıma altyapısı** kullanılır: MPEG-4 AVC (H.264), H.266 vb. İletim, farklı **paket tanımlayıcıları (PID)** ile **tek bir MPEG-2 transport stream** üzerinden.
- ❌ **Görüntüler arası korelasyon (inter-view correlation) kullanılmaz** (sol-sağ çok benzer olduğu hâlde bu benzerlikten sıkıştırma kazancı yok).
- ❌ **Veriyi ve gerekli bant genişliğini doğrudan ikiye katlar.**

### Slayt 84 — Uzaysal Çoğullama (Spatial Multiplexing, Side-by-Side / Top-Bottom)

Sol ve sağ görüntü **tek bir kareye yan yana** (veya alt alta) sığdırılır; her biri yatayda yarı çözünürlük olur.
- ✅ **Veri miktarını artırmaz** (tek kare boyutu).
- ❌ **Uzaysal çözünürlüğü düşürür** (her göze yarım çözünürlük).

### Slayt 85 — Satır Sıralı Geçmeli (Line-Sequential Interleaving)

Sol ve sağ görüntünün **satırları sırayla iç içe** geçirilir (tek satır sol, çift satır sağ).
- ✅ **Polarize ekranlara hazır** (polarizasyonlu pasif ekran, satır satır farklı polarizasyon).
- ❌ **Sıkıştırma için kötü yapı** (komşu satırlar farklı görüntülerden; uzaysal benzerlik bozulur).

### Slayt 86 — Zamansal Çoğullama (Time Multiplexing)

Sol, sağ, sol, sağ... kareler **zaman içinde sırayla** gösterilir.
- ✅ **Uzaysal çözünürlük korunur.**
- ✅ **Aktif shutter gözlüklü ekranlarla doğrudan uyumlu.**
- ❌ **İki kat kare hızı (frame rate)** gerektirir.

### Slayt 87 — Asimetrik (Karışık Çözünürlüklü) Stereo

İki kanalın **farklı çözünürlüğü** vardır; ikinci kanal düşük çözünürlüktür.
- ✅ İkinci kanalın veri miktarı azalır.
- ❌ Alıcıda **yukarı örnekleme (up-sampling)** adımı gerekir.
- 🧠 **Neden işe yarar?** *İnsan görsel sistemi yüksek frekansları yine algılayabilir (yüksek çözünürlüklü göz sayesinde)* → beyin iki görüntüyü birleştirirken keskinliği yüksek olandan alır (binoküler füzyon).

**Stereo format karşılaştırma tablosu (EZBER):**

| Format | Veri/Bant genişliği | Çözünürlük | Not |
|---|---|---|---|
| **Simulcast** | **2×** | Tam | Basit; inter-view korelasyon kullanılmaz |
| **Spatial multiplexing** | 1× | **Yarıya düşer** | Tek kareye sığar |
| **Line-sequential interleaving** | 1× | Düşer (satır paylaşımı) | Polarize ekran; sıkıştırma için kötü |
| **Time multiplexing** | 1× (kare hızı 2×) | **Tam** | Active shutter gözlük; 2× frame rate |
| **Asymmetric (mixed-resolution)** | 1× < … < 2× | Bir göz düşük | Alıcıda up-sampling |

### ✅ Ana Çıkarım (5.2)
- Stereo = iki görüntü; **disparity** derinlik bilgisini taşır.
- Format seçimi **veri miktarı ↔ çözünürlük ↔ ekran uyumluluğu** takası.

### 🎯 Sınav Odağı (5.2)
- Her stereo formatın **avantaj/dezavantajını** eşleştirme (tabloyu ezberle!).
- Simulcast neden bant genişliğini ikiye katlar?
- Asymmetric stereo neden çalışır?
- Disparity tanımı, 0 disparity anlamı.

---

## 5.3 View + Depth (Görünüm + Derinlik) — Slayt 88–90

### Slayt 88 — Derinlik Haritası (Depth Map)

**Depth map (Derinlik haritası):** Her pikselin **yoğunluk yerine uzaklığı** gösterdiği görüntü.

Özellikleri:
- **Parça parça düzgün (piecewise smooth):** Nesne içinde yavaş değişir.
- **Nesne sınırlarında süreksizlikler (discontinuities)** vardır (ön plan–arka plan geçişinde ani sıçrama).

**Nasıl elde edilir?**
- **Modelleme (CG, sentetik):** Standart rendering işleminde **zaten hazır** gelir (Z-buffer).
- **Algılama (gerçek sahne): zordur.**
  - Renk görüntüsüyle **hizalanmış (kalibre edilmiş) özel derinlik sensörü** (ToF, yapılandırılmış ışık, LiDAR).
  - **Özellik eşleşmeleri** (ör. **stereo matching**) ve **izdüşümler (disparity → depth)**.

### Slayt 89 — View + Depth'in Özellikleri

- ✅ **Yayın dostu (broadcast-friendly)**: Sadece **2 raster görüntü** (renk + derinlik).
- ✅ **MPEG-C Part 3** olarak **standartlaştırılmış**.
- ✅ **Esnek temsil:** Aynı iletim **stereoskopik, multi-view ve geleneksel 2D ekranlarda** gösterilebilir (alıcı farklı bakış açıları **sentezler**).
- ✅ 3D veri için **nispeten düşük ek yük (overhead)**.
- ❌ **Render için hesaplama gerekir** (DIBR – depth-image-based rendering / 3D warping).
- ❌ **Occlusion (örtüşme/kapanma) sorunları:** Yeni bakış açısında **önceden başka nesnenin arkasında kalan** alanlar açığa çıkar; görüntüde bu bilgi **yoktur** (slayttaki "?" işareti) → **delikler (disocclusion holes)**.

### Slayt 90 — Katmanlı View + Depth (Layered View + Depth)

**Çözüm:** Arka planın 2D+Z'sini **ayrı bir katman** olarak gönder.
- Kapanma alanları **geri kazanılabilir**.
- Arka planın sadece **eksik kısmını** göndermek yeterli.
- Karmaşık sahneler için **daha fazla katman**.
- ❌ Daha yüksek hesaplama yükü, ✅ daha fazla esneklik (**Layered Depth Image, LDI** mantığı).

> **Örnek:** Bir ağacın önünde duran kişi. Kamerayı sağa kaydırırsan kişinin arkasında kalan ağaç parçası görünmeli. Sadece "ön katman" varsa orada **delik** olur. Arka plan katmanı varsa delik arkadaki gerçek görüntüyle doldurulur.

### ✅ Ana Çıkarım (5.3)
- **View + depth = renk + derinlik haritası**; kompakt, esnek, standart (MPEG-C Part 3).
- **Ana zayıflık: occlusion/disocclusion** → katmanlı yapı ile çözülür.

### 🎯 Sınav Odağı (5.3)
- Depth map tanımı ve özellikleri (piecewise smooth, süreksizlik).
- CG'de derinlik "hazır", gerçek sahnede "zor" — neden ve nasıl (sensör, stereo matching).
- Artıları/eksileri; **occlusion problemi ve katmanlı çözümü**.

---

## 5.4 Multi-view ve Multi-view + Depth — Slayt 91 & 92

### Slayt 91 — Multi-view (Çok Görünümlü)

**Multi-view (Çok görünümlü):** **Doğrusal (yatay sıra) bir düzende** birden çok kameranın girişini yakalayıp sıkıştırmak (N görünüm).
- **Yüksek fazlalık (redundancy)** → **büyük sıkıştırma potansiyeli** (görünümler birbirine çok benzer).
- **Doğrudan multi-view ekranda** gösterilebilir (örn. **5–9 görünüm**; gözlüksüz 3D ekranlar).
- Stereo'dan farkı: **Doğal olarak hareket paralaksı (motion parallax)** ipucunu da içerir (kafayı oynatınca görünüm değişir) — ama tipik olarak **süreksizdir** (görünümler arası atlama).

**Motion parallax (Hareket paralaksı):** İzleyici hareket edince yakın nesnelerin uzaktakilere göre daha çok kaymasıyla oluşan derinlik ipucu.

### Slayt 92 — Multi-view + Depth

Aynı paralaksı sağlamak için: **N görünüm → M görünüm + derinlik (M < N)**. Aradaki görünümler **interpolasyonla (sentezle)** üretilir. Slayttaki örnek: **N = 5, M = 3** → 5 görünüm yerine 3 görünüm + 3 derinlik haritası taşırsın, kalan 2 görünümü alıcıda sentezlersin.

> **Neden yarar?** Derinlik haritası, ham görünümden daha kolay/ucuz sıkıştırılır; böylece daha az veriyle aynı sayıda görünümü gösterirsin.

### ✅ Ana Çıkarım (5.4)
- Multi-view = N görüntü (yatay) → yüksek redundancy, hareket paralaksı (süreksiz).
- Multi-view + depth = **M < N** görünüm + derinlik, arası interpolasyon.

### 🎯 Sınav Odağı (5.4)
- Stereo'ya göre multi-view'ın eklediği ipucu (motion parallax).
- "N = 5, M = 3" örneği ve mantığı.

---

## 5.5 Light Field (Işık Alanı) — Slayt 93–97

### Slayt 93 — Tanım: Işık, Işınlar Topluluğu

**Plenoptic function (Plenoptik fonksiyon):** Işığın uzaydaki her şeyini tanımlayan en genel fonksiyon:

```
P(x, y, z, θ, φ, λ, t)       → 7 boyutlu
```

- **(x, y, z):** Gözlem konumu
- **(θ, φ):** Bakış/ışın yönü
- **λ:** Dalga boyu (renk)
- **t:** Zaman

**Light field (LF, Işık alanı):** Belirli bir **zaman t** ve **dalga boyu λ** için, nesne/sahnenin **dışbükey zarfının (convex hull) dışındaki** ışığı tanımlayan **4 boyutlu** fonksiyon:

```
L(s, t, u, v)        (iki paralel düzlemle parametrelenmiş)
```

> **7D → 4D nasıl iner?** (1) Zamanı sabitle (statik sahne) −1 boyut → 6D. (2) Dalga boyunu sabitle/kanal kanal işle −1 boyut → 5D. (3) Işık **boş uzayda** (nesne dışında) ışın boyunca **değişmez** (radyans korunur) → bir ışının tüm noktaları aynı değeri taşır, konumun bir boyutu gereksiz → **4D**. Yani 4D = **uzaydaki tüm olası ışınların kümesi**.

Alternatif parametrizasyon: **L(r, t, θ, φ)** (konum + yön).

### Slayt 94 — İki Düzlem Parametrizasyonu (Two-plane parameterization)

Her ışın **iki paralel düzlemi kestiği noktalarla** tanımlanır:
- **(s, t) – kamera düzlemi (camera plane):** Işının geçtiği "bakış noktası/kamera konumu".
- **(u, v) – görüntü düzlemi (image plane):** Işının görüntü düzlemindeki noktası (**piksel**).
- Not: Pinhole modelinde olduğu gibi görüntü düzlemi, bakış noktasının **önüne** alınmıştır.

### Slayt 95 & 96 — Anlamı

- (s, t) düzlemindeki **her bakış noktası bir kamera = bir görüntü** (u, v) verir.
- Örnek: Stanford Light Field Archive (Tarot kartları ve kristal küre): **17 × 17 = 289 görüntü**. Her görüntü, (s, t) düzlemindeki ilgili noktadan yakalanacak bir "görünüm"dür.
- Slayt 96: Bir nokta (s) ekseninde hareket edince (u) ekseninde **kayar** = **disparity**. Light field'ın EPI (epipolar-plane image) yapısında bu kayma bir **eğimli çizgi** olarak görünür; eğim derinliği verir. 🔎 (Yakın nokta → dik/büyük kayma, uzak nokta → neredeyse dikey çizgi.)

### Slayt 97 — Algılama, Veri, Ekran

**Sensing (Algılama):**
- Hareketli kameralar, **kamera dizileri (camera arrays)**, **plenoptik kameralar** (mikrolens dizili).
- **Seyrek örneklenmiş (sparsely sampled)** vs **yoğun örneklenmiş (densely sampled)** light field.

**Veri:**
- **Çok veri.**
- **Tam paralaks (full parallax):** Multi-view genelde **sadece yatay paralaks** verir; light field hem yatay hem **dikey** verir.
- İşleme **hesaplama bakımından ağır**.
- **Yapılı (structured) veri** → **çok iyi sıkıştırılabilir** (görünümler arası yüksek korelasyon).

**Display (Ekran):**
- **Light field display.**
- Stereo'dan farkı: **Doğal olarak düzgün/sürekli hareket paralaksı ve odak (focus) ipuçlarını** içerir (vergence–accommodation conflict'i azaltır).

> 🔎 **Örnek – Işık alanı fotoğraf makinesi (Lytro):** Çekimden *sonra* odak noktasını değiştirebilirsin; çünkü tüm ışınlar kaydedilmiştir.

### ✅ Ana Çıkarım (5.5)
1. Light field = **L(s,t,u,v)** 4D ışın kümesi; **iki düzlem** parametrizasyonu.
2. Görüntülerin **2D ızgarası** (kamera düzlemi) → tam paralaks.
3. Veri çok, ama yapılı ve çok sıkıştırılabilir; **sürekli hareket paralaksı + odak ipuçları** verir.
4. Geometri **yok** (spektrumun "no geometry" ucu), yeterince yoğunsa tam temsil.

### 🎯 Sınav Odağı (5.5)
- Plenoptik fonksiyon (7D) → light field (4D) indirgemesi ve neden.
- (s,t) vs (u,v) hangisi kamera, hangisi görüntü düzlemi.
- Light field vs multi-view farkı (**tam paralaks**).
- Stereo'ya göre ekstra ipuçları (smooth motion parallax + focus cue).
- Sparse vs dense sampling.

---

# 6. 360° Video (Slayt 98–105)

## Slayt 98 & 99 — Neden 360°?

Şimdiye kadar nesneye **dışarıdan** baktık, genelde düzlemsel bir **eyebox** içinde. Peki izleyici **başka yöne bakmak** isterse?

- **Bilgisayar grafiğinde (CG):** Sanal kamerayı **döndürürsün** (VR) ve kafa takibine (head tracking) **senkron, gerçek zamanlı** render edersin.
- **Gerçek sahne yakalamada:** Tüm **olası görünümlerin** (potential views) gösterim sırasında **hazır** olması gerekir → **360° video**.
  - Diğer adları: **omnidirectional video** (çok yönlü), **spherical video** (küresel), **immersive video**.
  - Örnek kamera: **Nokia OZO**.

**360° video:** İzleyicinin merkezde durup **her yöne** bakabildiği, tüm küreyi kapsayan video (inside-out).

## Slayt 100 — Pinhole Model Neden Yetmez?

**Soru:** FoV'u 180°'den büyük bir görüntü nasıl temsil edilir?

Pinhole'da düzlemsel görüntü: u = f x / z.
- **Tipik FoV** (dar/orta açı): düzlem yeterli.
- **FoV → 180°:** Kenarlara giden ışınlar z → 0 olur; u = f x/z → **sonsuza** gider; düzlem **sonsuz büyük** olmalı.
- **180°'den büyük:** Düzlemsel görüntü **imkânsız** (z negatif; ışınlar düzlemi kesmez).
- **Gereken:** Düzlem değil, **küresel** bir temsil.

**Field of View (FoV, Görüş açısı):** Kameranın veya gözün aynı anda kapsadığı açı.

## Slayt 101 & 102 — Küresel Koordinatlar ve Dikdörtgene Sığdırma

- Sezgisel yaklaşım: Görüntüyü **küresel koordinatlarda** tanımla (kutupsal koordinatın 3D'si). **I(u, v)** yerine **I(θ, φ)**; **r koordinatına gerek yok** (yarıçap sabit/önemsiz, sadece yön gerekir).
- **Ama:** Geleneksel video için **devasa bir altyapı** var (kodlama, depolama, yayın/streaming). Bunun hepsi **dikdörtgen** kareler için.
- **Rafine soru:** Küresel 360° görüntüyü **dikdörtgen** olarak nasıl temsil ederiz?
- Benzerlik: **Dünya haritası nasıl yapılır?** (Küreyi düzleme açmak.)
- Slayt 102: 2D'de kolay görünür; 3D'de bir **küre**dir. Küre yüzeyi üzerinde **eşit aralıklı** örnekler almak aslında zordur (küreyi düzgün mozaiklemek mümkün değil; futbol topu/dünya haritası sorunu).

> 🔎 **Bağlantı:** Küreyi bozulmadan düzleme açamazsın (Gauss'un Theorema Egregium'u). Bu yüzden her harita (Mercator, vb.) bir şeyi bozar.

## Slayt 103 & 104 — Equirectangular Projeksiyon

**Equirectangular projection (Eş dikdörtgensel izdüşüm):** **Boylam (longitude = yaw)** ve **enlem (latitude = pitch)** doğrudan **düz çizgilere** (yatay x, dikey y) eşlenir.

- Görüntü genişliği = 360° (yaw), yüksekliği = 180° (pitch). Genelde **2:1** en-boy oranı.
- **Dezavantaj:** **Kutuplar, ekvatora göre çok daha yoğun örneklenir** (kutuplarda tüm satır tek bir noktaya karşılık gelir ama kutup bölgesi görüntüde geniş bir şerit kaplar). Oysa **genelde önemli olan ekvatordur** (ufuk çizgisi, insanlar) → veri **israfı** ve **bozulma (distortion)**.
- Kutup bölgeleri görüntüde gerilir (Grönland'ın haritada dev görünmesi gibi).
- Slayt 104: **Stereo 360** → sol ve sağ göz için iki equirectangular görüntü (üst-alt yerleşim sık kullanılır).

## Slayt 105 — Cube Mapping (Küp Haritalama)

**Cube mapping (Küp haritalama):** Küreyi **küpün 6 yüzüne** (ön, arka, sol, sağ, üst, alt) izdüşürür.
- **Eşitsiz örnekleme azalır**, ama **kenar ve köşeler hâlâ daha fazla örnek alır** (merkezden uzak → piksel başına daha az açı).
- Her yüz normal bir perspektif (pinhole) görüntüsüdür; 90° FoV.

| | **Equirectangular** | **Cube map** |
|---|---|---|
| Şekil | Tek dikdörtgen (2:1) | 6 kare yüz |
| Bozulma/örnekleme | Kutuplarda aşırı örnekleme | Daha düzgün; kenar/köşelerde hafif fazla örnekleme |
| Avantaj | Basit, tek görüntü, standart video araçlarına uygun | Daha az bozulma |

### ✅ Ana Çıkarım (Bölüm 6)
1. 360° video = **inside-out**, tüm küre; kafa dönüşüne göre görüntü gösterilir.
2. Pinhole, FoV ≥ 180°'de bozulur → **küresel I(θ, φ)** gerekir.
3. Altyapı dikdörtgen video için → **küreyi dikdörtgene açma** problemi.
4. **Equirectangular:** basit ama kutuplar aşırı örneklenir. **Cube map:** daha dengeli ama kenar/köşeler biraz fazla örneklenir.

### 🎯 Sınav Odağı (Bölüm 6)
- Neden pinhole 180°'yi aşamaz?
- Equirectangular'ın örnekleme sorunu (kutup) ve haritayla benzerliği.
- Cube mapping'in ne düzelttiği ve ne düzeltmediği.
- 360° video adları: omnidirectional, spherical, immersive.
- Işık alanı/multi-view (outside-in) ile 360° (inside-out) farkı.

---

# 7. Computer-Generated Hologram (CGH) — Slayt 106

**Hologram (Hologram):** Nesneden gelen **ışık dalgasının genliği ve fazının** (girişim deseni olarak) kaydedildiği yapı; aydınlatılınca özgün dalga cephesi yeniden oluşur.

**Computer-generated hologram (CGH, Bilgisayar üretimli hologram):** Hologramın bilgisayarda **hesaplanarak** üretilmesi.

Slayttaki ana fikirler:
- CGH, bilgisayar grafiği gibi **3D görüntü edinim sürecini modelleme** problemidir (sonra gösterim için).
- **Karşılaştırma:**
  - **Bilgisayar grafiği:** Görüntü pikselleri → **ışınlar** (**ray tracing**, ışın izleme).
  - **CGH:** Böyle **doğrudan bir karşılık yoktur**; **analitik olarak hesaplanan dalga saçakları (wave fringes)**, yani **kırınım (diffraction) ve girişim (interference)** olayları **simüle edilir**.
- CGH şunlardan hesaplanabilir: **point cloud, polygon, image+depth, light field (+depth)**.
- **Holografik ekran:** Orijinal nesne/sahneyi, **SLM (Spatial Light Modulator, Uzaysal Işık Modülatörü)** üzerine yazılan CGH desenini (genellikle **yalnızca-faz / phase-only** hâlini) **aydınlatarak** yeniden oluşturur.
- **En "doğru" 3D temsil:** **Tüm fizyolojik derinlik ipuçları (physiological depth cues)** — stereopsis (binoküler), motion parallax, accommodation (odaklanma), convergence — **mükemmel yeniden üretilebilir.**
- Slayt formülü: **Object wave U_obj(x, y, z)** → CGH düzleminde **U_obj(x, y, z₀)** (nesne dalgasının hologram düzlemindeki değeri).

> 🔎 **Sezgi:** Normal bir fotoğraf sadece ışığın **şiddetini** (|U|²) kaydeder; hologram **şiddet + faz** kaydeder. Faz, "ışık ne kadar yol kat etti" bilgisidir = derinlik bilgisi. Bu yüzden holografik görüntüde gerçekten odak ve paralaks vardır.
> **Dezavantaj (🔎):** Çok yüksek çözünürlüklü SLM (mikron altı piksel), muazzam hesaplama ve veri gerekir.

### ✅ Ana Çıkarım
CGH = dalga optiği ile hesaplanan hologram; **ışın değil dalga** (kırınım+girişim) temelli; SLM üzerinde gösterilir; en eksiksiz 3D temsil.

### 🎯 Sınav Odağı
- CGH vs bilgisayar grafiği farkı (**ışın izleme ↔ dalga saçakları**).
- CGH hangi temsillerden üretilir.
- SLM ve phase-only.
- Neden "en doğru" temsil: tüm fizyolojik ipuçları.

---

# 8. Neural Radiance Field (NeRF) — Slayt 107–109

## Slayt 107 & 108 — Genel Fikir

**Neural Radiance Field (NeRF, Sinirsel Işıma Alanı):** Mildenhall ve ark., ECCV 2020: *"Representing Scenes as Neural Radiance Fields for View Synthesis."* **Bir sahneyi bir sinir ağının içine kodlamak.**

Özellikleri:
- ✅ **Tek bir sahne için çok iyi bir temsil.**
- ❌ Başlangıçta **gerçek zamanlı uygulamalar için değil**: **Her ışın için yüzlerce kez bir MLP (Multilayer Perceptron) sorgulanır.**
- ❌ Başlangıçta **statik sahne** için önerilmiş; yakın çalışmalar **3D video için NeRF** geliştiriyor.
- **Dışarıdan içeri (outside-in)** bakış; **inside-out** varyantları da var.

**MLP (Çok Katmanlı Algılayıcı):** Tam bağlantılı katmanlardan oluşan basit sinir ağı.

> 🔎 **Nasıl eğitilir?** Sahnenin farklı açılardan çekilmiş birçok fotoğrafı + her fotoğrafın kamera pozu verilir. Ağ, o pozlardan render edilen görüntüyü gerçek fotoğrafa benzetmeye çalışır (fark = kayıp, loss). Eğitim bitince ağ, **eğitimde olmayan yeni açılardan** da görüntü üretebilir (**novel view synthesis**).

## Slayt 109 — NeRF Matematiği (adım adım)

**1) Sahne = sürekli fonksiyon (ağın çıktısı):**

```
F_Θ(x, y, z, d) → (σ, c)
```

- **Girdi:** 3D konum **(x, y, z)** ve **bakış yönü d**.
- **Çıktı:** **σ (sigma)** = **volume density (hacim yoğunluğu)** — o noktada ışığı ne kadar engelleyen madde var (0 = boş hava, büyük = katı). **c** = o noktadan o yöne **yayılan renk**.
- **Θ:** Ağın **ağırlıkları** (öğrenilen parametreler). Sahne bu ağırlıklarda saklıdır → "sahne = ağın içi".
- **Sürekli:** Hiçbir ızgara yok; **herhangi bir (x,y,z)** için sorgulanabilir (**örtük temsil**).

**2) Bir piksel nasıl çizilir (volume rendering):**

Işın (ray) kameradan pikselden geçer:

```
r(t) = o + t·d
```

- **o:** Işının başlangıcı (kamera merkezi), **d:** yön, **t:** ışın boyunca mesafe. t arttıkça ışın üzerinde ilerliriz.

Pikselin rengi:

```
              t_f
C(r) =   ∫         T(t) · σ(t) · c(t) dt
              t_n
```

ve

```
                       t
T(t) = exp( −  ∫  σ(s) ds )
                      t_n
```

**Terimlerin okunması:**
- **t_n, t_f:** Işığın başlangıç (near) ve bitiş (far) mesafeleri — integral bu aralıkta alınır.
- **σ(t):** t noktasındaki yoğunluk.
- **c(t):** t noktasındaki renk.
- **T(t) (transmittance, geçirgenlik):** Işının t_n'den t'ye **hiçbir engele takılmadan ulaşma olasılığı**. Yoğunlukların (σ) birikimi arttıkça **üstel olarak azalır**: ışın "sis içinden geçiyor gibi" sönümlenir. (Beer–Lambert yasası mantığı.)
- **T(t)·σ(t):** "Işın t noktasına **kadar geldi** (T) **ve orada çarptı** (σ)" olasılığı.
- **T(t)·σ(t)·c(t):** Bu noktanın pikselin rengine **katkısı** (önde duran opak noktalar ağırlığı alır, arkadakiler T küçük olduğu için görünmez).
- **∫ … dt:** Işın boyunca tüm katkıların **toplamı** = piksel rengi **C(r)**.

> 🔎 **Pratikte:** İntegral kapalı formda çözülmez; ışın boyunca ~64–128 nokta **örneklenip** (quadrature) toplam alınır. **Işın başına yüzlerce ağ sorgusu** → slayt 108'deki "yavaş" uyarısının sebebi.
> **Benzetme:** Sisli bir ormana bakıyorsun. Ön taraftaki ağaç (σ yüksek) renginin çoğunu belirler; arkadaki ağaçlara ışık zaten ulaşamamıştır (T düşük).

### ✅ Ana Çıkarım (Bölüm 8)
1. NeRF = **sahne bir sinir ağında saklanır**: **F_Θ(x,y,z,d) → (σ,c).**
2. Piksel rengi = ışın boyunca **T(t)·σ(t)·c(t)**'nin integrali (volume rendering).
3. **Örtük, sürekli** temsil; tek sahneye özel; orijinalinde yavaş ve statik sahne içindir.

### 🎯 Sınav Odağı (Bölüm 8)
- Ağın girdi/çıktısı (σ ve c ne anlama gelir).
- r(t) = o + t d ve integralin yorumu; T(t)'nin anlamı (transmittance).
- NeRF neden yavaş? (Işın başına yüzlerce MLP sorgusu.)
- NeRF'in sınırları: tek sahne, statik, gerçek zamansız (orijinalinde).
- NeRF **implicit** bir temsildir (mesh/voxel gibi explicit değil).

---

# 9. Özet (Slayt 110 & 111)

Slayt 110 ve 111, giriş bölümündeki (Slayt 6 & 7) 3D veri haritasını **özet olarak tekrar** gösterir. Artık her kutuyu açıklayabilmelisin:

- **Type (tür) görünümü:** Hangi temsil hangi kategoriye girer (görüntü tabanlı / geometri tabanlı / örtük / dalga tabanlı).
- **Viewpoint support (bakış açısı desteği):** Hangi temsil izleyiciye ne kadar hareket özgürlüğü verir.

Slayt 7 & 111'in renk kodu özeti:

| Grup | Temsiller | Bakış özgürlüğü |
|---|---|---|
| Yeşil | Stereo, Multiview, View+depth, Light field | Sınırlı (planar eyebox), outside-in |
| Mor | Point cloud, Mesh, NeRF, 3D scene | Nesnenin etrafında dolaşma (6DoF'a yakın) |
| Kırmızı | 360° video | İçeriden, her yöne bakma (rotasyon) |
| Gri | CGH | Dalga tabanlı; ekranın fiziksel özelliklerine bağlı |

> 🔎 **DoF (Degrees of Freedom) bağlantısı:** 360° video **3DoF** (sadece baş **dönmesi**; yer değiştiremezsin). Mesh/point cloud/NeRF **6DoF** (hem dönme hem yer değiştirme) verebilir. VR'da bu fark kritik olacak.

---

# 10. Süper Özet, Formül Kartı ve Sınav Soruları

## 10.1 Tüm Temsillerin Karşılaştırma Tablosu

| Temsil | Tür | Geometri | Güçlü yan | Zayıf yan |
|---|---|---|---|---|
| **Point cloud** | Model-based (explicit) | Var (bağlantısız noktalar) | Tarayıcıdan ham, basit | Ağır, bağlantı yok, kör nokta |
| **Polygon mesh** | Model-based (explicit) | Var (yüzey) | Verimli yüzey, GPU uyumlu, texture | Yüzey detayı için texture şart; hacmi temsil etmez |
| **Voxel (volumetric)** | Model-based (explicit) | Var (hacim) | İç yapı (CT), basit düzen | Bellek N³; çözünürlük sınırlı |
| **SDF** | Implicit (volumetric) | Örtük (sıfır geçişi) | Birleştirme kolay, ray marching | 32× bit; çok bellek |
| **Parametrik şekil** | Implicit | Formül | Çok kompakt | Sadece basit şekiller |
| **Stereo** | Image-based | Yok | Basit, 2 görüntü | Dar bakış; format takasları |
| **View + depth** | Hybrid | Derinlik haritası | Kompakt, standart | Occlusion/delikler |
| **Multi-view (+depth)** | Image-based (+hybrid) | Yok/derinlik | Hareket paralaksı | Yatay, süreksiz |
| **Light field** | Image-based | Yok | Tam paralaks, odak, sürekli | Çok veri, ağır işleme |
| **360° video** | Image-based | Yok | Her yöne bakış | Projeksiyon bozulması; sadece dönme |
| **CGH** | Dalga tabanlı | Dalga alanı | Tüm derinlik ipuçları | Aşırı hesaplama/donanım |
| **NeRF** | Implicit (nöral) | Ağda saklı | Fotogerçekçi yeni görünümler | Tek sahne, yavaş (orijinal), statik |

## 10.2 Formül Kartı (Hızlı Bakış)

| Konu | Formül |
|---|---|
| Piksel derinliği | n bit → 2ⁿ seviye |
| Öteleme | pₙ = p₀ + t |
| 2D dönme | xₙ = x₀cosβ − y₀sinβ ; yₙ = x₀sinβ + y₀cosβ |
| 3D dönme | R = R_z(γ) R_y(β) R_x(α) ; Rᵀ = R⁻¹ ; det R = 1 |
| Katı dönüşüm | pₙ = R p₀ + t |
| Ters dönüşüm | R_rev = Rᵀ ; t_rev = −Rᵀ t |
| Homojen | [pₙ;1] = [[R, t],[0, 1]] [p₀;1] |
| Ortografik | (x, y, z) → (x, y) |
| Pinhole | u = f x / z ; v = f y / z |
| Registration | argmin_{R,t} (1/N) Σ‖bᵢ − (R aᵢ + t)‖² |
| ICP çözümü | μₐ, μ_b → W = Σ(aᵢ−μₐ)(bᵢ−μ_b)ᵀ → SVD W = UΣVᵀ → R = UVᵀ, t = μₐ − Rμ_b |
| Daire (örtük) | f(x,y) = x² + y² − r² |
| Disparity–derinlik 🔎 | Z = f B / d |
| Light field | L(s, t, u, v) (7D plenoptik P(x,y,z,θ,φ,λ,t)'den) |
| NeRF | F_Θ(x,y,z,d) → (σ,c) ; r(t)=o+td ; C(r)=∫T σ c dt ; T(t)=exp(−∫σ ds) |

## 10.3 Ezber İçin Hafıza Teknikleri

- **Rasterization kolay, vectorization zor** → *"Tarif → yemek kolay, yemek → tarif zor."*
- **Ters hareket = ters sıra** → *"Çorap, ayakkabı; çıkarken ayakkabı, çorap."*
- **R ortogonal = Rᵀ ters** → *"Ortogonal = ucuz ters."*
- **Pinhole: u = f x/z** → *"z büyür, görüntü küçülür" (uzaktaki ağaç küçük).*
- **ICP:** *"Eşle – Hizala – Kontrol et – Tekrarla."*
- **SDF işaretleri:** *"Dışarı +, İçeri −, Yüzey 0."*
- **Stereo formatları:** *"Simulcast = 2× veri; Spatial = ½ çözünürlük; Time = 2× frame rate; Asymmetric = up-sampling."*
- **360 projeksiyon:** *"Equirectangular = kutuplar şişer (Grönland); Cube = kenarlar/köşeler biraz şişer."*
- **Spektrum:** *"Mesh (çok geometri) → Depth (orta) → Light field (sıfır geometri, çok görüntü)."*

## 10.4 Olası Sınav Soruları (Kendini Test Et)

**Kısa cevap / tanım:**
1. 3D hattının (pipeline) aşamaları nedir?
2. Raster ve vector graphics farkı; rasterization ve vectorization hangisi kolay?
3. DPI ve PPI farkı; "PPI ≠ piksel sayısı" ne demek?
4. Pixel depth nedir? 8 bit kaç seviye verir?
5. Katı dönüşüm nedir? R ve t'yi hangi sırayla uygularız?
6. Neden R⁻¹ = Rᵀ? Bunun avantajı nedir?
7. Homojen koordinat neden kullanılır?
8. Ortografik ile perspektif izdüşüm arasındaki fark nedir?
9. Point cloud ile mesh farkı nedir? Mesh'te texture neden gerekir?
10. LoD nedir? Dinamik LoD nasıl çalışır?
11. Explicit ve implicit geometri farkı; örnekler verin.
12. SDF'de yüzey nerededir? Pozitif/negatif değerler ne anlama gelir?
13. View + depth'in occlusion sorunu nedir, nasıl çözülür?
14. Light field ile multi-view arasındaki fark nedir?
15. Equirectangular projeksiyonun örnekleme sorunu nedir?
16. CGH ile bilgisayar grafiği arasındaki temel fark nedir?
17. NeRF'in girdisi ve çıktısı nedir? Neden yavaştır?

**Hesaplama / türetim:**
1. 2D dönme matrisini toplam formüllerinden türet.
2. u = f·x/z formülünü benzer üçgenlerle türet; f = 35 mm, x = 3 m, z = 15 m için u'yu bul. (**Cevap:** 35 × 3/15 = 7 mm.)
3. p₀ = (1,0,0), R = R_z(90°), t = (0,0,5) için pₙ'yi ve ters dönüşümü bul. (**Cevap:** pₙ = (0,1,5); R_rev = Rᵀ, t_rev = −Rᵀt = (0,0,−5); geri: p₀ = (1,0,0).)
4. 2000×1000 RGB, 8 bit/kanal görüntünün sıkıştırılmamış boyutu? (**Cevap:** 2000·1000·3 = 6 MB.)
5. 1 m³'ü 2 mm çözünürlükte voxel ile gösterirsek kaç voxel? (**Cevap:** 500³ = 1,25 × 10⁸.)
6. ICP'de R ve t'nin SVD ile bulunuş adımlarını yaz.
7. NeRF'te T(t)'nin anlamını ve σ büyüdükçe T'nin davranışını açıkla. (**Cevap:** σ büyük → integral büyük → T = exp(−büyük) → 0'a yaklaşır; ışın daha ileriye geçemez.)

## 10.5 En Önemli 10 Nokta

1. Her 3D temsil, sürekli gerçeğin **ayrık yaklaşımı**; doğruluk ↔ veri boyutu takası.
2. Ekranlar **raster**; her şey sonunda piksele çevrilir.
3. **Katı dönüşüm** = R p + t; ters = Rᵀ(p − t).
4. **Pinhole**: u = f x/z; perspektifin matematiği.
5. **Point cloud** → **mesh** → **voxel/SDF** → **NeRF**: geometri temsilinin evrimi (ham → bağlı → hacim → öğrenilmiş).
6. **Explicit vs implicit** ayrımı.
7. **Geometri ↔ görüntü** spektrumu: mesh – depth – light field.
8. **Stereo formatlarının** veri/çözünürlük/ekran takası.
9. **View+depth**'in occlusion problemi; **light field**'ın 4D yapısı ve tam paralaksı.
10. **360° video**'nun projeksiyon sorunu (equirectangular, cube) ve **CGH/NeRF**'in özel yerleri.

---

# 11. Slayt Kapsama Tablosu (Hiçbir Slayt Atlanmadı)

| Slayt(lar) | Konu | Bu dokümanda |
|---|---|---|
| 1–2 | Başlık, genel bakış | Bölüm 0 |
| 3–5 | 3D hattı | Bölüm 0 |
| 6–7 | 3D veri türleri / bakış açısı desteği | Bölüm 0 |
| 8 | Sürekli vs ayrık temsil | Bölüm 0 |
| 9–10 | 2D veri, 2D grafik | Bölüm 1 |
| 11 | Raster grafik | Bölüm 1 |
| 12 | Çözünürlük (DPI/PPI, CPD/PPD) | Bölüm 1 |
| 13 | Piksel derinliği | Bölüm 1 |
| 14 | Renk kanalları | Bölüm 1 |
| 15–16 | Vektör grafik ve uygulamaları | Bölüm 1 |
| 17 | Vektör vs raster | Bölüm 1 |
| 18–19 | Rasterization/Vectorization | Bölüm 1 |
| 20–22 | 3D'de bir nokta | Bölüm 2 |
| 23 | Öteleme | Bölüm 2 |
| 24–27 | 2D dönme ve türetimi | Bölüm 2 |
| 28 | 3D dönme (R_x, R_y, R_z) | Bölüm 2 |
| 29 | Dönme + öteleme | Bölüm 2 |
| 30–40 | Hareketi geri alma | Bölüm 2 |
| 41–42 | Homojen koordinatlar | Bölüm 2 |
| 43 | 3D'den 2D'ye | Bölüm 3 |
| 44 | Ortografik izdüşüm | Bölüm 3 |
| 45–46 | Pinhole kamera modeli | Bölüm 3 |
| 47–51 | Pinhole denklemi | Bölüm 3 |
| 52–53 | Bilgisayar grafiği temsilleri, "çok nokta" | Bölüm 4 |
| 54–55 | Point cloud | 4.1 |
| 56–58 | Registration | 4.1 |
| 59–60 | ICP, aday çiftler | 4.1 |
| 61 | ICP minimizasyon (SVD) | 4.1 |
| 62–63 | Daha az nokta; mesh/voxel/implicit | 4.2 |
| 64 | 3D nesne | 4.2 |
| 65–66 | Polygon mesh | 4.2 |
| 67–68 | Mesh renk, doku | 4.2 |
| 69–70 | Level of detail | 4.2 |
| 71 | Volumetric (voxel) | 4.3 |
| 72 | Explicit vs implicit | 4.4 |
| 73 | Parametrik şekiller | 4.4 |
| 74–76 | SDF | 4.4 |
| 77–79 | Image-based genel bakış, geometri–görüntü dengesi | 5.1 |
| 80–81 | Stereo çifti, 0 disparity | 5.2 |
| 82–83 | Simulcast | 5.2 |
| 84 | Spatial multiplexing | 5.2 |
| 85 | Line-sequential interleaving | 5.2 |
| 86 | Time multiplexing | 5.2 |
| 87 | Asymmetric stereo | 5.2 |
| 88–89 | View + depth | 5.3 |
| 90 | Layered view + depth | 5.3 |
| 91 | Multi-view | 5.4 |
| 92 | Multi-view + depth | 5.4 |
| 93–96 | Light field (plenoptik, iki düzlem) | 5.5 |
| 97 | Light field algılama/veri/ekran | 5.5 |
| 98–102 | 360° video | Bölüm 6 |
| 103–104 | Equirectangular | Bölüm 6 |
| 105 | Cube mapping | Bölüm 6 |
| 106 | CGH | Bölüm 7 |
| 107–109 | NeRF | Bölüm 8 |
| 110–111 | Özet | Bölüm 9 |

---

*Bir sonraki adım: Diğer slayt setlerini (L4, L5, …) gönderdiğinde aynı formatta devam ederiz. Bu notta takıldığın bir bölüm olursa (ör. rotasyon türetimi, ICP/SVD, NeRF integrali) o bölümü daha da basitleştirip ek örnek çözebilirim.*
