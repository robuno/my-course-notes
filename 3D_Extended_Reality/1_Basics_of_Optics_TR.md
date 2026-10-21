# Basics of Optics (Optiğin Temelleri): Çalışma Notları

**COMP.SGN.320 – 3D and Extended Reality | Tampere University | Slayt 1–62**

Bu dersin geneli 3D ve XR (Genişletilmiş Gerçeklik) sistemleri üzerine. Kameralar, ekranlar, AR gözlükleri ve holografik ekranlar ışığı yakalar, işler ve gösterir. Bu yüzden ilk adım ışığın ne olduğunu ve nasıl modellendiğini anlamak.

## İçindekiler

**Kısım 1 (Slayt 1–31)**
1. Dersin Yol Haritası
2. Işık Nedir? Optik Modellerin Hiyerarşisi
3. Dalga Özellikleri ve Işık Spektrumu
4. Işın Optiği, Plenoptik Fonksiyon ve Light Field
5. Yansıma
6. Kırılma, Kırılma İndisi ve Tam İç Yansıma
7. Mercekler, Prizmalar, Dağılım ve Dalga Kılavuzları
8. Gradient Index ve Işın Optiğinin Sınırları
9. Light Field Yayılımı ve Dönüşümü, Matris Optiği
10. Dalga Olarak Işık: Girişim ve Kırınım
11. Maxwell Denklemleri ve Skaler Dalga Denklemi

**Kısım 2 (Slayt 32–62)**
12. Dalga Primitifleri: Küresel ve Düzlem Dalga
13. Bir Sahnenin Kırınım Alanı: Nokta Bulutu Yöntemi
14. Paralel Düzlemler Arası Yayılım: Konvolüsyon Modeli
15. Rayleigh–Sommerfeld Kırınımı
16. Fresnel (Paraksiyel) Kırınımı
17. Angular Spectrum Method (ASM)
18. Ayrık Alanda Simülasyon
19. Dalga Alanı Modülasyonu ve Mercek
20. Görüntüleme Sistemleri: Yakalama ve Gösterim
21. Koherans ve PSF
22. Koherent ve İnkoherent Görüntüleme
23. ATF, OTF, MTF
24. Koherent vs. İnkoherent: Artılar ve Eksiler
25. Kırınım Sınırlı Görüntüleme
26. Ek Kaynaklar

Sonda: Genel Özet, Formül Kartları, Kendini Test Et.

---

# KISIM 1 (Slayt 1–31)

## Bölüm 1: Dersin Yol Haritası (Slayt 1–3)

Ders dört ana bloktan oluşuyor:

1. **What is light? (Işık nedir?)**: Işığın temel doğası.
2. **Light as rays (Işın olarak ışık)**: Geometrik optik, light field (ışık alanı) yayılımı ve modülasyonu.
3. **Light as waves (Dalga olarak ışık)**: Dalga optiği, paralel düzlemler arası kırınım, dalga alanı modülasyonu.
4. **Basics of imaging (Görüntülemenin temelleri)**: Koherent ve inkoherent aydınlatma, PSF, ATF, OTF, MTF.

---

## Bölüm 2: Işık Nedir? Optik Modellerin Hiyerarşisi (Slayt 4–5)

### Temel fikir
Işığın tek bir "doğru" tanımı yoktur. Hangi ölçekte ve hangi doğrulukla çalıştığınıza göre farklı modeller kullanılır. Slayttaki iç içe daireler bunu gösterir:

| Model | Işığı ne olarak görür? | Neyi açıklayabilir? |
|---|---|---|
| **Ray optics (Işın optiği)** | Düz çizgiler (ışınlar) | Yansıma, kırılma, mercek, prizma |
| **Scalar wave optics (Skaler dalga optiği)** | Kompleks değerli skaler dalga | + Kırınım (diffraction), girişim (interference) |
| **Electromagnetic optics (Elektromanyetik optik)** | Vektörel EM dalga | + Polarizasyon (polarization) |
| **Quantum optics (Kuantum optiği)** | Fotonlar (parçacıklar) | + Foton sayımı, lazer fiziği, tek-foton etkileri |

İçten dışa gidildikçe:
- **Increased complexity (Artan karmaşıklık)**: Hesaplama zorlaşır.
- **Increased accuracy at smaller scale (Küçük ölçekte artan doğruluk)**: Dalga boyuna yakın boyutlardaki yapılarda daha doğru sonuç verir.

Her dış model içtekini kapsar. Örneğin skaler dalga optiği, dalga boyu sıfıra giderken (λ → 0) ışın optiğine indirgenir.

### Slayttaki üç örnek görsel
- **Refraction through a prism (Prizmadan kırılma)**: Ray optics ile açıklanabilir (Pink Floyd albüm kapağı).
- **Diffraction from a pinhole (İğne deliğinden kırınım)**: Dalga optiği gerekir.
- **Effect of a polarization filter (Polarizasyon filtresinin etkisi)**: Gökyüzü daha koyu görünür. Bu ancak EM optikle açıklanır, çünkü polarizasyon vektörel bir özelliktir.

> 📌 **Ana Fikir:** Bu derste **ray (geometric) optics** ve **scalar wave optics** kullanılacak. Polarizasyon ve kuantum etkileri ihmal edilir.

> 🎯 **Sınav Odağı:** "Prizma, iğne deliği kırınımı ve polarizasyon filtresi hangi optik model ile açıklanır?" tipi soru gelebilir. Cevap sırasıyla: ray optics, scalar wave optics, electromagnetic optics.

---

## Bölüm 3: Dalga Özellikleri ve Işık Spektrumu (Slayt 6–7)

### Skaler alan ve vektörel alan
- **Complex-valued scalar field (Kompleks değerli skaler alan)**, $U(x,y,z)$: Uzaydaki her noktaya tek bir kompleks sayı atanır. Bu sayının büyüklüğü genliği, açısı fazı verir.
- **Complex-valued vector field (Kompleks değerli vektör alanı)**, $\vec{E}(x,y,z) = iE_x + jE_y + kE_z$: Her noktada üç bileşenli bir vektör vardır. Buradaki $i, j, k$ sanal birim değil, x, y, z eksenlerinin birim vektörleridir. Vektörün yönü polarizasyonu taşır.

### Dalganın beş temel özelliği

**1. Amplitude / Intensity (Genlik / Şiddet):** Genlik, dalganın tepe yüksekliğidir. Şiddet, genliğin karesiyle orantılıdır:
$$I = |U|^2$$
Kameralar ve göz **şiddeti** ölçer, genliği veya fazı değil. Bu çok önemli bir nokta, ileride sık sık karşımıza çıkacak.

**2. Frequency / Wavelength (Frekans / Dalga boyu):** Aralarındaki ilişki:
$$c = f\lambda$$
Burada $c \approx 3\times10^8$ m/s ışık hızıdır. Görünür ışıkta dalga boyu renk olarak algılanır.

*Örnek:* Yeşil ışık, λ = 550 nm:
$$f = \frac{c}{\lambda} = \frac{3\times10^8}{550\times10^{-9}} \approx 5.45\times10^{14}\ \text{Hz}$$
Bu kadar yüksek bir frekansı hiçbir sensör doğrudan takip edemez. Sensörlerin sadece zaman ortalamalı şiddeti ölçebilmesinin nedeni budur.

**3. Phase (Faz):** Dalganın döngüsünün hangi noktasında olduğunu gösterir. Slayttaki kırmızı ve siyah dalgalar aynı frekansta ama birbirine göre kaymış durumdadır. Faz farkı girişimi belirler.

**4. Polarization (Polarizasyon, salınım yönü):** Elektrik alanın hangi düzlemde salındığını belirtir (dikey veya yatay). Sadece vektörel EM modelde vardır.

**5. Direction of propagation (Yayılma yönü):** Dalganın ilerlediği yöndür. Işın optiğindeki "ışın" kavramı aslında dalga cephesine dik olan bu yönden gelir.

### Spektrum
- Optik dalga boyları **nanometre** mertebesindedir.
- **Visible light (Görünür ışık)**: Yaklaşık **380–750 nm**.
  - Mor/violet ~400 nm, mavi ~450, cyan ~500, yeşil ~550, sarı ~600, turuncu ~650, kırmızı ~700 nm.
- Daha kısa dalga boyları: ultraviyole (UV), X-ışınları, gama. Daha uzunlar: kızılötesi (IR), mikrodalga, radyo.
- İnsan görmesi EM spektrumun çok dar bir bandına duyarlıdır. Kamera ve ekran sistemlerinin büyük kısmı bu bant için tasarlanır.

*Ezber ipucu:* Dalga boyu kısaldıkça frekans ve foton enerjisi artar. Mor, kırmızıdan daha "enerjiktir". UV'nin cildi yakmasının sebebi budur.

> 📌 **Ana Fikir:** Sensörler $|U|^2$ yani şiddet kaydeder. Faz bilgisi doğrudan ölçülemez. Holografi gibi teknikler bu sorunu çözmek için vardır.

> 🎯 **Sınav Odağı:** Görünür ışık aralığı (~380–750 nm), $c = f\lambda$, $I = |U|^2$, ve hangi özelliklerin ray optics ile modellenemediği (faz ve polarizasyon).

---

## Bölüm 4: Işın Optiği, Plenoptik Fonksiyon ve Light Field (Slayt 8–12)

### Işın optiği ne zaman geçerli? (Slayt 8)
Işığın dalga boyu, etkileştiği yapıların boyutuna göre **çok küçükse** ışığı düz çizgiler (ışınlar) olarak düşünebiliriz.

*Örnek:* Bir telefon kamerasının merceği ~3 mm, ışık ~0.5 µm. Oran yaklaşık 6000 kat, yani ray optics oldukça iyi çalışır. Ama 1 µm genişliğinde bir yarık söz konusuysa dalga boyuna çok yakındır ve ray optics çöker.

**Avantajı:** Basitlik ve (bazı durumlarda) hesaplama verimliliği. Bilgisayar grafiklerindeki **ray tracing (ışın izleme)** bu modele dayanır.

**Işın optiğinin varsayımları.** Işınlar:
1. Homojen ortamda (ör. boşluk) **düz çizgide ilerler**,
2. **Yansıyabilir** (reflected),
3. **Kırılabilir** (refracted),
4. Kırılma indisi değişen ortamda **eğri yollar izler**,
5. ❌ **Kırınım (diffraction) ve girişim (interference) açıklanamaz.** Faz ve polarizasyon da modellenemez.

### Plenoptic function (Plenoptik fonksiyon) (Slayt 10)
Latince *plenus* ("dolu, tam") + *optic*. Bir sahnedeki tüm ışık bilgisini tanımlayan "her şeyi kapsayan" fonksiyondur:
$$P(x, y, z, \theta, \phi, \lambda, t)$$

| Parametre | Anlamı | Boyut |
|---|---|---|
| $x, y, z$ | Uzaydaki konum | 3 |
| $\theta, \phi$ | Işının yönü (iki açı) | 2 |
| $\lambda$ | Dalga boyu (renk) | 1 |
| $t$ | Zaman | 1 |
| | **Toplam** | **7D** |

Yani "zamanın $t$ anında, $(x,y,z)$ noktasından $(\theta,\phi)$ yönünde giden $\lambda$ dalga boylu ışının şiddeti ne?" sorusunun cevabıdır.

**Radiance (Işınım yoğunluğu / radyans):** Her ışının "büyüklüğü" radyans ile verilir. Tanımı: bir yüzeyden yansıyan, iletilen veya alınan ışıma gücünün **birim katı açı (solid angle) başına ve birim izdüşüm alanı başına** miktarıdır. Birimi W/(sr·m²).

**Kritik özellik:** Arada engel (occluder) yoksa, **radyans bir ışın boyunca sabittir**. Bir ışın boşlukta giderken "zayıflamaz". Uzaktaki bir duvarın birim alanının aynı parlaklıkta görünmesi bu yüzdendir. Uzaklaştıkça toplam güç azalır, ama birim katı açı başına düşen radyans aynı kalır.

### 7D'den 4D Light Field'a (Işık alanı) (Slayt 11–12)
7 boyut çok fazla, ama bazı boyutları atabiliriz:

1. **Zamanı sabitle** ($t$ sabit, statik sahne) → 6D
2. **Dalga boyunu sabitle** ($\lambda$ sabit, ör. her renk kanalı ayrı) → 5D: $P(x,y,z,\theta,\phi)$
3. **Radyans ışın boyunca sabit** olduğundan, bir ışın üzerindeki tüm noktalar aynı değeri taşır. Işın boyunca ilerleme yönündeki 1 boyut gereksizdir → **4D**

Bu son adımın bir şartı var: Bu, sadece nesnenin **convex hull (dışbükey zarf)** dışındaki boş uzayda geçerlidir. Convex hull, nesneyi saran en küçük dışbükey kabuktur (slayttaki açık mor bölge). Bunun dışında ışınlar engellenmez ve radyans sabit kalır.

**Two-plane parameterization (İki düzlemli parametrizasyon):** Bir ışını tanımlamak için iki paralel düzlem kullanırız. Işın birinci düzlemi $(s,t)$ noktasında, ikinciyi $(u,v)$ noktasında keser:
$$L_\lambda(s, t, u, v)$$

Alternatif olarak bir nokta artı açılar ile de tanımlanabilir: $L_\lambda(s, t, \theta, \phi)$. Slaytta $L_\lambda(r,t,\theta,\phi)$ yazılmış, büyük olasılıkla $(s,t,\theta,\phi)$ kastediliyor. Aralarındaki ilişki, düzlemler arası mesafe $D$ ise:
$$u = s + D\tan\theta, \qquad v = t + D\tan\phi$$

⚠️ **Dikkat:** Buradaki $t$ zaman değil, düzlem üzerindeki ikinci koordinattır. Sınavda karıştırılabilir.

