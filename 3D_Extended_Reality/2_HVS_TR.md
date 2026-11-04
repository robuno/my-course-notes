# İnsan Görüşü ve Derinlik Algısı: Ders Notları (Slayt 1–66)

**Ders:** COMP.SGN.320 3D and Extended Reality
**Konu:** Human vision and depth perception (İnsan görüşü ve derinlik algısı)
**Kaynak:** L2 – HVS.pdf (66 slayt; son slayt ek okuma listesidir)

Format notları: Her bölümün sonunda **Ana çıkarım** ve **Sınav odağı** vardır. Tanımlar "English (Türkçe):" biçimindedir. "Kendi bilgim" yazan yerler slaytta olmayan, konuyu tamamlayan ek açıklamalardır.

---

# BÖLÜM I: Slayt 1–31

## 1. Slayt 1 & 2: Giriş ve Genel Bakış

Genel bakış slaytı beş ana başlık verir:

1. Neden insan görüşü?
2. İnsan görsel sisteminin fizyolojisi (HVS)
3. Spatial vision (Uzamsal görme)
4. Depth perception (Derinlik algısı)
5. Color vision (Renk görme)

**HVS = Human Visual System (İnsan Görsel Sistemi).**

---

## 2. Slayt 3 & 4: Neden İnsan Görüşünü Öğreniyoruz?

### Doğal ve görselleştirilmiş 3B algı (Slayt 3)
- **Doğal algı:** 3B sahne → ışık (L) → insan gözlemci.
- **Görselleştirme:** 3B ekran → ekranın yaydığı ışık (L̃) → insan gözlemci.

Hedef, ekranın yaydığı **L̃**'nin gözde gerçek sahnenin **L**'sine olabildiğince benzer bir algı yaratmasıdır. Ekran sahneyi birebir kopyalamak zorunda değildir, algıyı kopyalaması yeterlidir.

### Neden insan görüşü? (Slayt 4)
**a) Efficiency (Verimlilik):**
- **Brute-force imaging (Kaba kuvvet görüntüleme):** Her şeyi yakalayıp göstermek "sonsuz" uzay/zaman çözünürlüğü ister.
- **Perceptual loss (Algısal kayıp):** Duyusal girdinin tamamı algıya dönüşmez.
- **Cognitive loss (Bilişsel kayıp):** Beyne ulaşan fiziksel olayların hepsi fark edilmez.
- Sonuç: Zaten algılanmayacak veriyi atıp sadece önemli kısmı saklamak, işlemek, göstermek mantıklıdır.

**b) Image quality (Görüntü kalitesi):** 3B ekranlar uzamsal, renk ve derinlik algısında artefaktlara yol açabilir. Ekran bunları önleyecek şekilde optimize edilmelidir.

Sonuç: **display optics (ekran optiği, donanım)** ve **rendering algorithms (render algoritmaları, yazılım)** insan görüşüne göre tasarlanır.

**Örnek:** JPEG gözün fark etmeyeceği ayrıntıları atar, MP3 kulağın duymadığı frekansları atar. XR'da bunun karşılığı **foveated rendering (foveal render)**: bakılan nokta yüksek, çevre düşük çözünürlükle çizilir.

> **Ana çıkarım:** İnsan algısının sınırlarını bilirsek ekranı ve algoritmayı gereksiz ayrıntıya harcamadan tasarlayabiliriz.
>
> **Sınav odağı:** "Neden insan görüşünü incelemeliyiz?" → **efficiency** ve **image quality**. Perceptual loss ile cognitive loss farkı.

---

## 3. Slayt 5 & 6: Görsel Sistemin Genel Yapısı

**Visual system (Görsel sistem):** Katmanlı ama **bi-directional (çift yönlü)** bir sinir sistemi. Üç görevi:
1. Dünyadan ışığı alıp işler.
2. Dünya hakkındaki bilgiyi çıkarır ve yeniden kurar.
3. **Visual motor functions (Görsel motor işlevleri)**'i kontrol eder: göz hareketleri, **accommodation (uyum)**, **pupil reflex (göz bebeği refleksi)**.

| Parça | Rolü |
|---|---|
| **Eyes (Gözler):** kırıcı yapı, retina, optik sinir | Işığı toplar, algılar |
| **LGN (Lateral Geniculate Nucleus, Yan Dizsi Çekirdek)** | Göz ile görsel korteks arasında **relay station (röle istasyonu)** |
| **Visual cortex (Görsel korteks)** | Beynin (cerebrum) parçası; V1, V2, …, MT, MST |

**Akış:** Göz → Optik sinir → LGN → V1 → diğer kortikal bölgeler.

> **Ana çıkarım:** Göz sensör, beyin yorumlayıcıdır.
>
> **Sınav odağı:** Akış sırası (eye → optic nerve → LGN → V1), LGN'nin röle istasyonu olması.

---

## 4. Slayt 7 & 8: Gözün Anatomisi ve Accommodation

### Gözün optik parçaları (Slayt 7)
- **Cornea (Kornea):** Toplam kırma gücünün yaklaşık **%70'i**.
- **Iris (Iris) ve pupil (göz bebeği):** Çap ~**2–8 mm**. **Aperture (diyafram)** gibi çalışır.
- **Crystalline lens (Kristal lens) + zonules (zonül lifleri) + ciliary muscles (siliyer kaslar):** Odağı ayarlanabilen lens. Accommodation'ın ana aktörü.
- **Retina (Retina):** Işığı algılayan ve işleyen nöron katmanları.
- **Extraocular muscles (Göz dışı kaslar):** Göz küresini hızlı ve hassas hareket ettirir.

### Accommodation (Slayt 8)
**Accommodation (Uyum / Odaklanma):** Kristal lensin kırma gücünü değiştirerek ilgilenilen nesneden gelen ışığı retinaya odaklama ve net görüntü elde etme işlevi.

**Optical power (Optik güç), birimi Diopter (D, Diyoptri):** **P = 1 / f** (f metre cinsinden)

**Adım adım:**
1. Dinlenmiş (**unaccommodated**) göz: **60 D** = **40 D (kornea) + 20 D (lens)**.
2. f = 1/60 m = **16,7 mm**.
3. Tam uyumda lens **33 D**'ye çıkabilir. Toplam = 40 + 33 = **73 D**, f ≈ 13,7 mm.
4. Lensin kazandığı ek güç = 33 − 20 = **13 D** → 1/13 m ≈ **7,7 cm**'ye kadar odaklanabilir (teorik, genç göz). Yaşla azalır: **presbyopia (presbiyopi)**.

**Yakın nesne:** Siliyer kas **kasılır**, zonül gerilimi **gevşer**, lens **daha küresel** olur, güç **artar**. Uzakta bunun tersi.

**Örnek:** 40 cm'deki telefona bakarken ek güç 1/0,4 = **2,5 D**, toplam ~62,5 D.

**Ezber ipucu:** *Yakın = kas kasılır = lens şişer = güç artar.*

> **Ana çıkarım:** Kırma gücünün büyük kısmı korneadan (sabit), ince ayar lensten (değişken).
>
> **Sınav odağı:** 60 D = 40 + 20, f = 16,7 mm, kornea %70, pupil 2–8 mm, maks. lens 33 D, yakın nesne için siliyer kas, accommodation tanımı.

---

## 5. Slayt 9 & 10: Retina ve Fotoreseptörler

**Duplex retina (Çift tipli retina):** Dört tip **photoreceptor (fotoreseptör)**: **L-, M-, S-cones** (uzun, orta, kısa dalga) ve **rods (çubuklar)**.

**Fotopigment:** Dış segmentteki **photopigment (fotopigment)** fotonla tepkimeye girer. Pigment "tüketilir" ve iç segmentte **yeniden üretilir**.

| | Cones (Koniler) | Rods (Çubuklar) |
|---|---|---|
| Işık duyarlılığı | Düşük | Çok yüksek |
| Ortam | Parlak: **photopic vision (fotopik görme)** | Çok loş: **scotopic vision (skotopik görme)** |
| Renk | Var (3 tip, farklı **spectral response curve**) | Yok |

**Örnek:** Karanlık sinema salonuna girince önce hiçbir şey göremezsin, sonra (**dark adaptation, karanlığa uyum**) görmeye başlarsın. Karanlıkta renk seçememek çubukların renksiz olmasındandır.

**Kendi bilgim:** Retinada ~120 milyon çubuk, ~6 milyon koni vardır.

> **Ana çıkarım:** Cone = gündüz + renk + düşük duyarlılık. Rod = gece + renksiz + yüksek duyarlılık.
>
> **Sınav odağı:** Photopic/scotopic tanımları, 4 fotoreseptör tipi, "duplex retina".

---

## 6. Slayt 11 & 12: Retinanın Homojen Olmaması

**Fovea (Fovea):** Merkezdeki ~1,0 mm bölge, koniler sıkı paketli. ~**2°** (kolu uzatınca baş parmak genişliği).
**Periphery (Çevre):** Fovea'dan **> 10°**, çoğunlukla çubuk.

| Bölge | Fotoreseptör | Uzamsal çözünürlük | Işık duyarlılığı |
|---|---|---|---|
| **Fovea** | Çoğunlukla koni | **Yüksek** | Düşük |
| **Periphery** | Çoğunlukla çubuk | Düşük | **Yüksek** (harekete de duyarlı) |

**Örnek 1:** Çok sönük bir yıldıza doğrudan bakınca kaybolur, hafif kenardan bakınca görünür (**averted vision, yan bakış**). Fovea'da çubuk yoktur.
**Örnek 2:** Okurken sadece tek kelimeyi net görürsün, gözün sürekli kayar.

### Slayt 12: Freeman & Simoncelli (2011)
İki görüntü, merkeze bakınca **algısal olarak aynıdır**, biri yalnızca çevrede bozulmuş olsa da (**poor acuity, düşük keskinlik**). Bu, **foveated rendering**'in bilimsel dayanağıdır.

> **Ana çıkarım:** Fovea keskin ama dar. Çevre bulanık ama duyarlı.
>
> **Sınav odağı:** Fovea/periferi tablosu, fovea ≈ 1 mm ≈ ~2°, periferi > 10°, periferik bozulmanın fark edilmemesi.

---

## 7. Slayt 13 & 14: Retinada Sinyal İşleme

**Akış:** Fotoreseptör → **Bipolar cells (Bipolar hücreler)** → **Ganglion cells (Ganglion hücreleri)** → **Optic nerve (Optik sinir)** → LGN.

- Ganglion hücrelerinin **axon**'ları optik siniri oluşturur.
- **Blind spot (Kör nokta):** Optik sinirin çıktığı yer, fotoreseptör yok (beyin boşluğu doldurur, kendi bilgim).
- **Data compression (Veri sıkıştırma):** ~10⁸ fotoreseptör → ~10⁶ sinir lifi = **100x**. (10⁸/10⁶ = 10² = 100)

**Bölgeye göre kablolama:**
- **Fovea:** **One-to-one wiring (Bire bir)** → yüksek çözünürlük, düşük duyarlılık.
- **Periphery:** **Signal pooling (Sinyal havuzlama)** → yüksek duyarlılık, düşük çözünürlük.

**Örnek:** Fovea her pikselin ayrı okunduğu sensör, çevre ise "binning" yapan sensör gibidir.

### Slayt 14: Retinal Ganglion Cells (RGC)
- **Contrast (kontrast/kenar)**'a yanıt verir.
- **Receptive field (Alıcı alan):** Hücrenin bağlı olduğu retina bölgesi. Çıkış: **action potentials (aksiyon potansiyelleri)**.
- **Firing rate (Ateşleme hızı)** artışı = **excitation (uyarılma)**, azalışı = **inhibition (baskılanma)**.
- **ON-center RGC:** Merkezde ışıkla uyarılır, surround baskılar. Beyaz → büyük yanıt, orta gri → yanıt yok. **OFF-center RGC:** merkezde karanlıkla uyarılır.
- Düzgün alan hücreyi pek uyarmaz, **kenarlar/kontrast** uyarır.
- Ek seçicilikler: **spatial frequency**, **orientation**, hareket yönü, **chromatic selectivity** (mavi–sarı).

> **Ana çıkarım:** Retina bir önişlemcidir, 100x sıkıştırır. Fovea bire bir (keskin), çevre havuzlu (duyarlı).
>
> **Sınav odağı:** Akış sırası, 100x sıkıştırma, bire bir kablolama vs. havuzlama, RGC'nin kenara yanıtı.

---

## 8. Slayt 15: Görsel Korteks

- **V1 (Primary visual cortex, Birincil görsel korteks)** retinadan LGN üzerinden sinyal alır.
- **Retinotopy (Retinotopi):** Retinadaki komşu noktalar V1'de de komşudur.
- **Cortical magnification (Kortikal büyütme):** Fovea V1'de orantısız büyük alan kaplar.
- V1'de: çizgi **yönelimine** ve hareket **yönüne** seçicilik. **Binocular signal integration (iki gözlü sinyal birleştirme)** burada başlar. Nöronların **binocular receptive field**'ı vardır.
- Sonraki bölgelerde **retinotopi korunmaz**, seçicilik karmaşıklaşır, alıcı alanlar büyür.

> **Ana çıkarım:** V1 = retinotopik harita + yönelim/hareket seçiciliği + binoküler birleştirmenin başlangıcı.
>
> **Sınav odağı:** Retinotopy, cortical magnification, V1'in binoküler entegrasyondaki rolü.

---

## 9. Slayt 16, 17, 18 & 19: Göz Hareketleri ve Near Reflex

| Hareket | Tanım | Özellikler |
|---|---|---|
| **Saccades (Sakkadlar)** | Bakış noktasının sıçraması | İstemli, **3–4/s**, **~1000°/s** |
| **Smooth pursuit (Düzgün takip)** | Hareketli nesneyi izleme | İstemli |
| **Micro-saccades (Mikro-sakkadlar)** | Sabit bakışta küçük hareketler | **İstemsiz**; görüntünün solmasını önler, ince ayrıntıyı iyileştirir |
| **Binocular vergence (Vergens)** | İki göz zıt yönde döner | **Convergence (yakınsama):** içe. **Divergence (ıraksama):** dışa |

**Vergens açısı hesabı (IPD = 63 mm):** açı = 2·arctan(IPD / 2d)
- d = 0,5 m: 2·arctan(0,063) ≈ **7,2°**
- d = 6 m: ≈ **0,6°**

**Örnek (sakkad):** Yüze bakarken gözler sürekli gözler–burun–ağız arasında sıçrar ama biz kesintisiz algılarız (**saccadic suppression, sakkadik bastırma**, kendi bilgim).

### Slayt 19: Accommodation ve Vergence Bağlantısı
İkisi **aynı sinir yolu** ile kontrol edilir. **Near reflex / Near triad (Yakın refleksi):**
1. **Lens accommodates** (uyum yapar)
2. **Eyes converge** (yakınsar)
3. **Pupil constricts** (daralır): **DoF (Depth of Field, Alan Derinliği)** artar.

**XR'a bağlantı:** **Vergence–accommodation conflict (VAC, vergens–uyum çelişkisi):** VR ekran sabit optik mesafede olduğundan odak orada kilitlenir, ama stereo ile sanal nesne yakında gösterilince gözler yakınsar. Refleks çelişir → göz yorgunluğu, baş ağrısı, mide bulantısı.

> **Ana çıkarım:** Fovea küçük olduğu için gözler sürekli hareket eder. Uyum ve vergens bağlıdır, bu da XR konfor sorununun temelidir.
>
> **Sınav odağı:** 4 göz hareketi, 3–4/s ve ~1000°/s, convergence = içe, near triad'in 3 maddesi, pupil daralma nedeni (DoF).

---

## 10. Slayt 20: İnsan Görüşünün Dinamik Aralığı

**Dynamic range (Dinamik aralık):** En düşük ve en yüksek parlaklık arasındaki aralık.
- İnsan: **< 10⁻⁴ cd/m²** (yıldız ışığı) ile **> 10⁵ cd/m²** (güneş) → 10⁵/10⁻⁴ = 10⁹, yani **9 büyüklük mertebesi**.
- Sinema maks. ~**55 cd/m²**, TV **100–500 cd/m²**.

**Mekanizmalar:**
1. **Pupil** (2–8 mm, alan 16 kat değişir, 8²/2² = 16; küçük pay)
2. **İki fotoreseptör sınıfı** (rod/cone)
3. **Duyarlılık değişimi:** **dark adaptation** ve **light adaptation**
4. **Retinal işleme:** yoğunluktan çok **kontrasta** duyarlılık
5. **Cortical gain control (Kortikal kazanç kontrolü)**