**Neden iki düzlem önemli?** Kameralar (sensör düzlemi), ekranlar (panel düzlemi) ve mercek dizileri hep paralel düzlemler şeklindedir. Bu parametrizasyon gerçek donanımla birebir örtüşür. Ayrıca yayılım lineer bir dönüşüme dönüşür (Bölüm 9'da göreceğiz).

*Bağlantı:* **Light field kameralar** (ör. Lytro) mikro-mercek dizisi ile bu 4D veriyi yakalar. Böylece fotoğraf çekildikten sonra odak değiştirilebilir.

> 📌 **Ana Fikir:** 7D plenoptik fonksiyon → (t ve λ sabit) → 5D → (radyans ışın boyunca sabit, convex hull dışında) → **4D light field**.

> 🎯 **Sınav Odağı:**
> - 7D plenoptik fonksiyonun parametreleri ve anlamları.
> - Neden 4D'ye indirgenebilir? (Radyans sabitliği + convex hull)
> - Radyansın tanımı.
> - İki düzlem parametrizasyonu $L(s,t,u,v)$.

---

## Bölüm 5: Yansıma (Reflection) (Slayt 13)

**Law of reflection (Yansıma yasası)**, slaytta yazmıyor ama temel bilgi: Gelme açısı = yansıma açısı, $\theta_i = \theta_r$. İkisi de yüzey normaline göre ölçülür.

Dört yansıma türü:

**1. Specular reflection (Aynasal yansıma):** Çok pürüzsüz, ayna benzeri yüzeylerde olur. Gelen ışın tek bir yöne yansır. Örnekler: ayna, sakin su yüzeyi.

**2. Diffuse reflection (Dağınık yansıma):** Metal olmayan, mikroskobik olarak pürüzlü yüzeylerde olur. Işık yüzeyin altına biraz girer, saçılır ve her yöne dağılır. Örnekler: kâğıt, duvar boyası.
- **Ideal diffuse / Lambertian (İdeal dağınık / Lambert yüzeyi):** Her yönden bakıldığında **aynı parlaklıkta** görünen yüzeydir (slaytta "Lambertion" yazım hatası; doğrusu *Lambertian*).
- Ek bilgi: **Lambert's cosine law (Lambert kosinüs yasası).** Yansıyan şiddet $I \propto \cos\theta$ olur. Ama görünen alan da $\cos\theta$ ile küçüldüğü için radyans sabit kalır. Bu yüzden Lambert yüzeyi her açıdan eşit parlak görünür.

**3. Retroreflection (Geri yansıma):** Işığı **geldiği yöne geri** gönderen tasarlanmış yansımadır. Birden fazla yüzey kullanılır (köşe küp, küre). Örnekler: trafik levhaları, bisiklet reflektörleri, Ay'a bırakılan reflektörler. XR'de hareket takibi (motion capture) markerlarında kullanılır.

**4. Partial reflection/transmission (Kısmi yansıma/iletim):** Işığın bir kısmı yansır, bir kısmı geçer. Yüzey kaplamaları (coatings) ile kontrol edilir. Örnekler: yarı geçirgen aynalar, AR gözlüklerdeki **beam splitter (ışın ayırıcı)**. Böylece hem gerçek dünyayı hem sanal görüntüyü görürüz.

> 🎯 **Sınav Odağı:** Dört yansıma tipi ve örnekleri. Özellikle Lambertian tanımı ve retroreflection'ın nasıl çalıştığı.

---

## Bölüm 6: Kırılma (Refraction), Kırılma İndisi ve Tam İç Yansıma (Slayt 14–15)

### Refractive index (Kırılma indisi)
**Tanım:** Işığın boşluktaki hızının ortamdaki hızına oranı:
$$n = \frac{c}{v}$$

Boşlukta $n_0 = 1$ ve $v_0 = c = f\lambda_0 \approx 300{,}000$ km/s.

Bir ortama ($n > 1$) girildiğinde adım adım şunlar olur:

1. **Hız azalır:** $v = \dfrac{c}{n}$
2. **Frekans aynı kalır:** $f$ değişmez. Frekans kaynak tarafından belirlenir, ortam onu değiştiremez. Bu yüzden renk değişmez.
3. **Dalga boyu kısalır:** $v = f\lambda$ ve $f$ sabit olduğundan:
$$\lambda = \frac{v}{f} = \frac{c/n}{f} = \frac{\lambda_0}{n}$$
4. **Birikmiş faz değişir:** Z mesafesi boyunca dalga $Z/\lambda$ tane döngü yapar, her döngü $2\pi$ radyandır:
$$\Phi = \frac{2\pi Z}{\lambda_{\text{ortam}}} = \frac{2\pi Z}{\lambda_0/n} = \frac{2\pi n Z}{\lambda_0}$$
Slayttaki formülde paydadaki λ, **boşluktaki dalga boyu λ₀** olarak okunmalı.

**Optical path length (Optik yol uzunluğu)**, OPL = $nZ$. Aynı fiziksel mesafe camda havaya göre daha fazla faz biriktirir. Merceklerin çalışma prensibi budur: ortası kalın olduğu için merkezden geçen ışık daha fazla faz gecikmesi yaşar.

*Örnek:* λ₀ = 600 nm turuncu ışık, n = 1.5 olan cama giriyor:
- Hız: $v = 3\times10^8 / 1.5 = 2\times10^8$ m/s
- Dalga boyu: $\lambda = 600/1.5 = 400$ nm
- Frekans: değişmez, yaklaşık $5\times10^{14}$ Hz
- 1 mm cam kalınlığındaki faz: $\Phi = 2\pi \cdot 1.5 \cdot 10^{-3} / (600\times10^{-9}) = 5000\pi$ rad, yani 2500 tam dalga.

**Önemli not:** $n$ genellikle dalga boyuna bağlıdır, $n(\lambda_0)$. Buna dispersion (dağılım) denir ve Bölüm 7'de işlenecek.

### Snell's law (Snell kırılma yasası)
$$n_1 \sin\theta_1 = n_2 \sin\theta_2$$

Açılar yüzey normaline göre ölçülür.

- **$n_2 > n_1$ (hava → cam):** $\theta_2 < \theta_1$. Işın **normale yaklaşır**.
- **$n_1 > n_2$ (cam → hava):** $\theta_2 > \theta_1$. Işın **normalden uzaklaşır**.

*Ezber cümlesi:* "Yoğuna giren normale yaklaşır, seyreğe çıkan normalden kaçar."

*Örnek:* Havadan ($n_1=1$) cama ($n_2=1.5$) 30° ile gelen ışın:
$$\sin\theta_2 = \frac{1 \cdot \sin 30°}{1.5} = \frac{0.5}{1.5} = 0.333 \Rightarrow \theta_2 \approx 19.5°$$

### Total Internal Reflection, TIR (Tam iç yansıma) (Slayt 15)
Yoğun ortamdan seyrek ortama ($n_1 > n_2$) geçerken gelme açısını artırırsak kırılan ışın giderek yüzeye yatar.

**Critical angle (Kritik açı), $\theta_c$:** Kırılan ışının tam 90° ile yüzeye paralel gittiği gelme açısıdır. Snell'de $\theta_2 = 90°$ koyarsak:
$$n_1 \sin\theta_c = n_2 \sin 90° = n_2 \quad\Rightarrow\quad \sin\theta_c = \frac{n_2}{n_1}$$

**TIR şartları:**
1. $n_1 > n_2$ (yoğundan seyreğe)
2. $\theta_1 > \theta_c$

Bu şartlar sağlanırsa ışık hiç dışarı çıkmaz ve **%100 yansır**. Bu, en iyi aynadan bile daha verimlidir.

*Örnek:* Cam-hava ($n_1=1.5$, $n_2=1$):
$$\theta_c = \sin^{-1}(1/1.5) = \sin^{-1}(0.667) \approx 41.8°$$
Su-hava ($n=1.33$): $\theta_c \approx 48.8°$. Havuz altından yukarı bakınca dışarıyı sadece bir "pencere"den görmenizin sebebi budur.

> 📌 **Ana Fikir:** Kırılma, ışığın ortamlar arasında hız değiştirmesinden kaynaklanır. Frekans sabit kalır, dalga boyu ve hız $n$ katı küçülür. TIR yoğundan seyreğe, kritik açının üstünde olur.

> 🎯 **Sınav Odağı (çok önemli!):**
> - Snell yasası ile açı hesaplama.
> - Kritik açı formülü $\sin\theta_c = n_2/n_1$ ve TIR'in iki şartı.
> - Ortama girince **hangi büyüklük değişmez?** → Frekans.
> - $\lambda = \lambda_0/n$, $v = c/n$, $\Phi = 2\pi n Z/\lambda_0$.

---

## Bölüm 7: Mercekler, Prizmalar, Dağılım ve Dalga Kılavuzları (Slayt 16–19)

### Lenses (Mercekler) (Slayt 16–17)
- **Converging / convex lens (Yakınsak / dışbükey mercek):** Ortası kalın. Bir noktadan çıkan ışınları başka bir noktada toplar ve gerçek görüntü oluşturur.
- **Diverging / concave lens (Iraksak / içbükey mercek):** Ortası ince. Işınları dağıtır. Uzantıları (sarı kesikli çizgiler) kaynak tarafında bir **virtual image (sanal görüntü)** noktasında kesişir.

Işın merceğe girerken bir kez (hava → cam), çıkarken bir kez (cam → hava) Snell yasasına göre kırılır. Slayttaki kesikli çizgiler yüzey normalleridir.

**Ideal thin lens (İdeal ince mercek):** Kalınlığı ihmal edilir. **Aberration-free (sapınçsız)** kabul edilir:
- **Wavelength-independent (dalga boyundan bağımsız)**: Kromatik sapınç yok.
- **Angle (eccentricity)-independent (açıdan bağımsız)**: Eksen dışı noktalar da kusursuz odaklanır.

Gerçek mercekler bu ideal davranışı tam olarak göstermez.

**Focal length (Odak uzaklığı), $f$:** Paralel gelen ışınların toplandığı noktanın merceğe uzaklığı. Slayttaki sol şekilde paralel ışınlar mercekten $f$ uzaklıkta bir noktada toplanır. Farklı açılarla gelen paralel ışın demetleri ise aynı **focal plane (odak düzlemi)** üzerinde farklı noktalarda toplanır.

**Lensmaker's equation (Mercek yapımcısı denklemi):**
$$\frac{1}{f} = (n-1)\left(\frac{1}{R_1} - \frac{1}{R_2}\right)$$
⚠️ Slaytta sol tarafta $f$ yazılmış, doğrusu $1/f$. $R_1, R_2$ yüzeylerin eğrilik yarıçaplarıdır. Yüzey ne kadar kavisliyse (R küçükse) ve n ne kadar büyükse, $f$ o kadar kısa olur.

*Örnek:* $n=1.5$, $R_1 = 20$ mm, $R_2 = -20$ mm (simetrik bikonveks):
$$\frac{1}{f} = 0.5\left(\frac{1}{20} + \frac{1}{20}\right) = 0.5 \cdot 0.1 = 0.05 \Rightarrow f = 20\text{ mm}$$

### Thin lens equation (İnce mercek denklemi) ve basit kamera modeli (Slayt 17)
$$\frac{1}{f} = \frac{1}{d_f} + \frac{1}{l}$$
- $d_f$: Nesnenin (odaktaki düzlemin) merceğe uzaklığı
- $l$: Sensörün merceğe uzaklığı

Bu denklem sağlanırsa nesne sensör üzerinde **keskin** görüntülenir.

*Örnek:* $f = 20$ mm, nesne $d_f = 40$ mm'de:
$$\frac{1}{l} = \frac{1}{20} - \frac{1}{40} = \frac{1}{40} \Rightarrow l = 40\text{ mm}$$
Nesne $60$ mm'ye giderse: $1/l = 1/20 - 1/60 = 2/60 \Rightarrow l = 30$ mm. Bu iki örnek ileriki slaytlarda (59–60) aynen kullanılıyor.

**Kamera modeli şeklinden çıkan noktalar:**
- Mor nesne tam $d_f$ düzleminde olduğu için sensörde **tek bir noktaya** odaklanır.
- Yeşil (daha yakın) ve kırmızı (daha uzak) nesnelerin ışınları sensörden önce veya sonra kesişir. Sensörde nokta değil **leke (blur)** oluşur. Bu lekeye **circle of confusion (bulanıklık dairesi)** denir.
- **Depth of field (Alan derinliği):** Bulanıklık lekesinin **sensör piksel aralığından (pixel pitch)** küçük kaldığı derinlik aralığıdır. Leke bir pikselden küçükse sensör farkı ayırt edemez ve görüntü "keskin" sayılır.
- Görüntü **ters döner**. Üstteki nesne sensörün altına düşer.

*Ek bilgi:* Diyafram (aperture) küçüldükçe ışın konisi daralır, bulanıklık lekesi küçülür ve alan derinliği **artar**. Portre fotoğraflarında geniş diyaframla arka planın bulanıklaştırılması bu yüzdendir.

### Prisms (Prizmalar) ve retroreflector (Slayt 16)
- Normal prizma: Işını iki yüzeyde kırarak saptırır.
- **Retro-reflector prizma:** Işın cam içinde iki yüzeye **45°** ile çarpar. Cam için $\theta_c \approx 41.8°$ ve $45° > 41.8°$ olduğundan iki kez TIR olur ve ışın geldiği yöne paralel geri döner. Ayna kaplamasına gerek yoktur. Dürbünlerdeki prizmalar da bu prensiple çalışır.

### Dispersion (Dağılım / Dispersiyon) (Slayt 18)
**Tanım:** Kırılma indisinin dalga boyuna bağlı olması, $n = n(\lambda)$.

Normal camlarda **kısa dalga boyu (mavi/mor) için $n$ daha büyüktür**. Mor ışık daha çok kırılır, kırmızı daha az. Beyaz ışık prizmadan geçince renklerine ayrılır. Gökkuşağı da su damlalarında aynı şekilde oluşur.

*Kamera ve XR için sonucu:* **Chromatic aberration (Renk sapınçı).** Merceğin odak uzaklığı renge göre değişir ve görüntüde renkli saçaklar oluşur. VR gözlüklerinde bu, yazılımla ters bozulma uygulanarak düzeltilir.

### Waveguide (Dalga kılavuzu) (Slayt 19)
AR gözlüklerinin (HoloLens, Magic Leap, Lumus gibi) kalbidir.

Çalışma adımları:
1. **In-coupling (İçeri bağlama):** Bir prizma ışığı ince cam plakaya, kritik açıdan büyük bir açıyla sokar.
2. **TIR ile taşıma:** Işık cam plakanın içinde üst ve alt yüzeylerde tekrar tekrar tam iç yansıma yaparak ilerler ve kayıpsız taşınır.
3. **Out-coupling (Dışarı bağlama):** **Semi-reflective mirrors (yarı yansıtıcı aynalar)** ışığın bir kısmını göze doğru dışarı yönlendirir, kalanını devam ettirir. Birden fazla ayna kullanılarak görüntü göz bölgesinde genişletilir. Buna **exit pupil expansion (çıkış göz bebeği genişletme)** denir.
4. Cam şeffaf olduğu için kullanıcı gerçek dünyayı da görür.

Optik fiberler de TIR ile aynı şekilde çalışır.

> 📌 **Ana Fikir:** Mercekler ve prizmalar kırılmayla, retroreflector ve waveguide'lar TIR ile çalışır. İnce mercek denklemi keskin görüntü koşuludur. Dispersion renk sapınçının nedenidir.

> 🎯 **Sınav Odağı:**
> - $1/f = 1/d_f + 1/l$ ile hesaplama.
> - Depth of field tanımı (blur ≤ piksel aralığı).
> - Waveguide'ın çalışma prensibi (TIR + yarı yansıtıcı aynalar).
> - Dispersion nedir, hangi renk daha çok kırılır?
> - Retroreflector prizma neden ayna kaplaması gerektirmez? (45° > θc → TIR)

---

## Bölüm 8: Gradient Index ve Işın Optiğinin Sınırları (Slayt 20–21)

### Gradient index, GRIN (Değişken kırılma indisli ortam)
Kırılma indisi uzayda **sürekli değişen** ortamdır. Slayttaki şekilde $n$ merkezde en yüksek (koyu renk), kenarlara doğru azalıyor (çan eğrisi profili).

Bu ortamda ışın sürekli olarak çok küçük kırılmalar yaşar (kesikli çizgiler her ince katmanı temsil eder) ve sonuçta **eğri bir yol** izler.

**Kural:** Işın her zaman **yüksek indisli bölgeye doğru bükülür**. Kenara giden ışın düşük $n$ bölgesinde giderek yataylaşır, TIR ile geri döner ve merkeze yönelir. Böylece ışık kendiliğinden merkezde tutulur.

Uygulamalar ve örnekler:
- **GRIN lensler**: Düz yüzeyli ama odaklayan mercekler (endoskoplar, fiber bağlantıları).
- **Graded-index optik fiberler.**
- **Serap (mirage):** Sıcak asfalt üzerindeki havanın indisi yükseklikle değişir ve gökyüzünden gelen ışık bükülür. Yolda "su" görmemizin sebebi budur.

### Işın optiğinin sınırı (Slayt 21)
Işınlar **kırınım yapmaz ve girişim yapmaz**. Yapılar dalga boyu ölçeğine yaklaştığında (ray optics rejiminin dışında) bu ciddi bir sorun olur ve dalga optiğine geçmek gerekir.

> 🎯 **Sınav Odağı:** GRIN ortamda ışın hangi yöne bükülür? (Yüksek $n$'ye doğru.) Işın optiğinin dört varsayımı ve açıklayamadığı iki olay (kırınım, girişim).

---

## Bölüm 9: Light Field Yayılımı ve Dönüşümü, Matris Optiği (Slayt 22–23)

Bu bölüm sınav açısından **çok önemli**. Adım adım gidelim.

Bir ışını 4D vektörle temsil ediyoruz: $[s, t, \theta, \phi]^T$. Burada $(s,t)$ düzlemdeki konum, $(\theta,\phi)$ yön açılarıdır.

**Paraxial approximation (Paraksiyel yaklaşım):** Işınların optik eksene **küçük açılarla** gittiği varsayılır. Bu durumda $\tan\theta \approx \sin\theta \approx \theta$ (radyan) olur ve her şey lineerleşir.

$s$-$\theta$ ile $t$-$\phi$ birbirinden bağımsız olduğu için 4×4 matris aslında iki ayrı 2×2 sistemdir. Açıklamayı 2D (s, θ) üzerinden yapalım.

### Adım 1: Serbest uzayda yayılım (Free-space propagation)
Işın $a$ mesafesi boyunca düz gider:
- **Konum değişir:** $s_2 = s_1 + a\tan\theta_1 \approx s_1 + a\,\theta_1$
- **Açı değişmez:** $\theta_2 = \theta_1$

Matris formunda:
$$\begin{bmatrix} s_2 \\ \theta_2 \end{bmatrix} = \begin{bmatrix} 1 & a \\ 0 & 1 \end{bmatrix}\begin{bmatrix} s_1 \\ \theta_1 \end{bmatrix}$$

4D hali slayttaki **propagation matrix (yayılım matrisi)**:
$$\begin{bmatrix} 1 & 0 & a & 0 \\ 0 & 1 & 0 & a \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$

### Slayttaki denklemin anlamı
$$L_2\!\left(M\begin{bmatrix} s_1\\t_1\\\theta_1\\\phi_1\end{bmatrix}\right) = L_1\!\left(\begin{bmatrix} s_1\\t_1\\\theta_1\\\phi_1\end{bmatrix}\right)$$

Okunuşu: "Birinci düzlemde $(s_1,\theta_1)$ koordinatındaki ışın, ikinci düzlemde $M$ ile dönüştürülmüş koordinata gider ve **radyansı aynı kalır**."

Yani light field'ın değerleri değişmez, sadece **koordinatları yeniden düzenlenir (shear / kayma)**. Bu, "radyans ışın boyunca sabit" kuralının matematiksel ifadesidir.

*Sezgisel örnek:* Dik giden ışın ($\theta=0$) $a$ kadar ilerledikten sonra yine aynı $s$'te kalır. 0.1 rad açılı ışın ise $a = 100$ mm sonra $s$ yönünde 10 mm kayar.

### Adım 2: İnce mercek dönüşümü (Thin lens transmittance matrix)
İnce merceğin iki yüzü arasında mesafe yoktur:
- **Konum değişmez:** $s_3 = s_2$
- **Açı, konuma göre değişir:** $\theta_3 = \theta_2 - \dfrac{s_2}{f}$

Neden böyle? Eksene paralel gelen ($\theta_2 = 0$) ve $s_2$ yüksekliğinden geçen ışın odak noktasına gitmeli. $f$ mesafede eksene ulaşması için açısı $-s_2/f$ olmalı. Merkezden geçen ışın ($s_2 = 0$) ise sapmaz.

$$\begin{bmatrix} s_3 \\ \theta_3 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ -1/f & 1 \end{bmatrix}\begin{bmatrix} s_2 \\ \theta_2 \end{bmatrix}$$

4D hali slayttaki gibi: üçüncü satırda $-1/f$ birinci sütunda, dördüncü satırda $-1/f$ ikinci sütunda.

### Adım 3: Tüm sistem (a → mercek → b)
Matrisleri **sağdan sola** çarparız (ışın önce ilk işleme uğrar):
$$M_{\text{sistem}} = \underbrace{\begin{bmatrix} 1 & b \\ 0 & 1 \end{bmatrix}}_{\text{yayılım } b}\underbrace{\begin{bmatrix} 1 & 0 \\ -1/f & 1 \end{bmatrix}}_{\text{mercek}}\underbrace{\begin{bmatrix} 1 & a \\ 0 & 1 \end{bmatrix}}_{\text{yayılım } a}$$

Önce son iki matrisi çarpalım:
$$\begin{bmatrix} 1 & 0 \\ -1/f & 1 \end{bmatrix}\begin{bmatrix} 1 & a \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} 1 & a \\ -1/f & 1 - a/f \end{bmatrix}$$

Sonra soldan yayılım $b$:
$$M_{\text{sistem}} = \begin{bmatrix} 1 - \frac{b}{f} & a + b - \frac{ab}{f} \\[4pt] -\frac{1}{f} & 1 - \frac{a}{f} \end{bmatrix}$$

**Şimdi güzel kısım:** Keskin görüntü oluşması için, nesnedeki bir noktadan **hangi açıyla çıkarsa çıksın** tüm ışınlar sensörde **aynı noktaya** gitmeli. Yani $s_4$, $\theta_1$'e bağlı olmamalı. Bunun için sağ üst eleman sıfır olmalı:
$$a + b - \frac{ab}{f} = 0 \;\Rightarrow\; a + b = \frac{ab}{f} \;\Rightarrow\; \frac{1}{f} = \frac{1}{a} + \frac{1}{b}$$

İnce mercek denklemini matrislerden türetmiş olduk! 🎉

Bu koşulda **magnification (büyütme)** sol üst elemandır:
$$m = 1 - \frac{b}{f} = -\frac{b}{a}$$

*Örnek:* $a = b = 40$ mm, $f = 20$ mm: $m = 1 - 40/20 = -1$. Görüntü aynı boyutta ama **ters**. Slayt 46 ve sonrasında "TAU" yazısının ters dönmüş "UAT" olarak görünmesinin sebebi tam olarak bu.

*Bonus örnek:* Nesne odakta ($a = f$) olursa sağ alt eleman $1 - a/f = 0$ olur. Bu durumda çıkış açısı sadece başlangıç konumuna bağlıdır: bir noktadan çıkan tüm ışınlar paralel çıkar. Buna **collimation (paralelleştirme)** denir. VR gözlüklerinde ekran merceğin odağına yakın konur ki görüntü "uzaktan" geliyormuş gibi algılansın.

Bu yönteme literatürde **ray transfer matrix / ABCD matrix (ışın aktarım matrisi)** denir.

> 📌 **Ana Fikir:** Paraksiyel yaklaşımda yayılım ve ince mercek birer **lineer matristir**. Optik sistem = matrislerin çarpımı. Radyans korunur, sadece koordinatlar dönüşür.

> 🎯 **Sınav Odağı:**
> - Yayılım matrisi ve mercek matrisini yazabilmek.
> - Matrislerin hangi sırayla çarpıldığı (sağdan sola).
> - $L_2(M\mathbf{x}) = L_1(\mathbf{x})$ ifadesinin anlamı (radyans korunumu).
> - Sistem matrisinden görüntüleme koşulunu çıkarma.

---

## Bölüm 10: Dalga Olarak Işık: Girişim ve Kırınım (Slayt 24–29)

### Interference (Girişim): Young'ın çift yarık deneyi (Slayt 25–26)
**Thomas Young**, 1800'lerin başında ışığın dalga olduğunu kanıtladı.

**Deney:** Tek bir kaynaktan gelen ışık iki dar yarıktan geçer. Ekranda ne görülür?
- **Ray optics tahmini (sarı oklar):** Sadece iki parlak şerit.
- **Gerçekte:** Çok sayıda parlak-karanlık şerit (**fringes, saçaklar**).

**Neden?** İki yarıktan çıkan dalgalar ekranın bir noktasına farklı mesafeler ($d_1$, $d_2$) kat ederek ulaşır. Yol farkı faz farkı yaratır ve dalgalar ya birbirini güçlendirir ya da söndürür.

**Superposition principle (Üst üste binme ilkesi):** Dalgaların genlikleri toplanır, $U = U_1 + U_2$. Şiddet ise:
$$I = |U_1 + U_2|^2 = |U_1|^2 + |U_2|^2 + 2|U_1||U_2|\cos(\Delta\Phi)$$
Son terim **interference term (girişim terimi)** olarak adlandırılır. Faz farkına bağlı olarak pozitif ya da negatif olur. Slayt 53'te bu "cross-term" olarak tekrar karşımıza çıkacak.

**Constructive interference (Yapıcı girişim), parlak saçak:**
$$d_1 - d_2 = n\lambda, \quad n = 0, \pm1, \pm2, \ldots$$
⚠️ Buradaki $n$ bir **tam sayı** (girişim mertebesi), kırılma indisi değil!

**Destructive interference (Yıkıcı girişim), karanlık saçak:**
$$d_1 - d_2 = \left(n + \tfrac{1}{2}\right)\lambda$$

**Ek formül (saçak aralığı):** Yarıklar arası mesafe $D$, ekran uzaklığı $L$ ise küçük açılar için:
$$\Delta y = \frac{\lambda L}{D}$$
*Örnek:* λ = 500 nm, D = 0.5 mm, L = 1 m ise $\Delta y = 500\times10^{-9} \cdot 1 / 0.5\times10^{-3} = 1$ mm.

Slayt 26'daki grafikte merkezdeki tepeler yüksek, kenarlara doğru azalıyor. Bunun nedeni her yarığın kendi kırınım deseninin girişim desenini zarflamasıdır.

### Diffraction (Kırınım): Fresnel'in tek yarık deneyi (Slayt 27–29)
**Augustin-Jean Fresnel**, 1800'lerin başı.

**Tanım:** Dalganın bir engel veya açıklıktan geçerken **yayılması, kenarlardan bükülmesi**. Geometrik gölge bölgesine de ışık girer.

- **Ray optics tahmini:** Yarık genişliğinde düz bir ışık şeridi.
- **Gerçekte:** Işık koni şeklinde yayılır ve ekranda yan tepecikleri olan bir **diffraction pattern (kırınım deseni)** oluşur.

Kırınımı **Huygens–Fresnel principle (Huygens–Fresnel ilkesi)** ile anlayabiliriz: Açıklıktaki her nokta yeni bir küresel dalga kaynağı gibi davranır. Bu dalgaların girişimi kırınım desenini oluşturur. Yani kırınım aslında sonsuz sayıda kaynağın girişimidir.

**Slayt 29, en önemli kırınım sezgisi:** Aynı λ ile farklı yarık genişlikleri:
- **0.5 µm** (λ civarı): Işık her yöne neredeyse yarım küre şeklinde yayılır. Ray optics tamamen yanlış.
- **1 µm**: Geniş koni.
- **2 µm**: Daha dar koni. Geometrik optiğe yaklaşıyor.

**Kural:** Yayılma açısı $\theta \approx \dfrac{\lambda}{a}$ ($a$: yarık genişliği). **Açıklık küçüldükçe kırınım artar.**

Tek yarıkta ilk karanlık nokta: $a\sin\theta = \lambda$.

*Örnek (λ = 500 nm):*
- $a = 2$ µm: $\sin\theta = 0.25 \Rightarrow \theta \approx 14.5°$
- $a = 1$ µm: $\sin\theta = 0.5 \Rightarrow \theta = 30°$
- $a = 0.5$ µm: $\sin\theta = 1 \Rightarrow \theta = 90°$, yani ışık tamamen yayılır.
- $a = 1$ mm: $\theta \approx 0.03°$, pratikte hiç yayılmaz. Ray optics geçerli.

*XR bağlantısı:* Ekranlardaki piksel boyutları küçüldükçe (mikro-ekranlar, hologram ekranları) kırınım önemli hale gelir. Ayrıca kamera diyaframı çok küçültülürse kırınım nedeniyle görüntü bulanıklaşır (diffraction limit, slayt 59–60'ta gelecek).

> 📌 **Ana Fikir:** Girişim, dalgaların genlik toplamından doğar ($|U_1+U_2|^2$). Kırınım ise açıklıktan geçen dalganın yayılmasıdır ve açıklık λ'ya yaklaştıkça baskın hale gelir. Ray optics ikisini de açıklayamaz.

> 🎯 **Sınav Odağı:**
> - Yapıcı ($n\lambda$) ve yıkıcı ($(n+\frac12)\lambda$) girişim koşulları.
> - Açıklık küçülünce kırınım artar ($\theta \sim \lambda/a$).
> - Young: girişim, çift yarık. Fresnel: kırınım, tek yarık.
> - Ray optics ne zaman geçersiz kalır? (Yapı boyutu ≈ λ.)

---

## Bölüm 11: Maxwell Denklemleri ve Skaler Dalga Denklemi (Slayt 30–31)

### Maxwell's equations (Maxwell denklemleri) (Slayt 30)
**James Clerk Maxwell** (1831–1879), elektrik ve manyetizmayı birleştirdi ve ışığın bir **elektromanyetik dalga** olduğunu gösterdi.

Semboller:
- **$\mathbf{E}$**: Electric field (Elektrik alan)
- **$\mathbf{B}$**: Magnetic field (Manyetik alan)
- **$\rho$**: Charge density (Yük yoğunluğu)
- **$\mathbf{J}$**: Current density (Akım yoğunluğu)
- **$\epsilon$**: Permittivity (Elektriksel geçirgenlik)
- **$\mu$**: Permeability (Manyetik geçirgenlik)

Dört denklem ve anlamları:

| Denklem | İsim | Fiziksel anlamı |
|---|---|---|
| $\nabla\cdot\mathbf{E} = \dfrac{\rho}{\epsilon}$ | Gauss yasası | Elektrik alan yüklerden çıkar (kaynak yüklerdir) |
| $\nabla\cdot\mathbf{B} = 0$ | Manyetik Gauss yasası | Manyetik monopol yoktur. B alan çizgileri kapalıdır |
| $\nabla\times\mathbf{E} = -\dfrac{\partial\mathbf{B}}{\partial t}$ | Faraday yasası | Değişen manyetik alan, elektrik alan üretir |
| $\nabla\times\mathbf{B} = \mu\mathbf{J} + \mu\epsilon\dfrac{\partial\mathbf{E}}{\partial t}$ | Ampère–Maxwell yasası | Akım ve değişen elektrik alan, manyetik alan üretir |

Kilit nokta: Son iki denklem birbirini besler. Değişen E, B üretir. Değişen B de E üretir. Bu karşılıklı üretim **kendi kendini taşıyan bir dalga** oluşturur. Işık budur!

### Dalga denkleminin türetilmesi (adım adım)
Slayt doğrudan sonucu veriyor. Arada ne olduğunu görelim.

**Adım 1:** Boş uzayda yük ve akım yoktur: $\rho = 0$, $\mathbf{J} = 0$. Bu durumda:
$$\nabla\cdot\mathbf{E} = 0, \qquad \nabla\times\mathbf{B} = \mu\epsilon\frac{\partial\mathbf{E}}{\partial t}$$

**Adım 2:** Faraday yasasının iki tarafının da rotasyonelini (curl) alalım:
$$\nabla\times(\nabla\times\mathbf{E}) = -\frac{\partial}{\partial t}(\nabla\times\mathbf{B})$$

**Adım 3:** Sağ tarafa Ampère–Maxwell'i koyalım:
$$\nabla\times(\nabla\times\mathbf{E}) = -\mu\epsilon\frac{\partial^2\mathbf{E}}{\partial t^2}$$

**Adım 4:** Vektör özdeşliğini kullanalım: $\nabla\times(\nabla\times\mathbf{E}) = \nabla(\nabla\cdot\mathbf{E}) - \nabla^2\mathbf{E}$. Ayrıca $\nabla\cdot\mathbf{E} = 0$ olduğundan:
$$-\nabla^2\mathbf{E} = -\mu\epsilon\frac{\partial^2\mathbf{E}}{\partial t^2}$$

**Adım 5:** Sonuç, slayttaki **wave equation (dalga denklemi)**:
$$\frac{\partial^2\mathbf{E}}{\partial x^2} + \frac{\partial^2\mathbf{E}}{\partial y^2} + \frac{\partial^2\mathbf{E}}{\partial z^2} - \mu\epsilon\frac{\partial^2\mathbf{E}}{\partial t^2} = 0$$

Aynı denklem $\mathbf{B}$ için de geçerlidir.

**Denklemin yorumu:** Genel dalga denklemi $\nabla^2 u - \dfrac{1}{v^2}\dfrac{\partial^2 u}{\partial t^2} = 0$ şeklindedir. Karşılaştırınca:
$$\mu\epsilon = \frac{1}{v^2} \Rightarrow v = \frac{1}{\sqrt{\mu\epsilon}}$$
Boşlukta $c = \dfrac{1}{\sqrt{\mu_0\epsilon_0}} \approx 3\times10^8$ m/s. Maxwell bu hesabı yapıp ışık hızını bulduğunda ışığın EM dalga olduğunu anladı.

Bir ortamda ise:
$$n = \frac{c}{v} = \sqrt{\frac{\mu\epsilon}{\mu_0\epsilon_0}} = \sqrt{\epsilon_r\mu_r}$$
Kırılma indisi böylece malzemenin elektromanyetik özelliklerine bağlanmış olur. Bölüm 6 ile güzel bir bağlantı.

Slayttaki görsel: E (kırmızı) ve B (mavi) birbirine ve yayılma yönüne diktir. Bu tür dalgalara **transverse wave (enine dalga)** denir.

### Scalar wave equation (Skaler dalga denklemi) (Slayt 31)
Vektörel dalga denklemi aslında **üç bağımsız** denklemdir, her bileşen için bir tane ($E_x$, $E_y$, $E_z$). Laplasyen her bileşene ayrı ayrı etki eder ve bileşenler birbirine karışmaz.

O halde hepsi **aynı formdaki** denklemi sağlıyorsa, tek bir genel skaler fonksiyon $U(x,y,z,t)$ yazabiliriz:
$$\frac{\partial^2 U}{\partial x^2} + \frac{\partial^2 U}{\partial y^2} + \frac{\partial^2 U}{\partial z^2} - \mu\epsilon\frac{\partial^2 U}{\partial t^2} = 0$$

**Scalar wave optics (Skaler dalga optiği):** Polarizasyonu ihmal eden, ışığı tek bir kompleks skaler alan $U$ ile temsil eden yaklaşımdır.

**Ne kaybederiz?** Polarizasyon bilgisini.

**Ne kazanırız?** Çok daha basit matematik. Hâlâ **genlik, faz, kırınım ve girişimi** modelleyebiliriz.

**Ne zaman geçerli?** (Ek bilgi, Goodman'ın kitabından)
- Ortam **lineer, izotropik, homojen** ise,
- Açıklıklar dalga boyuna göre büyükse,
- Gözlem açıklıktan yeterince uzaktaysa.

Sınırlarda (ör. bileşenlerin birbirine bağlandığı keskin kenarlar) yaklaşım tam doğru olmaz, ama çoğu görüntüleme probleminde çok iyi çalışır.

> 📌 **Ana Fikir:** Maxwell denklemleri → (boş uzay) → vektörel dalga denklemi → (polarizasyonu ihmal et) → skaler dalga denklemi. Dersin geri kalanındaki tüm dalga hesapları (küresel dalga, düzlem dalga, Fresnel, ASM) bu skaler denklemin çözümleridir.

> 🎯 **Sınav Odağı:**
> - Dört Maxwell denkleminin fiziksel anlamları.
> - Dalga denklemindeki $\mu\epsilon = 1/v^2$ ilişkisi.
> - Skaler dalga optiğine geçerken hangi varsayım yapılır? (Polarizasyon ihmal edilir. Bileşenler bağımsız kabul edilir.)
> - Vektör alan ile skaler alan farkı.

---

## 🧠 Kısım 1 Özeti: Ezberlenmesi Gereken Zincir

```
Kuantum ⊃ EM optik ⊃ Skaler dalga ⊃ Işın optiği
                │              │              │
          polarizasyon   kırınım/girişim   yansıma/kırılma
```

### Formül kartı (Kısım 1)

| Konu | Formül |
|---|---|
| Dalga ilişkisi | $c = f\lambda$ |
| Şiddet | $I = \lvert U\rvert^2$ |
| Kırılma indisi | $n = c/v$, $\lambda = \lambda_0/n$, $f$ sabit |
| Faz | $\Phi = 2\pi n Z/\lambda_0$ |
| Snell | $n_1\sin\theta_1 = n_2\sin\theta_2$ |
| Kritik açı | $\sin\theta_c = n_2/n_1$ ($n_1>n_2$) |
| İnce mercek | $1/f = 1/d + 1/l$ |
| Mercek yapımcısı | $1/f = (n-1)(1/R_1 - 1/R_2)$ |
| Yayılım matrisi | $\begin{bmatrix}1&a\\0&1\end{bmatrix}$ |
| Mercek matrisi | $\begin{bmatrix}1&0\\-1/f&1\end{bmatrix}$ |
| Yapıcı girişim | $d_1 - d_2 = n\lambda$ |
| Kırınım açısı | $\theta \approx \lambda/a$ |
| Dalga hızı | $v = 1/\sqrt{\mu\epsilon}$ |

### ✍️ Kendini Test Et (Kısım 1)
1. Kırmızı ışık (700 nm) suya ($n = 1.33$) giriyor. Sudaki dalga boyu ve frekansı nedir?
2. Elmasın kırılma indisi 2.42. Elmas-hava kritik açısı kaçtır? Elmasların neden bu kadar parladığını TIR ile açıkla.
3. $f = 50$ mm'lik mercekle 2 m'deki nesneyi keskin çekmek için sensör nerede olmalı?
4. Plenoptik fonksiyon neden 7D'dir, light field neden 4D'ye düşer?
5. Matris yöntemiyle $a = 30$ mm, $f = 20$ mm için görüntü mesafesi $b$ ve büyütme $m$ nedir?
6. 1 µm ve 1 mm genişliğindeki iki yarıktan hangisinde ray optics daha geçerlidir? Neden?

<details><summary>Cevaplar</summary>

1. λ = 700/1.33 ≈ 526 nm. Frekans değişmez: ≈ 4.29×10¹⁴ Hz.
2. θc = sin⁻¹(1/2.42) ≈ 24.4°. Kritik açı küçük olduğu için ışın içeride çok kez TIR yapar, sonra kesilmiş yüzeylerden dışarı çıkar. Parlaklık buradan gelir.
3. 1/l = 1/50 − 1/2000 → l ≈ 51.3 mm.
4. Parametreler: konum (3), yön (2), λ, t. t ve λ sabitlenir. Convex hull dışında radyans ışın boyunca sabit olduğu için bir boyut daha düşer.
5. 1/b = 1/20 − 1/30 = 1/60 → b = 60 mm. m = 1 − 60/20 = −2 (2 kat büyük, ters).
6. 1 mm'de, çünkü a ≫ λ olduğundan kırınım ihmal edilebilir (θ ≈ 0.03°).
</details>

---

# KISIM 2 (Slayt 32–62)

Bu kısımda iki ana blok var. İlki, dalga optiğinin hesaplama tarafı: dalga primitifleri, kırınım integralleri, ASM, ayrık simülasyon ve modülasyon. İkincisi görüntüleme sistemleri: PSF, koherent/inkoherent görüntüleme, ATF/OTF/MTF ve kırınım limiti.

Önceki kısmın son noktası şuydu: tüm hesaplarımız **skaler dalga denklemi**nin çözümleri. Şimdi bu denklemin iki temel çözümüyle başlıyoruz.

---

## Bölüm 12: Dalga Primitifleri: Küresel ve Düzlem Dalga (Slayt 32–33)

Bu iki dalga "yapı taşı" (primitive) olarak adlandırılır, çünkü **her karmaşık dalga alanı bunların toplamı olarak yazılabilir**. Slayt 34 küresel dalgaları, slayt 40 (ASM) düzlem dalgaları kullanır.

### Ön tanımlar
- **Wavefront (Dalga cephesi):** Fazın aynı olduğu noktaların oluşturduğu yüzey. Slayttaki beyaz halkalar dalga cepheleridir. Ardışık iki cephe arası mesafe λ'dır.
- **Wavenumber (Dalga sayısı):** $k = \dfrac{2\pi}{\lambda}$. Birim mesafede biriken faz (rad/m).
- **Angular frequency (Açısal frekans):** $\omega = 2\pi f = \dfrac{2\pi}{\lambda}c$. Slaytta $w$ olarak yazılmış.
- **Phasor representation (Fazör gösterimi):** Tek renkli (monokromatik) ışıkta zaman bağımlılığı her yerde aynıdır: $e^{-j\omega t}$. Bu terim bilgi taşımadığı için atılır ve sadece uzaysal kısım $U(\mathbf{x})$ ile çalışılır. Gerçek alan $\text{Re}\{U(\mathbf{x})e^{-j\omega t}\}$ şeklinde geri elde edilir.

### Spherical wave (Küresel dalga) (Slayt 32)
Bir **noktasal kaynaktan** $(x_0,y_0,z_0)$ her yöne yayılan dalgadır.

$$U(\mathbf{x},t) = \frac{\exp\{j(kr - \omega t)\}}{r} \quad\xrightarrow{\text{fazör}}\quad U(\mathbf{x}) = \frac{\exp\{jkr\}}{r}$$
$$r = \sqrt{(x-x_0)^2 + (y-y_0)^2 + (z-z_0)^2}$$

Adım adım okuyalım:
1. $r$: kaynaktan gözlem noktasına olan mesafe.
2. $\exp\{jkr\}$: Faz $kr$ ile artar. Aynı $r$'deki tüm noktalar aynı fazdadır, yani dalga cepheleri **küreler**dir.
3. $1/r$: Genlik mesafeyle azalır.

⚠️ **Slayttaki düzeltme:** Slaytta payda $r^2$ yazılmış. Fiziksel olarak doğrusu **genlik ∝ 1/r**, dolayısıyla **şiddet ∝ 1/r²**'dir (ters kare yasası). Enerji korunumu bunu gerektirir: toplam güç $I \cdot 4\pi r^2$ sabit kalmalı, bu yüzden $I \propto 1/r^2$ ve $|U| \propto 1/r$. Ayrıca zaman teriminde $j$ parantezin tamamına çarpılmalı: $\exp\{j(kr - \omega t)\}$.

### Plane wave (Düzlem dalga) (Slayt 33)
Dalga cepheleri **paralel düzlemler** olan dalgadır. Çok uzaktaki bir kaynağın (ör. Güneş) ışığı pratikte düzlem dalgadır.

$$U(\mathbf{x}) = \exp\{j\mathbf{k}^T\mathbf{x}\} = \exp\{j(k_x x + k_y y + k_z z)\}$$

- **Wave vector (Dalga vektörü)**, $\mathbf{k} = [k_x, k_y, k_z]^T$: Yayılma yönünü gösterir ve dalga cephelerine diktir.
- Büyüklüğü sabittir: $k_x^2 + k_y^2 + k_z^2 = |\mathbf{k}|^2 = k^2 = \left(\dfrac{2\pi}{\lambda}\right)^2$
- Düzlem dalganın genliği her yerde aynıdır ve uzaklıkla azalmaz.

Yön açılarıyla bağlantı: Dalga x-z düzleminde z eksenine $\theta$ açısıyla gidiyorsa $k_x = k\sin\theta$ ve $k_z = k\cos\theta$ olur.

**Propagating vs. evanescent waves (Yayılan ve sönümlenen dalgalar):** $k_z$'yi çekelim:
$$k_z = \sqrt{k^2 - k_x^2 - k_y^2}$$

- $k_x^2 + k_y^2 < k^2 = \dfrac{4\pi^2}{\lambda^2}$ ise $k_z$ **reel** olur ve dalga z yönünde ilerler. Buna **propagating wave (yayılan dalga)** denir. Slayttaki koşul budur.
- $k_x^2 + k_y^2 > k^2$ ise $k_z$ **sanal** olur, $k_z = j\alpha$. Bu durumda $e^{jk_z z} = e^{-\alpha z}$ olur ve dalga ilerlemez, z ile **üstel olarak söner**. Buna **evanescent wave (sönümlenen dalga)** denir. Birkaç dalga boyu sonra pratikte yok olur.

*Sezgi:* $k_x = k\sin\theta$ olduğundan $k_x$ en fazla $k$ olabilir (θ = 90°). Daha yüksek $k_x$, "90°'den daha eğik" bir yön demektir ve fiziksel olarak mümkün değildir. Bu yüzden λ/2'den daha ince detaylar uzağa taşınamaz. Bu, optik çözünürlüğün temel sınırıdır.

### Mercekle bağlantı (her iki slayttaki küçük şekil)
Merceğin **odak noktasına** konan noktasal kaynak küresel dalga yayar. Mercek bu küresel dalga cephelerini **düzlem dalga cephelerine** çevirir. Bu, ray optics'teki "odaktan çıkan ışınlar paralel çıkar" (collimation) kuralının dalga optiğindeki karşılığıdır. Işınlar her zaman dalga cephelerine diktir (slayttaki dik açı işaretleri).

*Örnek:* λ = 500 nm için $k = 2\pi/(500\times10^{-9}) \approx 1.26\times10^7$ rad/m. Yani 1 mm'de yaklaşık 2000 dalga sığar.

> 📌 **Ana Fikir:** Küresel dalga noktasal kaynağı, düzlem dalga tek bir yönü temsil eder. İkisi de skaler dalga denkleminin çözümüdür ve karmaşık alanları ayrıştırmak için temel yapı taşlarıdır.

> 🎯 **Sınav Odağı:**
> - $k = 2\pi/\lambda$, $\omega = 2\pi c/\lambda$.
> - Küresel dalga formülü ve $r$'nin tanımı. Genlik $1/r$, şiddet $1/r^2$.
> - Düzlem dalga, $|\mathbf{k}| = k$ koşulu.
> - Yayılan dalga koşulu $k_x^2 + k_y^2 < 4\pi^2/\lambda^2$ ve evanescent dalga kavramı.
> - Fazör gösterimi nedir, neden kullanılır?

---

## Bölüm 13: Bir Sahnenin Kırınım Alanı: Nokta Bulutu Yöntemi (Slayt 34)

**Soru:** Bir 3D nesnenin $z = z_0$ düzleminde oluşturduğu dalga alanı nedir?

**Cevap 1, superposition (üst üste binme):** Nesneyi çok sayıda noktasal kaynağa (point cloud, nokta bulutu) böleriz. Her nokta küresel dalga yayar. Düzlemdeki toplam alan bunların toplamıdır.

Doğru formül:
$$U_0(x,y) = \sum_n a_n \frac{\exp\left\{j\dfrac{2\pi}{\lambda} r_n\right\}}{r_n}, \qquad r_n = \sqrt{(x-x_n)^2 + (y-y_n)^2 + (z_0-z_n)^2}$$

- $a_n$: n'inci noktanın kompleks genliği (parlaklık ve başlangıç fazı).
- $\frac{2\pi}{\lambda}r_n = k r_n$: o noktadan gelen dalganın fazı.

⚠️ **Slayttaki yazım hataları:** (1) Köşeli parantez içindeki ifadenin karekökü alınmalı, yani mesafe $r_n$ olmalı. (2) Son terim $(z_0 - x_n)$ değil $(z_0 - z_n)$ olmalı. (3) Genlik zayıflaması $1/r_n$ yazılmamış. Uzak ve yakın noktalar için çoğu zaman ihmal edilir, ama faz için karekök şart.

**Uygulama:** **Computer-Generated Holography, CGH (Bilgisayarla üretilmiş holografi).** Holografik ekranlar için 3D sahneden hologram hesaplamanın en temel yolu budur.

**Sorun:** Hesap maliyeti. $N$ nokta ve $M$ piksel varsa $N \times M$ işlem gerekir. 1 milyon nokta ve 4K hologram (~8 milyon piksel) için ~10¹³ işlem demektir. Bu yüzden daha verimli yöntemler (düzlemden düzleme yayılım, FFT) gerekir.

> 🎯 **Sınav Odağı:** Nokta bulutu yöntemi = küresel dalgaların süperpozisyonu. Avantajı genel ve basit olması, dezavantajı hesap maliyeti.

---

## Bölüm 14: Paralel Düzlemler Arası Yayılım: Konvolüsyon Modeli (Slayt 35–36)

### Problem tanımı (Slayt 35)
Bir düzlemde $U_0(\xi, \eta)$ alanı biliniyor. $z$ uzaklıktaki paralel düzlemde $U_z(x,y)$ nedir?

- $(\xi, \eta)$ (okunuşu "ksi, eta"): giriş düzleminin koordinatları
- $(x, y)$: çıkış düzleminin koordinatları

Bu problem neden önemli? Light field'ı iki düzlemle parametrize etmemizle aynı sebepten: sensörler, ekranlar, SLM'ler (uzaysal ışık modülatörleri) ve mercekler hep **paralel düzlemler** halindedir. Optik sistemler "düzlem → yayılım → düzlem → yayılım" zinciridir.

### Konvolüsyon formülü (Slayt 36)
$$U_z(x,y) = \iint U_0(\xi,\eta)\, h_z(x-\xi, y-\eta)\, d\xi\, d\eta = U_0 * h_z$$

Adım adım anlam:
1. Giriş düzlemindeki her $(\xi,\eta)$ noktası küçük bir kaynak gibi davranır (Huygens–Fresnel).
2. Bu noktadan çıkan dalganın $(x,y)$'deki katkısı $h_z(x-\xi, y-\eta)$'dır. Yalnızca **göreli konuma** bağlıdır.
3. Her noktanın katkısı $U_0(\xi,\eta)$ ile ağırlıklandırılır.
4. Tüm katkılar toplanır (integral).

**Propagation kernel / impulse response (Yayılım çekirdeği / dürtü yanıtı)**, $h_z(x,y)$: Orijindeki $(0,0)$ tek bir nokta kaynağın $z$ uzaklıkta oluşturduğu alandır.

**Önemli kavram:** Bu sistem **Linear Shift-Invariant, LSI (Doğrusal ve kaymaya göre değişmez)** bir sistemdir:
- **Linear:** İki girişin toplamının çıktısı, çıktıların toplamıdır.
- **Shift-invariant:** Girişi kaydırırsak çıkış da aynı miktarda kayar. Boş uzay her yerde aynıdır.

LSI sistemler sinyal işlemedeki gibi **konvolüsyonla** tanımlanır. Bu yüzden Fourier dönüşümü kullanılabilir (bkz. ASM).

> 🎯 **Sınav Odağı:** Yayılım = giriş alanı ile yayılım çekirdeğinin 2D konvolüsyonu. Serbest uzay yayılımı LSI'dır. $h_z$, nokta kaynağın yanıtıdır.

---

## Bölüm 15: Rayleigh–Sommerfeld Kırınımı, Non-paraxial (Slayt 37)

En doğru skaler kırınım çekirdeği:
$$h_z(x,y) = \frac{z}{j\lambda}\,\frac{\exp\left(jk\sqrt{x^2+y^2+z^2}\right)}{x^2+y^2+z^2}$$

Bunu parçalara ayırırsak $r = \sqrt{x^2+y^2+z^2}$ olmak üzere:
$$h_z = \underbrace{\frac{1}{j\lambda}}_{\text{sabit}} \cdot \underbrace{\frac{z}{r}}_{\text{eğiklik faktörü}} \cdot \underbrace{\frac{e^{jkr}}{r}}_{\text{küresel dalga}}$$

- **Küresel dalga** $e^{jkr}/r$: Her nokta küresel dalga yayar (slayttaki "spherical waves").
- **Obliquity factor (Eğiklik faktörü)**, $z/r = \cos\theta$: Eksene dik yönde katkı en fazla, yana doğru azalır. Huygens dalgacıklarının geriye doğru yayılmamasını sağlar.
- $1/(j\lambda)$: Genlik normalizasyonu ve 90°'lik faz kayması.

Bu formül $r \gg \lambda$ için geçerlidir. Açı sınırlaması yoktur, yani **non-paraxial** (eksenden uzak, geniş açılı ışık için de doğru).

**Sorun:** Karekök fazın içinde olduğundan integral analitik olarak çözülemez. **Kapalı form (explicit formula) yoktur.** Her çıkış noktası için tüm giriş düzlemi üzerinden sayısal integral gerekir. Bu da $O(N^2)$ yani yavaş bir hesaptır.

> 🎯 **Sınav Odağı:** RS çekirdeğinin bileşenleri (küresel dalga + eğiklik faktörü). Paraksiyel olmayan, en doğru skaler model. Kapalı formu yok.

---

## Bölüm 16: Fresnel (Paraksiyel) Kırınımı (Slayt 38–39)

### Paraxial approximation (Paraksiyel yaklaşım): Türetme adım adım (Slayt 38)
Amaç, karekökten kurtulmak. $\rho^2 = x^2 + y^2$ (yatay mesafenin karesi) diyelim:
$$r = \sqrt{z^2 + \rho^2} = z\sqrt{1 + \frac{\rho^2}{z^2}}$$

**Adım 1, Taylor açılımı:** $\sqrt{1+u} \approx 1 + \dfrac{u}{2} - \dfrac{u^2}{8} + \ldots$ ve $u = \rho^2/z^2$:
$$r \approx z + \frac{\rho^2}{2z} - \frac{\rho^4}{8z^3} + \ldots$$

**Adım 2, faz terimi:** $kr$, $k \approx 10^7$ ile çarpıldığı için çok hassastır. Küçük bir mesafe hatası bile büyük faz hatası yaratır:
$$kr \approx kz + \frac{k\rho^2}{2z} - \frac{k\rho^4}{8z^3}$$
İlk iki terimi tutup üçüncüyü atabilmemiz için üçüncü terimin yarattığı faz 1 radyandan çok küçük olmalı:
$$\frac{k\rho^4}{8z^3} \ll 1 \;\Rightarrow\; z^3 \gg \frac{\pi}{4\lambda}\left[(x-\xi)^2 + (y-\eta)^2\right]^2_{\max}$$
Bu, slayttaki paraksiyel koşuldur. Slayttaki ifadede π/4 yerine 1/8 görünüyor. Kaynakların çoğunda (Goodman) π/4λ formu kullanılır, ama fikir aynı: **z, yanal mesafeye göre yeterince büyük olmalı.**

**Adım 3, genlik terimi:** Genlik fazdan çok daha az hassastır. $1/r \approx 1/z$ ve $z/r \approx 1$ alınabilir.

**Sonuç, Fresnel kernel (Fresnel çekirdeği):**
$$h_z(x,y) = \frac{\exp(jkz)}{j\lambda z}\exp\left\{\frac{jk}{2z}(x^2+y^2)\right\}$$

Küresel dalga cepheleri burada **paraboloid** ile yaklaşıklanır. Bu yüzden slaytta "**parabolic waves (parabolik dalgalar)**" deniyor. $\exp\{j\frac{k}{2z}\rho^2\}$ terimine **quadratic phase / chirp (karesel faz / cıvıltı)** denir. Frekansı merkezden uzaklaştıkça artar.

*Örnek, geçerlilik kontrolü:* Yarıçapı 1 mm olan bir alan, λ = 500 nm:
$$z^3 \gg \frac{\pi \cdot (10^{-3})^4}{4 \cdot 5\times10^{-7}} \approx 1.6\times10^{-6}\ \text{m}^3 \Rightarrow z \gg 1.2\ \text{cm}$$
Bu koşul aslında gereğinden katıdır. Pratikte Fresnel çok daha kısa mesafelerde de iyi sonuç verir.

### Kapalı forma ulaşmak: tek Fourier dönüşümü (Slayt 39)
Slayt 38'deki soru, "açık bir formül elde ediyor muyuz?", burada cevaplanıyor. Adım adım:

**Adım 1:** Çekirdeği konvolüsyona koy:
$$U_z(x,y) = \frac{e^{jkz}}{j\lambda z}\iint U_0(\xi,\eta)\exp\left\{\frac{jk}{2z}\left[(x-\xi)^2 + (y-\eta)^2\right]\right\}d\xi\,d\eta$$

**Adım 2:** Kareleri aç: $(x-\xi)^2 = x^2 - 2x\xi + \xi^2$
$$= \frac{e^{jkz}}{j\lambda z}\iint U_0(\xi,\eta)\exp\left\{\frac{jk}{2z}\left[x^2+y^2+\xi^2+\eta^2-2x\xi-2y\eta\right]\right\}d\xi\,d\eta$$

**Adım 3:** Üstel fonksiyonu üç çarpana ayır. $(x,y)$'ye bağlı kısım integralin dışına çıkar:
$$= \frac{e^{jkz}}{j\lambda z}\underbrace{e^{\frac{jk}{2z}(x^2+y^2)}}_{C_1(x,y)}\iint U_0(\xi,\eta)\underbrace{e^{\frac{jk}{2z}(\xi^2+\eta^2)}}_{C_2(\xi,\eta)}\, e^{-j\frac{2\pi}{\lambda z}(x\xi+y\eta)}\,d\xi\,d\eta$$

Çapraz terimde $\frac{k}{2z}\cdot 2 = \frac{2\pi}{\lambda z}$ olduğuna dikkat.

**Adım 4:** Son üstel terim tam olarak **Fourier dönüşümü çekirdeğidir**. 2D FT tanımı: $\mathcal{F}\{g\}(\nu_\xi,\nu_\eta) = \iint g(\xi,\eta)e^{-j2\pi(\nu_\xi\xi + \nu_\eta\eta)}d\xi d\eta$. Karşılaştırırsak:
$$\nu_\xi = \frac{x}{\lambda z}, \qquad \nu_\eta = \frac{y}{\lambda z}$$

**Sonuç:**
$$\boxed{U_z(x,y) \propto C_1(x,y)\,\mathcal{F}\{U_0(\xi,\eta)C_2(\xi,\eta)\}\Big|_{\nu_\xi = \frac{x}{\lambda z},\ \nu_\eta = \frac{y}{\lambda z}}}$$

Tarif şu: Girişi $C_2$ chirp'i ile çarp, Fourier dönüşümünü al, frekansları $x = \lambda z\nu$ ile konuma çevir, $C_1$ ile çarp. Integral yerine **tek bir FFT** yeterli! Bu çok büyük bir hız kazancıdır.

**Ek bilgi, Fraunhofer (uzak alan) kırınımı:** $z$ çok büyükse ($z \gg k(\xi^2+\eta^2)_{\max}/2$), $C_2 \approx 1$ olur ve
$$U_z(x,y) \propto C_1\,\mathcal{F}\{U_0\}$$
Yani **uzak alandaki kırınım deseni, açıklığın Fourier dönüşümüdür.** Tek yarık → sinc, dairesel açıklık → Airy deseni. Slayt 28'deki desen ve slayt 59'daki PSF bu yüzden öyle görünür.

> 📌 **Ana Fikir:** Paraksiyel yaklaşım, küresel dalgayı parabolik dalgayla değiştirir. Böylece kırınım integrali chirp çarpımları + tek Fourier dönüşümüne dönüşür.

> 🎯 **Sınav Odağı (çok önemli!):**
> - Paraksiyel yaklaşımın Taylor açılımıyla türetilmesi.
> - Neden faz için daha fazla terim tutuyoruz da genlik için $1/r \approx 1/z$ yeterli?
> - Fresnel çekirdeği formülü.
> - $C_1$, $C_2$ ve frekans-konum eşlemesi $\nu = x/(\lambda z)$.
> - Fresnel ve Fraunhofer farkı.

---

## Bölüm 17: Angular Spectrum Method, ASM (Açısal Spektrum Yöntemi) (Slayt 40)

ASM, **plane wave decomposition (düzlem dalga ayrıştırması)** fikrine dayanır.

### Mantık adım adım
**Adım 1, ayrıştırma:** Giriş alanının 2D Fourier dönüşümünü al:
$$A_0(\nu_x,\nu_y) = \mathcal{F}\{U_0(\xi,\eta)\}$$
Fourier dönüşümü her alanı sinüzoidlerin toplamı olarak yazar. Düzlemdeki her sinüzoid, uzayda belirli bir yöne giden bir **düzlem dalganın** iz düşümüdür.

Slayttaki şekil bunu gösteriyor. Eğik giden bir düzlem dalga giriş düzlemini keserken orada $T_x$ periyotlu bir sinüzoid oluşturur:
$$T_x = \frac{2\pi}{k_x} = \frac{1}{\nu_x}, \qquad k_x = 2\pi\nu_x, \quad k_y = 2\pi\nu_y$$

Açıyla ilişki: $k_x = k\sin\theta_x \Rightarrow \nu_x = \dfrac{\sin\theta_x}{\lambda}$. **Yüksek uzaysal frekans = daha eğik giden dalga.** Bu ilişki Bölüm 18'de tekrar kullanılacak.

Bu frekans içeriğine **angular spectrum (açısal spektrum)** denir: hangi açıda ne kadar düzlem dalga olduğunu söyler.

**Adım 2, her düzlem dalgayı yay:** Bir düzlem dalga z kadar ilerleyince sadece fazı değişir: $e^{jk_z z}$ ile çarpılır.
$$k_z = \sqrt{k^2 - k_x^2 - k_y^2} = 2\pi\sqrt{\frac{1}{\lambda^2} - \nu_x^2 - \nu_y^2}$$

**Adım 3, toplayıp geri dön:** Ters Fourier dönüşümü:
$$U_z(x,y) = \mathcal{F}^{-1}\left\{H_z(\nu_x,\nu_y)\,\mathcal{F}\{U_0(\xi,\eta)\}\right\}$$

### Transfer function (Transfer fonksiyonu) $H_z$
**RS (tam) versiyonu:**
$$H_z(\nu_x,\nu_y) = \begin{cases}\exp\left(j2\pi z\sqrt{\dfrac{1}{\lambda^2} - \nu_x^2 - \nu_y^2}\right), & \sqrt{\nu_x^2+\nu_y^2} < \dfrac{1}{\lambda}\\[8pt] 0, & \text{aksi halde}\end{cases}$$

- Şart, Bölüm 12'deki **yayılan dalga koşulunun** frekans karşılığıdır.
- $\nu > 1/\lambda$ bileşenleri evanescent'tir ve sıfıra eşitlenir. Yani boş uzay, kesim frekansı $1/\lambda$ olan bir **alçak geçiren filtredir**.
- Önemli: Bu $H_z$, RS çekirdeği $h_z$'nin tam Fourier dönüşümüdür. Yani ASM **yaklaşık değil**, skaler teoride kesindir (non-paraxial).

Neden çalışır? **Convolution theorem (Konvolüsyon teoremi):** Uzayda konvolüsyon = frekansta çarpım. $U_z = U_0 * h_z \iff \mathcal{F}\{U_z\} = \mathcal{F}\{U_0\}\cdot H_z$.

**Fresnel versiyonu**, adım adım türetme:
$$\sqrt{\frac{1}{\lambda^2} - \nu^2} = \frac{1}{\lambda}\sqrt{1 - \lambda^2\nu^2} \approx \frac{1}{\lambda}\left(1 - \frac{\lambda^2\nu^2}{2}\right) = \frac{1}{\lambda} - \frac{\lambda\nu^2}{2}$$
$2\pi z$ ile çarpınca: $\dfrac{2\pi z}{\lambda} - \pi\lambda z\nu^2 = kz - \pi\lambda z\nu^2$. Böylece:
$$H_z^{\text{Fresnel}} = \exp(jkz)\exp\left\{-j\pi\lambda z(\nu_x^2+\nu_y^2)\right\}$$
Bu da Fresnel çekirdeğinin Fourier dönüşümüdür (bir chirp'in FT'si yine bir chirp'tir).

> 📌 **Ana Fikir:** ASM = FFT → transfer fonksiyonu ile çarp → IFFT. Her düzlem dalga bileşenine sadece bir faz kayması uygulanır.

> 🎯 **Sınav Odağı:**
> - ASM'nin üç adımı ve fiziksel yorumu (düzlem dalga ayrıştırması).
> - $\nu_x = \sin\theta_x/\lambda$ ilişkisi.
> - $H_z$ formülü ve evanescent kesim $\nu > 1/\lambda$.
> - RS-ASM ve Fresnel-ASM farkı (karekök vs. binom yaklaşımı).

---

## Bölüm 18: Ayrık Alanda Simülasyon: ASM ve Tek-FFT Fresnel (Slayt 41–43)

Bilgisayarda sürekli fonksiyon yoktur. Alanı $\Delta_\xi$ aralıklarla örnekleriz ve $U_0[m,n]$ dizisi elde ederiz. Soru, $U_z[k,l]$'yi nasıl doğru hesaplarız?

### Ayrık ASM (Slayt 42)
$$U_z[k,l] = \text{IFFT}\left\{H_z[p,q]\cdot\text{FFT}\{U_0[m,n]\}\right\}$$

**Kural 1, Nyquist örnekleme:** Örnekleme aralığı $\Delta_\xi$ ise temsil edilebilen en yüksek frekans $\nu_{\max} = \dfrac{1}{2\Delta_\xi}$'dir. $\nu = \sin\theta/\lambda$ olduğundan bu, temsil edilebilen **en büyük yayılma açısını** verir:
$$\sin\theta_{\max} = \lambda\nu_{\max} = \frac{\lambda}{2\Delta_\xi} \quad\Rightarrow\quad \theta_{\max} = \sin^{-1}\left(\frac{\lambda}{2\Delta_\xi}\right)$$

*Örnek:* Tipik bir SLM'de piksel 8 µm, λ = 532 nm (yeşil lazer):
$$\theta_{\max} = \sin^{-1}\left(\frac{0.532}{16}\right) \approx 1.9°$$
Holografik ekranların görüş açısının çok dar olmasının sebebi budur. Geniş açı için piksel boyutu dalga boyuna yaklaşmalı. Bu da XR holografisinin en büyük problemlerinden biridir.

**Kural 2, Zero padding (sıfır doldurma):** FFT, sinyali **periyodik** varsayar. Pencere boyu $T$ ise sinyal her $T$'de tekrarlanır (slayttaki üst ve alt kopyalar, "replicas"). Yayılım sırasında ışık $\theta_{\max}$ açısıyla yana yayılır ve **komşu kopyadan gelen ışık pencereye girer**. Buna **wrap-around / circular convolution aliasing (dolanma örtüşmesi)** denir. Slayttaki eğik oklar tam olarak bunu gösterir.

Çözüm: Sinyalin etrafına sıfır ekleyerek pencereyi büyütmek. Her iki yanda en az yaklaşık $z\tan\theta_{\max}$ kadar boşluk bırakılmalı ki yayılan ışık kopyalara taşmasın.

**Frekans ızgarası:**
$$p = -\frac{1}{2\Delta_\xi} : \frac{1}{T} : \frac{1}{2\Delta_\xi} - \frac{1}{T}$$
Bu MATLAB'ın `başlangıç : adım : bitiş` gösterimidir. $N$ örnek, $T = N\Delta_\xi$ ise frekans adımı $1/T$, aralık $[-\nu_{\max}, \nu_{\max})$ ve toplam $N$ frekans noktası olur.

**Özellik:** ASM'de çıkış örnekleme aralığı girişle **aynıdır** ($\Delta_x = \Delta_\xi$). İki FFT kullanılır. **Kısa mesafeler** ve geniş açılar (non-paraxial) için idealdir.

### Tek-FFT Fresnel (Slayt 43)
$$U_z[k,l] \propto C_1[k,l]\cdot\text{FFT}\{U_0[m,n]C_2[m,n]\}$$

**Çıkış örnekleme aralığı, adım adım:**
- FFT'nin frekans adımı: $\Delta\nu = 1/T$
- Frekans-konum eşlemesi: $x = \lambda z\,\nu$
- Dolayısıyla: $\Delta_x = \lambda z\,\Delta\nu = \dfrac{\lambda z}{T}$

Çıkış koordinatları:
$$k = -\frac{N}{2}\frac{\lambda z}{T} : \frac{\lambda z}{T} : \left(\frac{N}{2}-1\right)\frac{\lambda z}{T}$$

**Kritik sonuç:** Çıkış örnekleme aralığı **mesafeyle büyür**. Slayttaki şekilde $z_2 > z_1$ olduğu için $\Delta_{x_2} > \Delta_{x_1}$ ve çıkış penceresi daha geniş. Uzak mesafede ışık yayıldığı için bu aslında avantajlıdır.

*Örnek:* $N = 1000$, $\Delta_\xi = 10$ µm ($T = 10$ mm), λ = 500 nm:
- $z = 10$ cm: $\Delta_x = (5\times10^{-7}\cdot 0.1)/0.01 = 5$ µm
- $z = 1$ m: $\Delta_x = 50$ µm, pencere = 50 mm

**Nyquist koşulu:** Bu sefer $U_0 \cdot C_2$ çarpımının örneklenmesi gerekir. $C_2$ bir chirp'tir. Yerel frekansı fazın türevinden bulunur:
$$\phi(\xi) = \frac{\pi\xi^2}{\lambda z} \Rightarrow \nu_{\text{yerel}} = \frac{1}{2\pi}\frac{d\phi}{d\xi} = \frac{\xi}{\lambda z}$$
Pencere kenarında ($\xi = T/2$) en büyüktür. $\nu_{\text{yerel}} \le \dfrac{1}{2\Delta_\xi}$ şartı:
$$\frac{T}{2\lambda z} \le \frac{1}{2\Delta_\xi} \Rightarrow z \ge \frac{T\Delta_\xi}{\lambda} = \frac{N\Delta_\xi^2}{\lambda}$$
Bu da **tek-FFT Fresnel'in uzak mesafeler için uygun** olduğunu gösterir. Kısa mesafede $C_2$ çok hızlı salınır ve örneklenemez.

*Örnek:* Yukarıdaki değerlerle $z \ge 1000 \cdot (10^{-5})^2/(5\times10^{-7}) = 0.2$ m.

| | Ayrık ASM | Tek-FFT Fresnel |
|---|---|---|
| FFT sayısı | 2 | 1 |
| Çıkış örnekleme | Sabit, $\Delta_x = \Delta_\xi$ | Değişken, $\Delta_x = \lambda z/T$ |
| Uygun mesafe | Kısa | Uzun |
| Açı | Non-paraxial (RS) | Paraksiyel |
| Dikkat | Zero padding | $U_0C_2$ için Nyquist |

> 🎯 **Sınav Odağı (çok önemli!):**
> - $\theta_{\max} = \sin^{-1}(\lambda/2\Delta_\xi)$: piksel boyutu ↔ maksimum açı.
> - Zero padding neden gerekir? (FFT periyodikliği → komşu kopyalardan sızıntı.)
> - Tek-FFT Fresnel'de $\Delta_x = \lambda z/T$ ve mesafeyle değişen örnekleme.
> - Hangi yöntem hangi mesafe için uygun?

---

## Bölüm 19: Dalga Alanı Modülasyonu ve Mercek (Slayt 44–46)

### Modulation (Modülasyon) (Slayt 44)
Bir optik eleman, ince bir düzlem olarak modellenebilir. Gelen alanı nokta nokta bir **complex transmittance (kompleks geçirgenlik)** fonksiyonuyla çarpar:
$$U_m^+(s,t) = T(s,t)\,U_m^-(s,t), \qquad T(s,t) = \underbrace{A(s,t)}_{\text{Genlik}}\exp\{j\underbrace{\phi(s,t)}_{\text{Faz}}\}$$

- $U_m^-$: elemana gelen alan (öncesi)
- $U_m^+$: elemandan çıkan alan (sonrası)
- Slayttaki $U_d^\pm$ ve $(x,y)$ gösterimi $U_m^\pm$ ve $(s,t)$ ile aynı anlamda kullanılmış.

Modülasyon türleri:
- **Amplitude modulation (Genlik modülasyonu):** $A$ değişir. Örnekler: açıklık (aperture), maske, LCD, fotoğraf filmi.
- **Phase modulation (Faz modülasyonu):** $\phi$ değişir, ışık kaybı yoktur. Örnekler: mercek, prizma, faz SLM (LCoS), kırınım optik elemanları (DOE).

**Tüm sistem modeli:** Yayılım $d$ → modülasyon → yayılım $l$. Her optik sistem bu iki işlemin (konvolüsyon ve çarpım) zinciridir. Ray optics'teki matris çarpımlarının dalga optiğindeki karşılığıdır.

### Thin lens (İnce mercek) transmittance (Slayt 45)
Odak uzaklığı $f$ ve açıklık çapı $W$ olan ince mercek:
$$T(s,t) = A(s,t)\exp\left\{-\frac{j\pi}{\lambda f}(s^2+t^2)\right\}$$
$$A(s,t) = \begin{cases}1, & s^2+t^2 < (W/2)^2\\ 0, & \text{aksi halde}\end{cases}$$
($A$'daki koşul slaytta $x,y$ ile yazılmış, $s,t$ okunmalı.)

**Neden karesel faz?** Mercek ortada kalın, kenarda incedir. Cam içinde biriken faz $kn\cdot(\text{kalınlık})$ olduğundan merkezden geçen ışık daha çok gecikir. Küresel yüzeyler paraksiyel yaklaşımda parabolik kalınlık profili verir, sonuç $-\pi\rho^2/(\lambda f)$ karesel fazıdır (sabit terimler atılır).

**Etkisi:** Düzlem dalga girerse çıkış $\exp\{-j\frac{k}{2f}\rho^2\}$ olur. Bu, Fresnel çekirdeğindeki $\exp\{+j\frac{k}{2z}\rho^2\}$'nin tersidir: $f$ mesafede tek noktaya **yakınsayan** bir parabolik dalga. Yani odaklama!

**Yerel frekans** (slaytın sağ üstündeki chirp şekli):
$$\phi(s) = -\frac{\pi s^2}{\lambda f} \Rightarrow \nu_s = \frac{1}{2\pi}\left|\frac{d\phi}{ds}\right| = \frac{s}{\lambda f}$$
Merkezden uzaklaştıkça halkalar sıklaşır (slayttaki Fresnel halkaları deseni).

**Güzel bağlantı:** $\nu_s = \sin\theta/\lambda$ olduğundan $s$ yüksekliğindeki ışın $\sin\theta = s/f$ açısıyla bükülür. Bu, ray optics'teki mercek matrisi $\theta_{\text{çıkış}} = \theta - s/f$ ile birebir aynıdır! Dalga ve ışın optiği tutarlıdır.

**Örnekleme gereksinimi:** Mercek kenarında $\nu_{\max} = \dfrac{W}{2\lambda f}$, dolayısıyla $\Delta_s \le \dfrac{\lambda f}{W}$ olmalı.

*Örnek:* $f = 20$ mm, $W = 1$ mm, λ = 534 nm: $\Delta_s \le \dfrac{534\times10^{-9}\cdot 0.02}{10^{-3}} \approx 10.7$ µm.

### Örnek simülasyon (Slayt 46)
Kurulum: "TAU" yazısı (genlik var, faz sıfır yani düz) → ASM ile $d = 40$ mm yayılım → mercek ($f = 20$ mm, $W = 1$ mm) → ASM ile $l = 40$ mm yayılım.

1. **$U_m^-$:** 40 mm sonra yazı kırınımla dağılmış, tanınmaz. Faz karmaşık.
2. **Mercek:** Genliği bir daire (açıklık), fazı karesel halkalar.
3. **$U_m^+$:** Açıklık dışındaki ışık kesilmiş, faz mercekle değiştirilmiş.
4. **$U_{\text{out}}$:** $1/40 + 1/40 = 1/20$, yani ince mercek denklemi sağlanıyor. Yazı yeniden oluşuyor ama **ters dönmüş** ("UAT"). Bölüm 9'da matrisle bulduğumuz $m = -1$ büyütme ile tutarlı.

Çıkış görüntüsü hafif bulanık. Neden? Açıklık sonlu ($W = 1$ mm) olduğu için yüksek açılı (yüksek frekanslı) bileşenler kesilir. Bu, sonraki bölümün konusu olan **kırınım limitidir**. Çıkıştaki faz düzensiz görünse de sensör sadece $|U|^2$'yi gördüğü için önemli değil.

> 📌 **Ana Fikir:** Optik eleman = kompleks çarpan $T = Ae^{j\phi}$. İnce mercek = dairesel açıklık × karesel faz. Optik sistem = yayılım (konvolüsyon) ve modülasyon (çarpım) zinciri.

> 🎯 **Sınav Odağı:**
> - $U^+ = T\cdot U^-$, genlik ve faz modülasyonu örnekleri.
> - İnce mercek geçirgenlik fonksiyonu.
> - Yerel frekans $\nu_s = s/(\lambda f)$ ve ray optics ile bağlantısı.
> - Simülasyonda görüntünün neden ters ve hafif bulanık olduğu.

---

## Bölüm 20: Görüntüleme Sistemleri: Yakalama ve Gösterim (Slayt 48–50)

### Image acquisition / sensing (Görüntü yakalama / algılama)
Zincir: **Light source (ışık kaynağı)** → **illumination (aydınlatma)** → **object/scene (nesne/sahne)** → **imaging optics (görüntüleme optiği)** → **sensor (sensör)**.

### Image display / visualization (Görüntü gösterimi)
Zincir: **Light source** → **display (ekran)** → **display optics (ekran optiği)** → **eye/camera optics (göz/kamera optiği)** → **retina/sensor**.

Ekran ışık kaynağı türleri:
- **Self-emissive (Kendinden ışımalı):** Her piksel kendi ışığını üretir. OLED, microLED.
- **Transparent / transmissive (Geçirgen):** Arkadan aydınlatılan ve ışığı modüle eden panel. LCD.
- **Reflective (Yansıtıcı):** Önden aydınlatılıp yansıtan panel. LCoS, DMD (projektörler, birçok AR gözlüğü).

Önemli fark: XR'de **gözün kendisi de optik sistemin parçasıdır**. Ekran optiği ile göz birlikte tasarlanmalıdır.

**Aydınlatma türleri:** coherent (koherent, eş fazlı), partially coherent (kısmen koherent), incoherent (inkoherent). Aşağıda detaylı.

---

## Bölüm 21: Koherans ve Point Spread Function, PSF (Nokta Yayılım Fonksiyonu) (Slayt 51–52)

### Coherence (Koherans / eş fazlılık)
**Tanım:** Dalganın farklı noktaları (veya anları) arasındaki **faz ilişkisinin sabit ve öngörülebilir** olması.

**Temporal coherence (Zamansal koherans):** Spektral genişlikle ilgilidir.
- **Monochromatic (Tek renkli):** Tek dalga boyu, slayttaki tek kırmızı çubuk. Faz zaman içinde düzenli kalır. Örnek: lazer.
- **Polychromatic (Çok renkli):** Geniş spektrum, slayttaki çan eğrisi. Farklı dalga boyları zamanla faz dışına çıkar. Örnekler: LED, Güneş, ampul.
- Ek bilgi: **Coherence length (Koherans uzunluğu)** $l_c \approx \dfrac{\lambda^2}{\Delta\lambda}$. Girişimin gözlenebileceği maksimum yol farkıdır.
  - *Örnek:* Yeşil LED, λ = 550 nm, Δλ = 30 nm → $l_c \approx 10$ µm. HeNe lazer için $l_c$ metrelerce olabilir.

**Spatial coherence (Uzaysal koherans):** Kaynağın boyutuyla ilgilidir.
- **Spatially coherent:** Noktasal kaynak. Tüm dalga cephesi tek bir noktadan gelir ve faz ilişkisi sabittir (slayttaki düzgün kesikli çizgiler).
- **Spatially incoherent:** Geniş kaynak (slayttaki kesikli daireler). Kaynağın farklı noktaları birbirinden bağımsız, rastgele fazlarla ışır.

### PSF tanımı
**Point Spread Function, PSF (Nokta yayılım fonksiyonu):** Sisteme tek bir **nokta kaynak** (iğne deliği/pinhole) verildiğinde çıkışta oluşan desendir. LSI sistemlerdeki dürtü yanıtının (impulse response) optikteki karşılığıdır. İdeal sistemde PSF de bir nokta olurdu, gerçekte ise yayılmış bir lekedir.

$$\text{Coherent PSF: } h_{coh}(x,y) = U_{out}(x,y) \quad\text{(kompleks alan)}$$
$$\text{Incoherent PSF: } h_{inc}(x,y) = I_{out}(x,y) = |U_{out}(x,y)|^2 = |h_{coh}(x,y)|^2$$

Son eşitlik çok önemli: **İnkoherent PSF, koherent PSF'nin mutlak değerinin karesidir.**

**Kritik not:** Sensör ve retina sadece **şiddet** kaydeder: $I_{out} = |U_{out}|^2$. Faz kaybolur.

Slayt 52 aynı kavramı gösterim tarafı için tekrarlar: PSF burada ekran optiği + göz optiğinin birleşik yanıtıdır.

> 🎯 **Sınav Odağı:**
> - Zamansal ve uzaysal koheransın tanımları ve kaynak örnekleri.
> - Koherent PSF (kompleks genlik) ile inkoherent PSF (şiddet) farkı, $h_{inc} = |h_{coh}|^2$.
> - Sensör neyi kaydeder?

---

## Bölüm 22: Koherent ve İnkoherent Görüntüleme (Slayt 53–56)

### İki nokta kaynak, koherent durum (Slayt 53)
Önce **genlikler** toplanır, sonra sensör kare alır:
$$I_{out} = |h_{1,coh} + h_{2,coh}|^2$$

Açalım ($|a+b|^2 = |a|^2 + |b|^2 + 2\text{Re}\{ab^*\}$):
$$I_{out} = |h_1|^2 + |h_2|^2 + \underbrace{2\,\text{Re}\{h_1 h_2^*\}}_{\text{cross-term (çapraz terim)}}$$

**Çapraz terim girişimi açıklar.** Fazlara göre pozitif veya negatif olabilir, yani parlak ve karanlık bölgeler oluşturur. Slayttaki "+ + kırmızı" gösterimi bu üç terimi ifade eder.

**Speckle (Benek deseni):** Koherent ışık pürüzlü bir yüzeyden saçıldığında sayısız rastgele fazlı dalga girişim yapar ve **tanecikli, gürültülü bir desen** oluşur. Kaynağı girişimdir. Lazer işaretçiyi duvara tuttuğunuzda gördüğünüz kumlu desen budur. Lazer tabanlı ve holografik XR ekranlarının en büyük kalite problemlerinden biridir.

### İki nokta kaynak, inkoherent durum (Slayt 55)
Doğrudan **şiddetler** toplanır:
$$I_{out} = h_{1,inc} + h_{2,inc}$$

**Neden çapraz terim yok?** İnkoherent kaynaklarda iki nokta arasındaki faz farkı $\Delta\phi$ çok hızlı ve rastgele değişir. Sensör belli bir süre boyunca ortalama alır:
$$\langle 2|h_1||h_2|\cos(\Delta\phi)\rangle_t = 0$$
çünkü rastgele açının kosinüsünün ortalaması sıfırdır. Girişim yoktur.

### 2D nesne (Slayt 54, 56)
Nesneyi, aydınlatılmış alanı $T_{in}^+(x',y')$ ile temsil ediyoruz.

**Koherent görüntüleme:**
$$I_{out}(x,y) = \left|\iint T_{in}^+(x',y')\,h_{coh}(x-x',y-y')\,dx'dy'\right|^2 = |T_{in}^+ * h_{coh}|^2$$
→ **Genlikte (amplitude) lineer, kaymaya göre değişmez (LSI).** Ama şiddette lineer **değil**, çünkü sonunda kare alınıyor.

**İnkoherent görüntüleme:**
$$I_{out}(x,y) = \iint |T_{in}^+(x',y')|^2\,h_{inc}(x-x',y-y')\,dx'dy' = I_{in} * h_{inc}$$
→ **Şiddette (intensity) lineer ve LSI.** Giriş şiddeti doğrudan PSF ile konvolüsyona girer.

*Hafıza ipucu:* "Koherent: önce topla, sonra kare al. İnkoherent: önce kare al, sonra topla."

> 🎯 **Sınav Odağı (çok önemli!):**
> - İki nokta için koherent ve inkoherent formüller ve çapraz terim.
> - Speckle'ın kaynağı (girişim, koherent ışık).
> - Koherent sistem genlikte lineer, inkoherent sistem şiddette lineerdir.
> - İnkoherentte çapraz terimin zaman ortalamasının sıfır olması.

---

## Bölüm 23: ATF, OTF, MTF: Frekans Alanında Görüntüleme (Slayt 57, 61)

LSI sistemleri frekans alanında incelemek kolaydır: konvolüsyon çarpıma dönüşür.

### Tanımlar
- **Amplitude Transfer Function, ATF (Genlik aktarım fonksiyonu):**
$$H_{coh}(\nu_x,\nu_y) = \mathcal{F}\{h_{coh}(x,y)\}$$
- **Optical Transfer Function, OTF (Optik aktarım fonksiyonu):**
$$H_{inc}(\nu_x,\nu_y) = \mathcal{F}\{h_{inc}(x,y)\}$$
- **Modulation Transfer Function, MTF (Modülasyon aktarım fonksiyonu):**
$$\text{MTF} = |H_{inc}(\nu_x,\nu_y)|$$
  Genellikle sıfır frekansta 1 olacak şekilde normalize edilir.

**Contrast (Kontrast / modülasyon):** $C = \dfrac{I_{\max} - I_{\min}}{I_{\max} + I_{\min}}$. MTF, her uzaysal frekansta nesnedeki kontrastın ne kadarının görüntüye aktarıldığını söyler. MTF(ν) = 0.5 ise o frekanstaki desen yarı kontrastla görüntülenir. Kamera lenslerinin kalitesi MTF grafikleriyle karşılaştırılır.

### Dairesel açıklıklı mercek için (ek açıklama, Goodman)
**ATF = Pupil fonksiyonu.** Koherent sistemde ATF, mercek açıklığının ölçeklenmiş halidir:
$$H_{coh}(\nu_x,\nu_y) = A(\lambda l\nu_x, \lambda l\nu_y)$$
Yani keskin kenarlı bir dairedir. Kesim frekansı:
$$\nu_c = \frac{W}{2\lambda l}$$
Bu frekansa kadar her şey tam geçer (kontrast 1), üstünde hiçbir şey geçmez.

**OTF = ATF'nin otokorelasyonu.** $h_{inc} = |h_{coh}|^2 = h_{coh}\cdot h_{coh}^*$ olduğundan, frekans alanında çarpım otokorelasyona dönüşür. İki dairenin örtüşme alanı olarak düşünülebilir:
- Kesim frekansı **iki katıdır**: $2\nu_c = \dfrac{W}{\lambda l}$
- Ama düz değildir. Frekans arttıkça kademeli olarak düşer.

*Örnek:* $W = 1$ mm, $l = 40$ mm, λ = 534 nm:
$$\nu_c = \frac{10^{-3}}{2\cdot534\times10^{-9}\cdot0.04} \approx 23.4\ \text{çizgi/mm (koherent)}, \qquad 2\nu_c \approx 46.8\ \text{çizgi/mm (inkoherent)}$$

### Slayt 57'deki deney
**Siemens star (Siemens yıldızı)** test deseni kullanılıyor. Merkeze doğru çizgiler sıklaşır, yani uzaysal frekans artar.
- Kesikli daireler, çözünürlüğün kaybolduğu yarıçapları gösteriyor.
- Alttaki kesit grafiği: **Koherent (kırmızı)** ATF düz ve keskin kesimli. **İnkoherent (mavi)** OTF daha geniş ama giderek azalan.

Slaytın iki mesajı:
- **MTF (veya |ATF|):** Kontrast aktarımının uzaysal frekansa göre ölçüsüdür.
- **Incoherent: Daha yüksek bant genişliği (BW)**, ama geçiş bandı içinde daha düşük MTF/kontrast.

### Slayt 61: Özet diyagram
| | Uzaysal alan | | Frekans alanı |
|---|---|---|---|
| **Koherent** | $U_{out} = T_{in}^+ * h_{coh}$, $I_{out} = \lvert U_{out}\rvert^2$ | ⟷ FT | $\mathbf{U}_{out} = \mathbf{T}_{in}^+ \cdot H_{coh}$ (ATF) |
| **İnkoherent** | $I_{out} = I_{in} * h_{inc}$, $I_{in} = \lvert T_{in}^+\rvert^2$ | ⟷ FT | $\mathbf{I}_{out} = \mathbf{I}_{in} \cdot H_{inc}$ (OTF) |

Konvolüsyon (PSF ile) ⟷ Çarpım (transfer fonksiyonuyla). Koherentte bu işlem **genlik** üzerinde, inkoherentte **şiddet** üzerinde yapılır.

> 🎯 **Sınav Odağı (çok önemli!):**
> - ATF, OTF, MTF tanımları ve hangisinin hangi PSF'nin FT'si olduğu.
> - İnkoherent sistemin kesim frekansı koherentin iki katı, ama kontrast azalarak düşer.
> - Kontrast formülü ve MTF'nin anlamı.
> - Slayt 61'deki dört kutulu diyagramı çizebilmek.

---

## Bölüm 24: Koherent vs. İnkoherent: Artılar ve Eksiler (Slayt 58)

"TAU" yazısı her iki aydınlatmayla görüntüleniyor:
- **Koherent:** Harf kenarlarında **ringing (çınlama) artefaktları** var, yani kenar etrafında salınımlı saçaklar. Sebebi ATF'nin keskin kesimli olmasıdır: keskin frekans kesimi uzayda salınım yaratır (sinyal işlemedeki **Gibbs fenomeni**).
- **İnkoherent:** Daha yumuşak, doğal görünümlü, hafif bulanık.

| İnkoherent görüntüleme | |
|---|---|
| ✅ Daha yüksek bant genişliği | Kesim frekansı $2\nu_c$ |
| ✅ Daha doğal görüntü | Ringing yok, speckle yok |
| ❌ Faz nesnelerine duyarsız | Şeffaf nesneler (ör. canlı hücreler) görünmez, çünkü $\lvert T\rvert^2$ fazı kaybeder |
| ❌ Polikromatik bulanıklık | Her dalga boyunun PSF'si farklıdır (dispersion, renk sapınçı) |

**Phase objects (Faz nesneleri):** Işığın genliğini değil sadece fazını değiştiren nesneler (cam, şeffaf hücreler, sıcak hava). İnkoherent görüntülemede neredeyse görünmezler. Koherent görüntüleme ve holografi faz bilgisini işleyebildiği için bu tür nesneler için tercih edilir.

> 🎯 **Sınav Odağı:** Bu dört maddeyi ve her birinin nedenini açıklayabilmek klasik bir sınav sorusudur.

---

## Bölüm 25: Kırınım Sınırlı Görüntüleme (Slayt 59–60)

**Önemli gözlem:** İnce mercek denklemi sağlanmış ($1/f = 1/d + 1/l$), mercek ideal (sapınçsız). Ama PSF yine de **mükemmel bir nokta değil**! Neden? **Sonlu açıklık** yüksek frekansları keser ve kırınım kaçınılmazdır.

**Diffraction-limited system (Kırınım sınırlı sistem):** Tüm sapınçların giderildiği, performansı sadece kırınımla sınırlanan ideal sistemdir. Optiğin ulaşabileceği en iyi durumdur.

### Airy deseni ve spot boyutu
Dairesel açıklığın PSF'si **Airy pattern (Airy deseni)**: merkezde parlak bir disk (**Airy disk**) ve etrafında sönük halkalar. Slayttaki $|h|$ görüntüsü budur. Koherent PSF'de halkalar belirgin, inkoherentte ($|h|^2$) çok daha sönüktür.

**Diffraction-limited spot size (Kırınım sınırlı spot boyutu)**, Airy diskinin çapı (ilk karanlık halkaya kadar):
$$D_{\text{spot}} = \frac{2.44\,\lambda}{W/l} = 2.44\,\lambda\,\frac{l}{W}$$

Burada $W/l$, sensörden bakıldığında açıklığın açısal büyüklüğüdür. **Açıklık büyüdükçe veya sensör yaklaştıkça spot küçülür.** $l/W$ oranı **working f-number (çalışma f-sayısı)** olarak bilinir.

**Rayleigh criterion (Rayleigh ölçütü):** İki nokta, PSF'lerinin merkezleri arasındaki mesafe en az bu çapın **yarısı** kadarsa ($1.22\lambda l/W$, yani Airy yarıçapı) ayırt edilebilir. Bu durumda birinin tepesi diğerinin ilk karanlık halkasına denk gelir.

**İki slaytın karşılaştırması:**
- Slayt 59: $d = 40$, $l = 40$ mm
- Slayt 60: $d = 60$, $l = 30$ mm → $l$ küçüldüğü için spot küçülür.

Formüle sayıları koyarsak:
- $l = 40$ mm: $2.44 \times 0.534\ \mu\text{m} \times 40 = 52\ \mu\text{m}$
- $l = 30$ mm: $2.44 \times 0.534\ \mu\text{m} \times 30 = 39\ \mu\text{m}$

⚠️ Slaytlarda ≈13 µm ve ≈10 µm yazıyor. İki değerin oranı (40/30) formülle uyuşuyor, ama mutlak değerler benim hesabımdan 4 kat küçük. Muhtemelen simülasyonda farklı bir parametre veya ölçek kullanılmış. Sınavdan önce bunu hocaya sormanızı öneririm. Formülün kendisi ve ilişkiler (λ ile doğru, $W$ ile ters orantı) kesindir.

Not: $l = 30$ mm durumunda büyütme $m = -l/d = -0.5$ olur, görüntü de yarı boyuttadır. Spot küçülmesi nesne tarafında çözünürlük artışı anlamına gelmez, bu ikisini karıştırmayın.

**Pratik sonuçlar:**
- Daha büyük açıklık → daha iyi çözünürlük, ama daha az alan derinliği (Bölüm 7 ile ödünleşim).
- Kamerada diyafram çok kısılırsa (f/16, f/22) kırınım nedeniyle görüntü yumuşar.
- Piksel boyutu kırınım spotundan çok daha küçükse ekstra piksel çözünürlük kazandırmaz.

> 🎯 **Sınav Odağı:**
> - Mükemmel odakta bile PSF neden nokta değil? (Sonlu açıklık → kırınım.)
> - $D = 2.44\lambda l/W$ formülü ve parametrelerin etkisi.
> - Rayleigh ölçütü (Airy çapının yarısı).

---

## Bölüm 26: Ek Kaynaklar (Slayt 62)
- **Joseph W. Goodman, *Introduction to Fourier Optics*:** Kırınım ve görüntüleme teorisinin temel kaynağı. Bu bölümdeki türetmelerin çoğu buradan.
- **David G. Voelz, *Computational Fourier Optics: A MATLAB Tutorial*:** ASM ve Fresnel simülasyonlarının pratik kodlaması ve örnekleme kuralları.

---

## 🧠 Kısım 2 Formül Kartı

| Konu | Formül |
|---|---|
| Küresel dalga | $U = e^{jkr}/r$ |
| Düzlem dalga | $U = e^{j\mathbf{k}^T\mathbf{x}}$, $\lvert\mathbf{k}\rvert = 2\pi/\lambda$ |
| Yayılan dalga koşulu | $\nu_x^2+\nu_y^2 < 1/\lambda^2$ |
| Yayılım (konvolüsyon) | $U_z = U_0 * h_z$ |
| RS çekirdeği | $h_z = \frac{z}{j\lambda}\frac{e^{jkr}}{r^2}$ |
| Fresnel çekirdeği | $h_z = \frac{e^{jkz}}{j\lambda z}e^{\frac{jk}{2z}(x^2+y^2)}$ |
| Tek-FFT Fresnel | $U_z \propto C_1\,\mathcal{F}\{U_0C_2\}$, $\nu = x/\lambda z$ |
| ASM | $U_z = \mathcal{F}^{-1}\{H_z\mathcal{F}\{U_0\}\}$ |
| Açı-frekans | $\nu = \sin\theta/\lambda$ |
| Maksimum açı | $\theta_{\max} = \sin^{-1}(\lambda/2\Delta_\xi)$ |
| Fresnel çıkış örneklemesi | $\Delta_x = \lambda z/T$ |
| Modülasyon | $U^+ = T\cdot U^-$, $T = Ae^{j\phi}$ |
| İnce mercek | $T = A\,e^{-j\pi(s^2+t^2)/\lambda f}$ |
| PSF ilişkisi | $h_{inc} = \lvert h_{coh}\rvert^2$ |
| Koherent görüntü | $I = \lvert T * h_{coh}\rvert^2$ |
| İnkoherent görüntü | $I = \lvert T\rvert^2 * h_{inc}$ |
| ATF / OTF / MTF | $\mathcal{F}\{h_{coh}\}$ / $\mathcal{F}\{h_{inc}\}$ / $\lvert\text{OTF}\rvert$ |
| Kesim frekansı | Koherent $W/2\lambda l$, inkoherent $W/\lambda l$ |
| Kırınım spotu | $2.44\lambda l/W$ |
| Koherans uzunluğu | $l_c \approx \lambda^2/\Delta\lambda$ |

## ✍️ Kendini Test Et (Kısım 2)
1. $k_x = 1.5k$ olan bir düzlem dalga bileşeni ne olur?
2. Bir SLM'nin piksel aralığı 4 µm, λ = 633 nm. Maksimum kırınım açısı nedir?
3. Fresnel çekirdeğinde faz için Taylor açılımının 2. terimini tutup genlik için neden sadece $1/z$ alıyoruz?
4. $N = 2000$, $\Delta_\xi = 5$ µm, λ = 500 nm. Tek-FFT Fresnel'in güvenli kullanılabileceği minimum mesafe nedir? $z = 0.5$ m'de çıkış piksel aralığı ne olur?
5. İki nokta kaynağı lazerle aydınlattığımızda görüntüde neden ekstra parlak/karanlık bölgeler oluşur?
6. Mikroskopta canlı, şeffaf hücreleri normal beyaz ışıkla görmek neden zordur?
7. $W = 2$ mm, $l = 50$ mm, λ = 500 nm için Airy disk çapı ve inkoherent kesim frekansı nedir?

<details><summary>Cevaplar</summary>

1. $k_z$ sanal olur, dalga evanescent'tir ve birkaç dalga boyu içinde söner.
2. $\theta_{\max} = \sin^{-1}(0.633/8) \approx 4.5°$.
3. Faz $k \approx 10^7$ ile çarpıldığı için çok hassastır ve küçük mesafe hataları büyük faz hataları verir. Genlikteki küçük hata ise ihmal edilebilir.
4. $z \ge N\Delta_\xi^2/\lambda = 2000 \cdot 25\times10^{-12}/5\times10^{-7} = 0.1$ m. $T = 10$ mm olduğundan $\Delta_x = 5\times10^{-7}\cdot0.5/0.01 = 25$ µm.
5. Koherent ışıkta genlikler toplanır ve $2\text{Re}\{h_1h_2^*\}$ çapraz terimi girişim oluşturur.
6. Hücreler faz nesnesidir. İnkoherent görüntüleme sadece $|T|^2$'yi görür ve faz bilgisi kaybolur.
7. $D = 2.44 \cdot 0.5\ \mu\text{m} \cdot 50/2 = 30.5$ µm. Kesim: $W/(\lambda l) = 2\times10^{-3}/(5\times10^{-7}\cdot0.05) = 80$ çizgi/mm.
</details>