**Örnek:** Güneşten karanlık odaya girince uyum dakikalar (20–30 dk'ya kadar) sürer, çünkü fotopigment yenilenmesi yavaştır.

> **Ana çıkarım:** Göz 9 mertebeyi tek seferde değil, 5 mekanizmayla aralığı **kaydırarak** kullanır.
>
> **Sınav odağı:** 5 mekanizma, sayısal değerler (10⁻⁴…10⁵, 55, 100–500).

---

## 11. Slayt 21, 22 & 23: Spatial Vision, Visual Angle, Spatial Frequency, Visual Acuity

**Spatial vision (Uzamsal görme):** Görsel öğeleri ayırt edebilme yeteneği.

### Visual angle (Görüş açısı)
Nesnenin retinada kapladığı açı, **görünen boyutu** belirler. **θ = 2·arctan(s / 2d) ≈ s / d (radyan)**

**Adım adım:**
1. Küçük açıda arctan(x) ≈ x → θ ≈ s/d.
2. Dereceye çevir: derece = (s/d) × 57,3.
3. **Baş parmak:** s = 2 cm, d = 57 cm → 2/57 = 0,035 rad ≈ **2°**.
4. **Ay:** ~0,5°.

### Spatial frequency (Uzamsal frekans)
Birim açı başına **periyodik modülasyon** sayısı. Birim **cpd (cycles per degree, derece başına periyot)**. Bir periyot = bir açık + bir koyu çizgi.

### Visual acuity (VA, Görme keskinliği)
**Visual acuity (Görme keskinliği):** Güvenilir ayırt edilen en küçük görsel öğe boyutu (açı cinsinden). Snellen harfinde çizgi kalınlığı, ızgarada periyot.

- **Letter acuity:** ~**1/60° = 1 arcmin** (**arc minute, yay dakikası**, 1° = 60 arcmin).
- **Grating acuity:** ~**1/30° = 2 arcmin = 30 cpd**. Optimal koşullarda **60 cpd**.

**30 cpd hesabı:** Periyot 2 arcmin = 1/30° → 1/(1/30) = **30 cpd**. 60 cpd için periyot = 1 arcmin.

**Snellen gösterimi:**
- **6/6 (20/20 feet):** Normal. 6 m'de normal insanın gördüğünü 6 m'de görürsün.
- **6/12:** Normal insanın 6 m'de gördüğünü ancak 12 m'de görürsün (en küçük detay 2 kat büyük, 2 arcmin).

**mm hesabı:** 6 m'den 1 arcmin ≈ 6000 mm × 0,000291 ≈ **1,75 mm**.

Test araçları: **Snellen chart** (6 m), **Landolt C**, **square grating**. Genelde **foveal vision** için test edilir. **VA, foveal koni aralığıyla ilişkilidir** (kendi bilgim: ~0,5 arcmin, Nyquist → 60 cpd sınırı).

**XR bağlantısı:** 30 cpd ≈ **60 piksel/derece (60 ppd)**. Güncel VR başlıkları ~20–30 ppd civarındadır.

> **Ana çıkarım:** Normal göz 1 arcmin (30 cpd, uçta 60 cpd) ayırır. Ekranın bu sınırı geçmesi yeter.
>
> **Sınav odağı:** Visual angle formülü, 1 arcmin = 1/60°, 30 cpd = 2 arcmin periyot, 6/6 ve 6/12, test araçları, VA–koni aralığı ilişkisi.

---

## 12. Slayt 24, 25, 26, 27 & 28: Kontrast Duyarlılığı ve Periferik Görme

### Contrast sensitivity (Kontrast duyarlılığı)
VA'nın genişletilmiş hâli. **Tanım:** Farklı **uzamsal frekanslardaki ızgaralarda** güvenilir ayırt edilen **en düşük kontrast**.

**Michelson contrast (Michelson kontrastı):** **C = (L_max − L_min) / (L_max + L_min)**

**Adım adım:** L_max = 100, L_min = 50 → fark 50, toplam 150 → C = **0,33**. C: 0 (düz gri) ile 1 arası.

**Contrast sensitivity = 1 / contrast threshold.**

### Contrast Sensitivity Function (CSF, Kontrast duyarlılık fonksiyonu)
**Eşik kontrastın uzamsal frekansa göre grafiği.** Eğri ~**60 cpd**'de görme sınırına iner. **Kendi bilgim:** CSF bant geçiren eğridir, en duyarlı bölge ~2–6 cpd.

### Periferik görmede (Slayt 27)
**Retinal eccentricity (Dışmerkezlik):** Fovea'dan uzaklık. Rovamo vd. (1978): 0°, 1,5°, 4°, 7,5°, 14°, 30° eğrileri. Eksantriklik arttıkça eğri aşağı/sola kayar. Diğer faktörler: **adapted luminance**, **age**, **temporal modulation frequency**.

### Periferik çözünürlüğün düşme nedenleri (Slayt 28)
1. **Optical:** diffraction (kırınım), aberration (sapma)
2. **Anatomical:** cone ve RGC yoğunluğu
3. **Neural:** cortical magnification vb.

> **Ana çıkarım:** CSF "ne kadar ince" ve "ne kadar silik" sorusunu tek grafikte verir. Çözünürlük merkezden uzaklaştıkça düşer.
>
> **Sınav odağı:** Michelson formülü, contrast sensitivity = 1/threshold, CSF tanımı, eksantriklik etkisi, 3 neden.

---

## 13. Slayt 29, 30 & 31: Derinlik Algısı

**Depth perception (Derinlik algısı):** 2B retina görüntüsünden 3B yapıyı yeniden kurma (daha doğrusu **tahmin etme**).

**Depth cues (Derinlik ipuçları):** 3B yapı hakkında bilgi kaynakları. Çoğu **retinal**, bazıları **extra-retinal**.

### Sınıflandırma (Slayt 31, Tovée vd.)

**A) Oculomotor (Göz-motor):** **Accommodation**, **Vergence**.

**B) Visual (Görsel):**
- **Binocular:** **Stereo / Retinal disparity (Retinal disparite)**
- **Monocular:**
  - **Static / pictorial:** **Retinal defocus blur**, **Perspective**, **Occlusion**, **Relative size**, **Texture gradient**
  - **Dynamic:** **Motion parallax (Hareket paralaksı)**

**Örnekler:** Occlusion (ağaç dağı kapatıyorsa yakın), relative size, perspective (raylar ufukta birleşir), texture gradient, defocus, motion parallax (tren camı), stereo (parmak testi).

### 3B ekranlar için önemi
**Stereo, motion parallax ve focus cues** (en kolaydan en zora) 3B ekranlar için özellikle önemlidir. **2B ekran bunları sunamaz.** Resimsel ipuçlarını düz fotoğraf zaten taşır.

> **Ana çıkarım:** Beyin derinliği ipuçlarından tahmin eder. İpuçları çelişirse rahatsızlık başlar.
>
> **Sınav odağı:** Taksonomiyi (oculomotor/visual → binocular/monocular → static/dynamic) çizebilmek, ipucu–grup eşleştirmesi, 3B ekran için 3 kritik ipucu ve 2B ekranın neden sunamadığı.

---

## Hızlı Tekrar Tablosu (Slayt 1–31)

| Sayı / Kavram | Değer |
|---|---|
| Dinlenmiş göz gücü | **60 D** (40 kornea + 20 lens), f = **16,7 mm** |
| Maks. lens gücü | **33 D** |
| Kornea payı | **~%70** |
| Pupil çapı | **2–8 mm** |
| Fovea | **~1 mm, ~2°** |
| Periferi | **> 10°** |
| Sıkıştırma | **10⁸ → 10⁶ = 100x** |
| Sakkad | **3–4/s, ~1000°/s** |
| Parlaklık aralığı | **10⁻⁴ – 10⁵ cd/m²** |
| Sinema / TV | **~55 / 100–500 cd/m²** |
| Letter acuity | **1 arcmin = 1/60°** |
| Grating acuity | **2 arcmin = 30 cpd** (en fazla 60 cpd) |

---

# BÖLÜM II: Slayt 32–66

## 14. Slayt 32, 33 & 34: Stereo Cues ve Focus Cues (Birbirine Bağlı İki Çift)

Slayt 31'deki ağacı hatırla: **Oculomotor** ipuçları (accommodation, vergence) ve **Visual** ipuçları (disparity, defocus blur vb.). Bu üç slayt, bu ipuçlarını **iki çift** hâlinde gruplayıp aralarındaki **neden–sonuç** ilişkisini kurar.

| Grup | Retinal sinyal (girdi) | Göz tepkisi (çıktı) |
|---|---|---|
| **Stereo cues (Stereo ipuçları)** | **Disparity (Disparite)** | **Vergence (Vergens)** |
| **Focus cues (Odak ipuçları)** | **Defocus blur (Odak bulanıklığı)** | **Accommodation (Uyum)** |

- **Disparity (Disparite, iki gözdeki görüntü konumu farkı):** Bir nesne iki retinada farklı konuma düşer. Bu fark, **vergence'ın** (gözlerin içe/dışa dönmesi) retinal sinyalidir. Slaytın ifadesi: *"Disparity is the retinal signal that drives vergence."*
- **Defocus blur (Odak bulanıklığı):** Nesne retina üzerinde net değilse bulanık görünür. Bu bulanıklık **accommodation'ı** (lens gücünü ayarlama) sürer. *"Defocus blur is the retinal signal that drives accommodation."*
- Şekilde **"converged & accommodated"** ifadesi var: göz hem nesneye **yakınsamış** hem **odaklanmış** durumda. Ortada gözün merkezi olan **foveola (foveola, fovea'nın en merkezi çukuru)** görünür. Yeşil artı fixation noktası, kırmızı artı farklı derinlikteki nesnedir. Kırmızı artının görüntüsü iki retinada **farklı konuma** düşer (disparite) ve **bulanıktır** (defocus).

### Çapraz bağlantı (Slayt 34)
Accommodation ve vergence arasında **cross-link (çapraz bağlantı)** vardır:
- **Accommodative-convergence (Uyuma bağlı yakınsama):** Uyum yapınca gözler de yakınsar.
- **Convergence-accommodation (Yakınsamaya bağlı uyum):** Gözler yakınsayınca lens de uyum yapar.

Sonuç: ikisi **uyum içinde (in harmony)** çalışır (Slayt 19'daki near triad'in devamı).

**Örnek (kapalı döngü):** Parmağını yüzüne yaklaştırırsın. Parmak iki retinada ayrı konuma düşer (disparite) → gözler içe döner (vergens). Aynı anda parmak bulanıklaşır (defocus) → lens şişer (uyum). Bu iki geri besleme döngüsü saniyenin kesirlerinde parmağı net ve tek görmeni sağlar.

> **Ana çıkarım:** Disparite → vergens, defocus → uyum. İkisi de **geri besleme** ile çalışır ve birbirine bağlıdır.
>
> **Sınav odağı:** Stereo cues = disparity + vergence. Focus cues = defocus blur + accommodation. "Retinal sinyal vs. göz tepkisi" ayrımı ve çapraz bağlantı (AC ve CA). VR'daki VAC bunun sonucudur.

---

## 15. Slayt 35 & 36: Horopter, Panum Alanı, Disparite Geometrisi ve Stereoacuity

### Horopter ve Panum alanı (Slayt 35)
- **Horopter (Horopter):** Fixation noktası etrafında, üzerindeki nesne noktalarının **sıfır disparite** gösterdiği **varsayımsal yüzey**. Yani iki retinada **karşılık gelen (corresponding)** noktalara düşen noktalar.
- **ZCSBV (Zone of Clear Single Binocular Vision, Net Tek Çift Gözlü Görme Bölgesi), diğer adıyla Panum's fusion area (Panum birleşme alanı):** Disparitesi olsa bile cismin **tek** algılandığı bölge. Genişliği fovea çevresinde **6–10 arcmin**, çevrede daha geniştir (fovea'dan 12°'de **30–40 arcmin**).
- Bu bölgenin **dışındaki** nesneler **diplopia (çift görme)** yaratır. Beyin onları birleştiremez.

**Örnek:** Parmağını gözlerinin 30 cm önünde tutup uzaktaki bir objeye bak. Parmağını **iki tane** görürsün. Parmak Panum alanının dışında kaldı, yani çift görme oldu.

### Disparite geometrisi (Slayt 35, sağdaki şekil)
Küçük açı varsayımıyla:

**h = H_L − H_R = (c · I · d) / (D · (D − d)),  c = 3437,75**

**Değişkenler (şekle göre):**
- **I:** İki göz arası mesafe (**interocular distance / IPD**), ~63 mm
- **D:** Gözlerden fixation (yakın) noktaya uzaklık
- **d:** İkinci nesnenin fixation noktasından derinlik farkı
- **H_L, H_R:** Sol ve sağ gözdeki açısal konumlar. **h** ise bunların **işaretli** farkı (signed)
- **c = 3437,75:** Radyanı **arcmin**'e çeviren katsayıdır. Çünkü (180/π) × 60 = 3437,75.

**Adım adım türetme:**
1. Küçük açıda vergens açısı ≈ I/D (radyan). Yakın nesne için θ_N ≈ I/D, uzak nesne için θ_F ≈ I/(D + d).
2. Disparite = θ_N − θ_F = I/D − I/(D + d) = **I·d / (D·(D + d))** radyan.
3. Radyanı arcmin'e çevirmek için c ile çarp: **h = c·I·d / (D·(D + d))**.
4. Slaytta payda **D(D − d)** yazar. Bu, d'nin işaret/yön tanımından (d'yi izleyiciye doğru saymak) kaynaklanan gösterimdir. **d ≪ D** olduğunda ikisi de ≈ **c·I·d / D²**'dir.

**Önemli sonuç:** Disparite **D²** ile ters orantılıdır. Uzaklaştıkça disparite çok hızlı küçülür.

**Sayısal örnek (I = 0,063 m, d = 5 cm):**
- D = 0,5 m: h ≈ 3437,75 × 0,063 × 0,05 / 0,25 ≈ **43 arcmin** (çok belirgin)
- D = 6 m: h ≈ 10,83 / 36 ≈ **0,30 arcmin** (ayırt edilemez, çünkü stereoacuity ~0,5 arcmin)

Yani aynı 5 cm'lik derinlik farkı yakında rahatça görülür, 6 m'de görülemez.

### Stereoacuity (Stereo keskinlik) (Slayt 36)
**Stereoacuity (Stereo keskinlik):** İki gözle görülebilen **en küçük derinlik farkı**.

- Tipik değer **0,5 arcmin**. D = 6 m'deki hedef için **ayırt edilebilen derinlik aralığı yaklaşık 8 cm**'dir.
- **Doğrulama:** h = 0,5 = 3437,75 × 0,063 × d / (6 × 6) → d ≈ 0,5 × 36 / 216,6 ≈ 0,083 m ≈ **8 cm**.
- Stereoacuity fixation'ın **önünde ve arkasında dramatik biçimde bozulur** (fixation noktasında en iyi).
- Kendi bilgim: 0,5 arcmin değeri koni aralığından (~0,5 arcmin) bile küçük olabilir. Bu tür ince ayırt etmeye **hyperacuity (aşırı keskinlik)** denir.

> **Ana çıkarım:** Disparite = I·d/D² gibi davranır. Yakında çok güçlü, uzakta çok zayıf bir ipucudur. Panum alanı içinde tek, dışında çift görürüz.
>
> **Sınav odağı:** Horopter ve ZCSBV tanımları (6–10 arcmin, 12°'de 30–40 arcmin). Disparite formülü ve değişkenleri (c = 3437,75 nedeni). Stereoacuity 0,5 arcmin → 6 m'de ~8 cm. Formülü hesaplayıp yorumlama sorusu gelebilir.

---

## 16. Slayt 37, 38 & 39: Depth of Field, İpuçlarının Tamamlayıcılığı ve Etkili Mesafeler

### Depth of Field (Alan derinliği) (Slayt 37)
**Depth of field (DoF, Alan Derinliği):** Gözün **odak bulanıklığındaki değişimi fark edemediği** derinlik aralığı. İnsan gözü için, **~3 mm pupil** çapında, uyum yapılan derinlik etrafında ortalama **±0,3 diyoptri**.

**Uzaklığa çevirme:** Uzaklık = 1/diyoptri.
- 1 m'ye odaklıysan (1 D): 0,7–1,3 D arası net görünür → **0,77 m ile 1,43 m** arası.
- 0,5 m'ye odaklıysan (2 D): 1,7–2,3 D → **0,43 m ile 0,59 m** arası (yakında DoF dar, metre cinsinden).
- 4 m'ye odaklıysan (0,25 D): 0,25 − 0,3 < 0 → yaklaşık **1,8 m'den sonsuza** kadar hepsi net görünür.

**Önemli:** DoF diyoptrik olarak sabit, metre olarak **uzakta çok geniş, yakında çok dar**. Pupil küçüldükçe DoF artar (Slayt 19'daki near triad nedeni).

### Tamamlayıcılık (Slayt 38, Held vd.)
> *Disparity is more precise near fixation and defocus blur is more precise away from fixation: complementary for deep 3D scenes.*

- **Disparite** fixation **yakınında** (Panum alanı içi) hassas.
- **Defocus blur** fixation'dan **uzakta** daha hassas. Yakında DoF yüzünden fark edilmez.
- Derin sahnelerde ikisi **birbirini tamamlar**.

### Etkili mesafeler (Slayt 39)

| İpucu | Etkili mesafe / not |
|---|---|
| **Retinal disparity** | **Birincil ipucu**, ~**100 m**'ye kadar etkili |
| **Vergence** | ~**6 m**'de pratikte **0** (gözler paralel) |
| **Focus cues** | ~**2 m**'ye kadar etkili, **yaşla azalır** |
| **Stereoblindness** | Nüfusun **%3–5**'inde stereoskopik derinlik algısı yok |

**Örnek:** Basket sahasında potanın mesafesini yargılarken disparite, 100 m ötedeki bir binanın uzaklığında ise perspektif, boyut gibi pictorial ipuçları kullanılır. Vergens ve uyum burada işe yaramaz.

> **Ana çıkarım:** Hiçbir ipucu her mesafede iyi değildir. Beyin hepsini birleştirir. Yakında vergens + uyum + disparite baskın, uzakta pictorial ve motion ipuçları baskındır.
>
> **Sınav odağı:** DoF = ±0,3 D (3 mm pupil). Disparite ~100 m, vergens ~6 m'de 0, focus ~2 m. Stereoblindness %3–5. Disparite ve defocus'un neden tamamlayıcı olduğu.

---

## 17. Slayt 40: Motion Parallax (Hareket Paralaksı)

**Motion parallax (Hareket paralaksı):** Gözlemci başını (veya gözünü) hareket ettirdiğinde, farklı derinlikteki nesnelerin retinadaki görüntülerinin **farklı hızda/yönde** kayması.

Slayttaki kural (gözlemci hareket ederken, sabit bir noktaya bakarken):
- **Uzak nesne** (göreceli olarak) **aynı yönde** hareket eder.
- **Yakın nesne** (göreceli olarak) **ters yönde** hareket eder.

Slaytta sol–sağ iki baş konumu ve her birinde görüntü gösterilir: yeşil bulut (uzak), mor bulut (yakın), kırmızı yıldız (fixation). Baş yer değiştirince mor ve yeşil, kırmızıya göre zıt yönde kayar.

Özellikler:
- **Head (motion) parallax** güçlü bir **signed (işaretli)** fizyolojik ipucudur. Yani hangi nesnenin önde/arkada olduğunu söyler.
- Özellikle **uzun mesafelerde (~100 m'ye kadar)** etkilidir.
- Doğal olarak **sürekli ve akıcıdır** (continuous and smooth).

**Örnek:** Tren camından bakarken yakın telefon direkleri hızla ters yöne akar, uzak dağlar neredeyse sizinle birlikte hareket eder. **Tek gözün bile** yeterli olduğu bir ipucudur (monocular, dynamic).

**XR bağlantısı:** VR başlıklarında **6DoF (6 serbestlik derecesi) head tracking** sayesinde motion parallax doğru çalışır. 3DoF (sadece dönme) takipte baş öteleme (translation) yansıtılmadığı için bu ipucu eksik kalır ve derinlik hissi bozulur. Bu yüzden 6DoF çok önemlidir.

> **Ana çıkarım:** Motion parallax = baş hareketiyle gelen derinlik bilgisi. Yakın nesne hızlı/ters, uzak nesne yavaş/aynı yönde.
>
> **Sınav odağı:** Parallax yönleri (uzak = aynı, yakın = ters). Monocular + dynamic sınıfı. ~100 m'ye kadar etkili. Stereo ve focus ile birlikte 3B ekranların üç kritik ipucundan biri.

---

## 18. Slayt 41–46: Pictorial Cues (Resimsel Ipuçları)

**Pictorial cues (Resimsel ipuçları):** Tek bir **statik** görüntüde bile bulunan monocular derinlik ipuçları. Ressamlar bunları yüzyıllardır kullanır. Slayt sanat eserleriyle örnekler verir.

| Slayt | İpucu | Eser | Ne gösterir? |
|---|---|---|---|
| 41 | **Linear perspective (Doğrusal perspektif)** | Leonardo da Vinci, *Son Akşam Yemeği* (1490'lar) | Paralel çizgiler uzakta tek **kaçış noktasında (vanishing point)** birleşir. |
| 42 | **Texture gradient (Doku gradyanı)** | Caillebotte, *Paris Sokağı, Yağmurlu Gün* (1877) | Kaldırım taşları yakında büyük ve seyrek, uzakta küçük ve sıkışık. |
| 43 | **Known size of objects (Bilinen nesne boyutu)** | Gustave Doré, *İlahi Komedya* (1861) | Boyutunu bildiğimiz nesne/figür küçük görünüyorsa uzaktır. |
| 44 | **Occlusion (Örtme)** | Raffaello, *La disputa* (1508) | Bir nesnenin diğerini kapatması öndeki nesneyi belirler. **Sıralı (ordinal)** derinlik verir. |
| 45 | **Shades & shadows (Gölge ve gölgelenme)** | D. Heeger, *Cast Shadows* | Gölgenin konumu nesnenin zeminden yüksekliğini belirler. |

### Slayt 45: Cast shadows
Dama tahtası üzerinde üç beyaz kare var. Gölge kareye **bitişik** olunca kare zemine yapışık görünür. Gölge **kayık/uzaklaşmış** olunca kare **zeminden havada** algılanır. Hiç görüntü değişmeden sadece gölge konumu değişiyor. Beyin aydınlatmanın yukarıdan geldiğini varsayar (**light-from-above assumption**, kendi bilgim).

### Slayt 46: Pictorial cues as a trick (Hile olarak resimsel ipuçları)
Sokak zeminine çizilmiş 3B illüzyon sanatı: çukur, havuz, boşluk. **Tek bir bakış noktasından** (kamera açısı) gerçekten derinlik hissi verir, çünkü beyin pictorial ipuçlarına güvenir. Ama yan hareket edince (**motion parallax**), iki gözle bakınca (**stereo**) ve odaklanınca (**focus**) çizimin **düz** olduğu ortaya çıkar. Yani pictorial ipuçları **kandırılabilir**.

**Ek ezber örneği:**
- **Relative size:** Aynı boyda iki araba, küçük olan daha uzak.
- **Height in visual field (görsel alanda yükseklik, kendi bilgim):** Ufka yakın nesneler uzak görünür.
- **Atmospheric perspective (Atmosferik perspektif, kendi bilgim):** Uzak dağlar mavimsi ve soluk görünür.

> **Ana çıkarım:** 2B bir resim bile pictorial ipuçlarıyla derinlik verir. Ama bunlar **tek bakış noktasında** çalışır ve kandırılabilir. 3B ekran bunları zaten sunabilir, asıl zorluk stereo/motion/focus'tur.
>
> **Sınav odağı:** Beş pictorial ipucu + eser eşleştirmeleri (Da Vinci = perspektif, Caillebotte = doku, Doré = bilinen boyut, Raffaello = occlusion). Cast shadows örneği. Pictorial ipuçlarının hile (illüzyon) için kullanılması.

---

## 19. Slayt 47 & 48: Motion Cues – Structure from Motion (Hareketten Yapı)

**Structure from motion (Hareketten yapı, SfM):** **Bakış noktası sabitken** bile, **sahnedeki hareket** derinlik/3B yapı bilgisi verebilir. (Slayt 40'ta hareket eden gözlemciydi, burada hareket eden **sahne**.)

Slayt 47'deki görsel, gri zeminde **rastgele siyah-beyaz noktalardan** oluşan bir **random-dot (rastgele nokta)** deseni. **Duruyorken** bu noktalar sadece gürültü gibi görünür. **Hareket edince** (Slayt 48'deki video) noktalar belirli bir düzende hareket eder ve beyin **dönen bir 3B yüzey/nesne** (tipik örnek: dönen silindir) algılar.

**Örnek:** Gece uzaktaki bir nesnenin üzerine nokta nokta ışık koyun. Durağan ise anlamsız, döndürürseniz 3B şekil ortaya çıkar. Buna **kinetic depth effect (kinetik derinlik etkisi, kendi bilgim)** da denir.

**Neden önemli?** Derinlik için **iki göz** ve **resimsel ipucu** gerekmez, yalnızca **hareketin yapısı** yeter. 3B ekranlarda ve bilgisayarlı görüde (SfM, 3B rekonstrüksiyon) bu prensip kullanılır.

> **Ana çıkarım:** Hareket tek başına 3B yapıyı ortaya çıkarabilir. Motion parallax = gözlemci hareketi, SfM = sahne hareketi.
>
> **Sınav odağı:** SfM tanımı. Random-dot örneği. Motion parallax ile farkı.

---

## 20. Slayt 49 & 50: Renk Görme – Renk Nedir (ve Ne Değildir)?

Bu slayttan itibaren yeni ana konu: **Color vision (Renk görme)**, yani rengin görsel algısı.

### Renk bir dalga boyu değildir
- **Extraspectral colors (Spektrum dışı renkler):** Tek bir dalga boyuyla temsil edilemeyen renkler. Örnek: **magenta / mor-pembe**. Gökkuşağında yoktur, çünkü kırmızı ve mavi ucun karışımıdır.
- **Aynı spektrum, farklı renk:** Aynı ışık karışımı koşula göre farklı renk görünebilir.
- **Color metamerism (Renk metamerizmi):** **Farklı spektrumlar aynı renk** olarak algılanabilir.

### Renk fiziksel bir özellik değildir
- Renk, gözlemcinin **zihninde** o koşulda oluşan şeydir.
- Yine de rengin fiziksel temeli vardır: nesnenin **spectral reflectance (spektral yansıtma)** ve ışığın **spectral radiance (spektral ışıma)**.

**Örnek:** Bir domates, gün ışığı, floresan lamba ve mum ışığı altında farklı fiziksel ışık yansıtır ama biz hepsinde "kırmızı" deriz (**color constancy, renk sabitliği**, kendi bilgim).

> **Ana çıkarım:** Renk = fizik + fizyoloji + beyin yorumu. Dalga boyuyla birebir eşleşmez.
>
> **Sınav odağı:** "Color is not a wavelength" ve üç gerekçesi: extraspectral colors, aynı spektrum farklı renk, metamerism.

---

## 21. Slayt 51 & 52: Rengin Öznelliği

Purves & Lotto (2003) gösterimi: **Fiziksel olarak aynı ışık spektrumu**, çevresine (bağlamına) göre **farklı renkler** algılanır. Yani iki yamanın piksel değeri birebir aynıyken bağlam yüzünden biri daha sarımsı/turuncu, biri daha gri/mavimsi görünür.

**Neden?** Beyin sadece o noktaya bakmaz, aydınlatmayı ve çevreyi hesaba katarak "gerçek yüzey rengini" tahmin eder. Bu tahmin bazen yanlış olur. Meşhur "**The Dress (elbise)**" tartışması bunun örneğidir (kendi bilgim).

> **Ana çıkarım:** Aynı fizik, farklı algı. Renk bağlama bağlıdır.
>
> **Sınav odağı:** Öznel renk algısı örneği (Purves & Lotto) ve nedeni (bağlam/aydınlatma varsayımı).

---

## 22. Slayt 53, 54, 55 & 56: Radiance, Luminance ve Brightness

Üç kavram **üç farklı seviyeyi** temsil eder: **fiziksel (radiometry)**, **fizik + fizyoloji (photometry)**, **psikolojik (brightness)**.

### Radiometry (Radyometri, ışığın fiziksel ölçümü) (Slayt 53)
- **Radiant power / flux (Işıma gücü / akı):** Birim zamanda yayılan/yansıyan/iletilen/alınan enerji. Birim: **W**.
- **Radiant intensity (Işıma şiddeti):** Birim **katı açı (solid angle)** başına güç. Birim: **W/sr**. (Tam küre = **4π sr**.)
- **Radiance (Işıma / Radyans):** Birim **izdüşüm alanı** ve katı açı başına ışıma şiddeti. Birim: **W·sr⁻¹·m⁻²**. Slayt, **Light Field** tanımını hatırlatır: ışık alanı, uzayda her noktadan her yöne radyans'tır.

### Photometry (Fotometri, ışığın insan gözüne göre ölçümü) (Slayt 54)
Radyometrik büyüklüğü, insan gözünün **her dalga boyuna olan duyarlılığı** olan **luminosity function (parlaklık/ışıklılık fonksiyonu)** ile **düzeltir**.

| Radyometri | Fotometri | Birim |
|---|---|---|
| Radiant flux | **Luminous flux (Işık akısı)** | **lm (lümen)** |
| Radiant intensity | **Luminous intensity (Işık şiddeti)** | **cd = lm/sr (kandela)** |
| Radiance | **Luminance (Parlaklık, ışıldanım)** | **nit = cd/m²** |

- **Luminance = luminosity function ile düzeltilmiş radiance.** Ekran özelliklerinde sıkça kullanılır (ör. TV 500 nit).
- Slayt iki eğri gösterir: **photopic** (gündüz, koniler) ve **scotopic** (gece, çubuklar) luminosity functions. Kendi bilgim: photopik tepe ~555 nm (yeşil-sarı), skotopik tepe ~507 nm.

**Formül (kendi bilgim):** Φ_v = 683 · ∫ V(λ) · Φ_e(λ) dλ  (683 lm/W, 555 nm'de)

**Örnek:** 1 W gücünde **yeşil (555 nm)** ışık ≈ **683 lm** verir. 1 W **mavi (450 nm)** ışık, V(450) ≈ 0,04 olduğundan ≈ **27 lm**. 1 W **kızılötesi** ise **0 lm**, çünkü göz görmez. Yani aynı fiziksel güç, farklı "görünür" ışık.

### Brightness (Parlaklık algısı, psikolojik) (Slayt 55–56)
**Brightness (Parlaklık hissi):** Bir görsel hedefin luminance'ının **uyandırdığı algı**. Aynı luminance'a sahip yamalar bile **farklı parlaklıkta görünebilir** (arka plana göre, **simultaneous contrast / eşzamanlı kontrast**). Slayttaki gri tonlu yamalar bunu gösterir.

**Özet merdiven:** Radiance (fizik) → Luminance (gözün hassasiyetiyle ağırlıklı) → Brightness (beynin yorumu).

> **Ana çıkarım:** Radiance fizik, luminance göze göre düzeltilmiş fizik, brightness ise zihnin yorumudur. Birbirine eşit değildir.
>
> **Sınav odağı:** Üç kavramın tanımı ve birimleri (W·sr⁻¹·m⁻², cd/m² = nit, lm, cd). Luminosity function ne işe yarar? "Aynı luminance, farklı brightness" örneği.

---

## 23. Slayt 57, 58, 59 & 60: Üç Koni Tipi, Tristimulus ve Metamerler

### Renk görmenin temeli: üç koni (Slayt 57)
- Memelilerin çoğu **dichromat (iki renkli görür)** (L/M tek tip ve S).
- **Primatlar trichromat (üç renkli görür)**.
- **L, M, S koniler:** sırasıyla **Long, Medium, Short** (uzun, orta, kısa) dalga boyu bantlarına duyarlı.
- **S koniler seyrektir (~%4)**, L/M oranı **kişiden kişiye değişir**. Roorda & Williams (1999) retinada bu koni mozaiğini görüntülemiştir.

### Üç koni, üç primer (Slayt 58)
Herhangi bir **radyan spektrum I(λ)**, her koniyi ne kadar uyarır?

**R_L = ∫ S_L(λ) · I(λ) dλ,  R_M = ∫ S_M(λ) · I(λ) dλ,  R_S = ∫ S_S(λ) · I(λ) dλ**

**Değişkenler:**
- **I(λ):** Gelen ışığın spektrumu (hangi dalga boyunda ne kadar ışık)
- **S_L(λ), S_M(λ), S_S(λ):** L, M, S koni **spektral duyarlılık** eğrileri
- **R_L, R_M, R_S:** Her koninin toplam yanıtı

**Adım adım:**
1. Her dalga boyu λ için **I(λ) × S_L(λ)** çarp (o dalga boyunda ne kadar ışık × koni o dalga boyuna ne kadar duyarlı).
2. Tüm dalga boylarını **topla** (integral, ayrık hâlde Σ S_L(λk)·I(λk)·Δλ).
3. Sonuç **tek bir sayı**: R_L. Aynısını M ve S için yap.
4. Böylece **tüm spektrum 3 sayıya** indirgenir.

Bu **inner product (iç çarpım)** işlemidir: spektrum ile duyarlılık eğrisinin benzerliği.

### Tristimulus değerleri (Slayt 59)
**Tristimulus values (Üç uyarım değerleri):** (R_L, R_M, R_S) üçlüsü. Bütün spektrum 3 sayıyla temsil edilir.

**Tersi doğru değil:** Her (R_L, R_M, R_S) üçlüsü bir spektrumla üretilemez. Örnek: **(0, 1, 0)** mümkün değildir, çünkü **M konisini, L veya S'yi de uyarmadan** uyarmak olanaksızdır (duyarlılık eğrileri **örtüşür**).

### Color metamers (Renk metamerleri) (Slayt 60)
**Color metamers (Renk metamerleri):** Farklı **spectral power distribution (spektral güç dağılımı)** sahip ama gözlemci tarafından **aynı algılanan** renk uyaranları.

- Aynı (R_L, R_M, R_S) üçlüsünü veren **sonsuz sayıda** spektrum vardır.
- Ekranlar genelde **3 kanallıdır** → **spectral compression (spektral sıkıştırma)**: sonsuz boyutlu spektrumu 3 kanalla taklit ederler.

**Örnek:** Ekranda gördüğün **sarı**, gerçekte sadece **kırmızı + yeşil** LED ışığıdır (spektrumda 580 nm yok). Gerçek 580 nm sarı ışıkla **aynı** görünür, çünkü L ve M konilerini aynı oranda uyarır. Bu yüzden 3 kanallı ekran yeterlidir.

**Örnek 2 (kendi bilgim):** Mağazada eşleşen iki kumaş dışarıda farklı görünebilir: aynı koniyi mağaza ışığında aynı, güneşte farklı uyaran **metamerlerdir** (**metamerism failure**).

> **Ana çıkarım:** Göz spektrumu **3 sayıya** sıkıştırır. Bu yüzden 3 primer renkle (RGB) bütün renkleri taklit edebiliriz. Ama ters yön geçerli değil, her üçlü fiziksel olarak mümkün değildir.
>
> **Sınav odağı:** R_L, R_M, R_S integral formülü ve anlamı. Tristimulus tanımı. (0,1,0) neden imkânsız? Metamer tanımı. Neden 3 kanallı ekranlar çalışır?

---

## 24. Slayt 61, 62 & 63: CIE 1931 Renk Uzayları (RGB, XYZ, xyY)

**Amaç:** Bir rengi **sayısal olarak standart biçimde tanımlamak** ve sonra **doğru yeniden üretmek**.

### CIE 1931 RGB ve renk eşleştirme fonksiyonları (Slayt 61)
**Deney:** Gözlemci **2°'lik alanda** tek dalga boylu bir **referans ışığa** (ör. 500 nm) bakar. Üç **primer ışığın** (**700 nm, 546,1 nm, 435,8 nm**) miktarını ayarlayarak aynı rengi eşleştirmeye çalışır.

- **Color matching functions (Renk eşleştirme fonksiyonları, CMF):** Her tek dalga boylu referans için gereken üç primerin miktarı. Slaytta **normalleştirilmiş** eğriler görülür.
- **Negative primary (Negatif primer):** Bazı referans renkler (ör. 500 nm) üç pozitif primerle **eşleştirilemez**. Bir primer **referans tarafına** eklenmelidir. Bu matematiksel olarak **negatif miktar** demektir. Eğrilerde negatif lob bu yüzden vardır.

### CIE 1931 XYZ (Slayt 62)
RGB'deki negatif sorunu çözmek için XYZ tanımlandı:
- **Tüm tristimulus değerleri pozitiftir.**
- **Luminance** doğrudan **Y**'den okunur.

**RGB → XYZ dönüşümü:**

| | | | |
|---|---|---|---|
| X | 2,768 | 1,751 | 1,130 |
| Y | 1,000 | 4,590 | 0,060 |
| Z | 0 | 0,056 | 5,594 |

yani:

**X = 2,768·R + 1,751·G + 1,130·B**
**Y = 1,000·R + 4,590·G + 0,060·B**
**Z = 0·R + 0,056·G + 5,594·B**

**Adım adım örnek (saf yeşil G = 1, R = B = 0):**
1. X = 1,751
2. Y = 4,590
3. Z = 0,056

**Yorum:** **Y** satırında yeşil katsayısı (4,590) çok büyüktür. Çünkü göz **yeşile en duyarlıdır** (Slayt 54, luminosity function). Mavinin Y'ye katkısı çok küçük (0,060). Bu yüzden saf mavi çok "koyu" görünür.

### CIE 1931 xyY ve kromatiklik diyagramı (Slayt 63)
**Color = Luminance + Chromaticities (Renk = parlaklık + kromatiklik)**

**x = X / (X + Y + Z),  y = Y / (X + Y + Z),  Y = luminance**

(Üçüncü koordinat z = 1 − x − y olduğundan gereksizdir.)

**Adım adım örnek (saf kırmızı primer, R = 1):** X = 2,768, Y = 1,000, Z = 0 → toplam = 3,768
- x = 2,768 / 3,768 ≈ **0,735**
- y = 1,000 / 3,768 ≈ **0,265**

Bu, 700 nm kırmızının diyagramdaki konumudur (≈ 0,735; 0,265). **Saf yeşil (G=1):** toplam = 6,397 → x ≈ **0,274**, y ≈ **0,717**. **Saf mavi (B=1):** toplam = 6,784 → x ≈ **0,167**, y ≈ **0,009**.

**Diyagramın özellikleri:**
- At nalı şeklinde **xy chromaticity diagram (xy kromatiklik diyagramı)**: kenar = tek dalga boylu (spektral) renkler. Alt düz kenar = mor çizgisi (extraspectral).
- **İki rengin karışımı, aralarındaki düz çizgi** üzerindedir.
- **Imaginary primaries (Hayali primerler):** X, Y, Z gerçek renklere karşılık gelmez.
- **sRGB color gamut (sRGB renk gamutu):** Diyagramda bir **üçgen**. Üçgenin köşeleri ekranın R, G, B primerleridir. Ekran, **üçgenin içindeki** renkleri üretebilir, dışındakileri (ör. saf spektral yeşil) üretemez. **sRGB:** internet, monitör ve telefonların standart renk uzayı.

**Örnek:** XYZ = (0,5; 0,4; 0,1) ise toplam = 1,0 → x = 0,5, y = 0,4, Y = 0,4. Geri dönüş (kendi bilgim): X = x·Y/y, Z = (1 − x − y)·Y/y.

> **Ana çıkarım:** XYZ, tüm renkleri pozitif sayılarla ve luminance ayrılmış olarak tanımlar. xy diyagramı sadece **rengin tonunu/doygunluğunu** (kromatiklik) gösterir, parlaklık Y'dedir. Ekran gamutu bu diyagramda bir üçgendir.
>
> **Sınav odağı:** CIE RGB deneyinin kurulumu (3 primer, 2° alan, negatif primer). XYZ'nin avantajları (pozitif, Y = luminance). x ve y formülleri. Gamut = üçgen, iki rengin karışımı = düz çizgi. Matris hesabı.

---

## 25. Slayt 64: Chromatic Aberration (Renk Sapması) ve Derinlik İpucu Olarak Kullanımı

**Longitudinal chromatic aberration (Boylamsal renk sapması):** Farklı dalga boylarının **farklı odak uzaklıklarında** odaklanması (lens/kırma indisi dalga boyuna bağlı). Sonuç: **dalga boyuna bağlı göreli odak hatası D(λ)** (diyoptri). Retina görüntüsünü **önemli ölçüde** etkiler.

**İlginç nokta:** Görsel sistem bu sapmayı **derinlik ipucu olarak kullanır**.

**Formül (Slayt 64):**

**D(λ) = A · ( 1/(λ_ref − c) − 1/(λ − c) ),  A = 633,46,  c = 214,10**

- **λ_ref:** Retina görüntüsünün nominal olarak **net** olduğu referans dalga boyu (ör. **520 nm**).
- **λ:** İncelenen dalga boyu (nm).
- **D(λ):** Diyoptri cinsinden göreli odak hatası. (Gösterim: D(λ) = 1/f_λref − 1/f_λ ile aynı fikir. Güç farkı.)
- Uyum durumu **sabit**, f_λref ≈ **60 D** (Slayt 8'deki göz gücü).

**Adım adım hesaplar (λ_ref = 520 nm):**
1. Referans terimi: 1/(520 − 214,10) = 1/305,9 ≈ 0,003269
2. **Mavi, 400 nm:** 1/(400 − 214,10) = 1/185,9 ≈ 0,005379. Fark = 0,003269 − 0,005379 = −0,002110. D = 633,46 × (−0,002110) ≈ **−1,34 D**
3. **Kırmızı, 700 nm:** 1/(700 − 214,10) = 1/485,9 ≈ 0,002058. Fark = 0,003269 − 0,002058 = 0,001211. D = 633,46 × 0,001211 ≈ **+0,77 D**

**Yorum:**
- Mavi ışığın gücü fazladır → **retinanın önünde** odaklanır (göz mavi için "miyop" gibi, −1,34 D).
- Kırmızının gücü azdır → **retinanın arkasında** odaklanır (+0,77 D).
- 400–700 nm arasındaki toplam fark ≈ **2,1 D**. Bu, göz bulanıklığının hangi **yönde** olduğunu bilmeyi sağlar. Mavi kenar mı, kırmızı kenar mı bulanık olduğuna bakarak beyin nesnenin odaktan **önde mi arkada mı** olduğunu çıkarabilir (kendi bilgim). Bu yüzden LCA **işaretli bir derinlik ipucu** olabilir.

> **Ana çıkarım:** Gözün kusuru (renk sapması) bile beyin tarafından bilgi olarak kullanılır. Mavi ve kırmızı farklı odak düzlemlerindedir.
>
> **Sınav odağı:** LCA tanımı. D(λ) formülü ve λ_ref. Mavi ≈ −1,34 D, kırmızı ≈ +0,77 D. HVS'nin LCA'yı derinlik ipucu olarak kullandığı.

---

## 26. Slayt 65: Renk Körlüğü (Color "Blindness")

- **18. yüzyıla kadar fark edilmedi** (kendi bilgim: John Dalton, 1798).
- **Nadir değildir**, özellikle **erkeklerde** (kendi bilgim: ~%8 erkek, ~%0,5 kadın. Genler X kromozomunda).

**Sınıflandırma (slayta göre):**

| Tür | Tanım | Örnek |
|---|---|---|
| **Anomalous trichromat (Anormal trikromat)** | Bir koni tipinin **kısmi** işlev bozukluğu | L → **protan**, M → **deuteran**, S → **tritan** |
| **Dichromacy (Dikromasi)** | Bir koni tipinin **tamamen** kaybı | Protanopia (L yok), deuteranopia (M yok), tritanopia (S yok) |
| **Monochromacy (Monokromasi)** | **İki** koni tipinin tamamen kaybı | **Son derece nadir** |

**Not:** Slayt "-opia" son ekleriyle verdi. Daha kesin kullanım: **kısmi** bozukluk = "-anomaly" (protanomaly, deuteranomaly, tritanomaly). **Tam kayıp** = "-opia" (protanopia, vb.).

- **Deuteranopia = kırmızı-yeşil renk körlüğü** (M konisi yok). Slayttaki **Ishihara tipi plaka** (renkli noktalardan sayı): normal görenler sayıyı, kırmızı-yeşil renk körleri **"21"** olarak okur, monokromatlar **hiçbir şey** göremeyebilir.

**Örnek (tasarım):** Haritada ya da arayüzde sadece kırmızı/yeşil ile bilgi veriyorsan renk körü kullanıcılar ayırt edemez. **Şekil, desen ve parlaklık farkı** da kullan. XR arayüzlerinde de **erişilebilirlik (accessibility)** için önemlidir.

> **Ana çıkarım:** Renk körlüğü, koni tiplerinin eksikliğinden/bozukluğundan gelir. Ekran ve arayüz tasarımında dikkate alınmalıdır.
>
> **Sınav odağı:** Üç tür (anomalous trichromacy, dichromacy, monochromacy) ve hangi koninin eksik olduğu (protan = L, deutan = M, tritan = S). Deuteranopia = kırmızı-yeşil.

---

## 27. Slayt 66: Ek Okuma (Additional Reading)

Sınavda çıkmaz ama kaynak olarak bilmek iyi: B. Wandell, *Foundations of Vision* (1995). *Handbook of Visual Optics Vol. 1*. "3D Displays and the Human Visual System" eğitimi. Olympus "Human Vision and Color Perception". Handprint "Color Vision". A. Watson, "Pyramid of Visibility". Moodle'da ek okumalar da var.

---

# ÖZET TABLOLAR (Slayt 32–66)

## Derinlik ipuçlarının hızlı karşılaştırması

| İpucu | Sınıf | Etkili mesafe | Not |
|---|---|---|---|
| Accommodation | Oculomotor | ≤ ~2 m | Yaşla azalır |
| Vergence | Oculomotor | ≤ ~6 m | 6 m'de ≈ 0 |
| Retinal disparity | Visual, binocular | ~100 m'ye kadar | Birincil ipucu, h ≈ c·I·d/D² |
| Defocus blur | Visual, monocular, static | Fixation'dan uzakta hassas | DoF ±0,3 D |
| Perspective, texture, relative/known size, occlusion, shadows | Visual, monocular, static | Her mesafe | Tek bakış noktasında kandırılabilir |
| Motion parallax | Visual, monocular, dynamic | ~100 m'ye kadar | Yakın = ters, uzak = aynı yön |
| Structure from motion | Dinamik | - | Sahne hareketi |
| Chromatic aberration | Retinal | - | Mavi −1,34 D, kırmızı +0,77 D |

## Renk bölümü sayı ve formül kartı

| Konu | Hatırla |
|---|---|
| Koni oranı | S ≈ %4, L/M kişiye göre değişir |
| Tristimulus | R_L = ∫ S_L(λ)·I(λ) dλ (M, S aynı şekilde) |
| CIE RGB primerleri | 700, 546,1, 435,8 nm, 2° alan |
| XYZ | Hepsi pozitif, Y = luminance |
| xy | x = X/(X+Y+Z), y = Y/(X+Y+Z) |
| Radiance birimi | W·sr⁻¹·m⁻² |
| Luminance birimi | cd/m² = nit |
| LCA | D(λ) = A(1/(λref−c) − 1/(λ−c)), A = 633,46, c = 214,10 |

## Mini self-test (Slayt 32–66)

1. Stereo cues ve focus cues'un girdi ve çıktılarını yaz. (cevap: disparite → vergens; defocus → uyum)
2. D = 6 m'de stereoacuity 0,5 arcmin ise ayırt edilen derinlik farkı kaç cm? (cevap: ~8 cm)
3. 2 m'ye odaklıysan (0,5 D), DoF ±0,3 D ile hangi mesafeler net? (cevap: 0,2–0,8 D → 1,25 m'den 5 m'ye)
4. (R_L, R_M, R_S) = (0, 1, 0) neden fiziksel olarak üretilemez?
5. XYZ = (0,3; 0,6; 0,1) için x ve y kaçtır? (cevap: x = 0,3, y = 0,6)
6. Sıfır disparite yüzeyi ve tek görme bölgesi hangi terimlerle adlandırılır? (cevap: horopter, ZCSBV / Panum)
7. Radiance, luminance ve brightness arasındaki fark nedir?
8. Mavi (400 nm) ve kırmızı (700 nm) için D(λ) değerleri nedir ve ne anlama gelir?
9. Pictorial ipuçlarını ve eser eşleştirmelerini say.
10. Motion parallax ile structure from motion arasındaki fark nedir?
