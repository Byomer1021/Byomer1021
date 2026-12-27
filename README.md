<div align="center">

# Merhaba, ben Ömer 👋

Yazılım geliştiriyorum — bazı işler herkese açık, bazıları henüz kapıda "private" yazan bir tabelayla duruyor.

**[omercanatli.com](https://omercanatli.com)** · Bilgisayar Mühendisliği, Gebze Teknik Üniversitesi

</div>

---

### 🔎 Koduna bakabileceklerin

Sekizinin de kodu, ölçümleri ve nerede kırıldığı açık. Her birinin ayrıntılı yazısı [sitede](https://omercanatli.com/projects/).

<table>
<tr>
<td width="50%" valign="top">

**♿ [ada-llm-gnn](https://github.com/Byomer1021/ada-llm-gnn)**
IFC binalarda tekerlekli sandalye erişilebilirliği (2010 ADA): etiketli veriyi bir LLM ve bir çizim kodu üretiyor, üç GNN ajanı denetliyor.

- 2 odadan 20 odaya kadar her boyda bina kararı macro F1 en az 0,987. İlk sürüm 20 odada 0,390'dı
- Ajanlara hiçbir ADA sınırı söylenmedi, hepsini en çok 6 mm hatayla kendileri buldu
- Dosyada olmayan değeri uydurmuyor, "denetlenmedi" diyor
- Gerçek IFC'lerde karar henüz doğrulanmadı. [IEEE formatındaki makale](https://github.com/Byomer1021/ada-llm-gnn/blob/main/docs/paper/main.pdf) ilk sürümü anlatıyor

</td>
<td width="50%" valign="top">

**📐 [floorplan-parser](https://github.com/Byomer1021/floorplan-parser)**
Raster kat planından duvar, kapı, pencere, oda ve oda–kapı grafı — yalnız klasik görüntü işleme, sinir ağı yok.

- Morfoloji, Hough doğruları, çeyrek yay kapı şablonu, watershed
- Ayrılmış test kümesinde bir kez ölçüldü: duvar IoU 0,913, kapı F1 0,904
- Oda F1 0,770 — yalnız etiketlemede ayrılan, arasında duvar olmayan odaları bulamıyor

</td>
</tr>
<tr>
<td width="50%" valign="top">

**⚙️ [payflow](https://github.com/Byomer1021/payflow)**
Abonelik faturalandırması için bir programlama dili. Elle yazılmış lexer, özyinelemeli inişli ayrıştırıcı, tip denetleyicisi ve yorumlayıcı, saf Python, sıfır bağımlılık.

- Tip denetleyicisinden geçen program tip hatasıyla yarıda kalmıyor. 20.000 rastgele programda sınandı, ders sürümünde geçenlerin 2.185'i bozuluyordu
- Para birimi tipin içinde, fonksiyondan geçerken de: `9.99 USD + 2.50 EUR` derlenmiyor
- `split` operatörü, her adımda bankacı yuvarlaması
- [Tarayıcıda çalışıyor](https://omercanatli.com/projects/payflow/), Pyodide ile, gerçek yorumlayıcı

</td>
<td width="50%" valign="top">

**🖥️ [cse331-computer-organization](https://github.com/Byomer1021/cse331-computer-organization)**
MIPS assembly ile yazılmış bir program ve onu değiştirmeden çalıştıran, Verilog ile yazılmış işlemci.

- Tek çevrimli MIPS32 işlemci, 43 komut. 300 rastgele program MARS simülatöründekiyle aynı bitiyor
- İşlemcinin, kapılardan kurulan datapath'in ve çarpanın her girdide tarifine uyduğu kanıtlı (Yosys, ABC, Bitwuzla)
- Bilerek konan 32 hatanın ilk sürümün testleri 7'sini, kanıtlar 32'sini fark etti
- FPGA hızları hesap, gerçek kartta denenmedi

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🚗 [otonomarac](https://github.com/Byomer1021/otonomarac)**
Tek ileri bakan kameradan sürüş sahnesi algısı ve kuşbakışı harita, KITTI'nin lazeriyle karşılaştırılmış.

- Görülmemiş on sürüşte 348 araç: mesafede ortanca hata %6,8, çarpışmaya kalan sürelerin %69'u gerçeğin beşte biri içinde
- Mesafe aracın boyundan, süre kutunun büyümesinden çıkıyor. Ekran kartı gerekmiyor
- Gece hâlâ kullanılamaz
- [Hugging Face Spaces'te canlı demo](https://huggingface.co/spaces/byomer1021/otonomarac)

</td>
<td width="50%" valign="top">

**🅿️ [plakatanima](https://github.com/Byomer1021/plakatanima)**
Türk plakası tanıma, uçtan uca ölçülmüş.

- 272 gerçek plakanın 155 tanesi yardım almadan okunuyor, her birini onu hiç görmemiş modeller okudu
- Köşeleri insan işaretlerse 184, yani köşe modelinin bedeli 29 plaka
- Gerçek plakalara göre ayarlanmış sentetik üreteç, C++'ta kısıtlı beam search, T4'te TensorRT FP16 (24,7×)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🚦 [trafikisaret](https://github.com/Byomer1021/trafikisaret)**
Türkiye yollarından bir trafik levhası veri seti ve onunla eğitilmiş iki aşamalı tanıyıcı.

- 788 karede 1018 levha: gündüz, yağmur, gece
- Görülmemiş karelerde levhayı bulma AP50 0,916, 28 sınıfta adların %91'i doğru
- İlk sürümde levhaların üçte biri etiketsizmiş. Modelden önce etiketler düzeltildi

</td>
<td width="50%" valign="top">

**🗽 [smart-city-traffic-analysis](https://github.com/Byomer1021/smart-city-traffic-analysis)**
2023'te kayda geçen bütün New York taksi, Uber ve Lyft yolculukları tek bir graph: 271,6 milyon yolculuk.

- Bir bölge kapanırsa yük nereye gider? İlk sırada JFK, ardından LaGuardia
- İlk sürüm yalnız sarı taksileri saymıştı. Beş ana bulgusunun hiçbiri bütün veriyle ayakta kalmadı, README ikisini yan yana yazıyor
- Pandas ve Spark aynı tabloyu kuruyor, yayımlanan her sayı testlerde yeniden hesaplanıyor

</td>
</tr>
</table>

---

### 🚀 Gerçek kullanıcısı olan ürünler

<table>
<tr>
<td width="50%" valign="top">

**🍽️ respos** `🔒 Private`
Restoranlar için çok kiracılı (multi-tenant) SaaS POS sistemi. Tek backend, birçok restoran müşterisi — her biri kendi izole verisiyle, kendi kendine kayıt olabiliyor.

- Node.js / Express backend, katmanlı mimari (routes → services → repositories)
- React (web) + Expo/React Native (mobil) istemciler
- JWT auth, restoran bazlı modül/paket erişim sistemi
- Vardiya & kasa yönetimi, reçete bazlı stok takibi, indirim yetkilendirme + denetim kaydı

</td>
<td width="50%" valign="top">

**🎬 YKS Shorties** `🔒 Private` · `📱 App Store & Google Play`
YKS (üniversite sınavı) hazırlığı için AI destekli, kısa video ("reels/shorts" formatında) içerik üreten uygulama.

- .NET backend — Clean Architecture (API / Business / Core / DataAccess)
- React Native (Expo) mobil uygulama
- Python tabanlı video üretim motoru
- v2 canlı, RevenueCat ile abonelik

</td>
</tr>
<tr>
<td width="50%" valign="top">

**📘 KPSS Shorties** `🔒 Private`
Aynı "Shorties" mimarisinin KPSS sınavına uyarlanmış hâli — aynı ekosistemin ikinci ayağı.

- .NET backend, React Native (Expo) mobil
- Python video üretim motoru + web paneli

</td>
<td width="50%" valign="top">

**🎓 ALES Shorties** `🚧 Geliştiriliyor`
Shorties ekosisteminin üçüncü ayağı, ALES sınavına yönelik — henüz repo push edilmedi.

- Aynı .NET + React Native + Python mimarisi
- Yakında

</td>
</tr>
</table>

> Bu projelerin kodu private — ama sorarsan anlatmaktan memnuniyet duyarım.

---

### 🛠️ Teknolojiler

![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=c-sharp&logoColor=white)
![MSSQL](https://img.shields.io/badge/MSSQL-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=flat-square&logo=sqlite&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog-1A1A1A?style=flat-square&logo=verilog&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

---

<div align="center">

Projelerin ayrıntılı yazıları, ölçümleri ve nerede kırıldıkları:
**[omercanatli.com](https://omercanatli.com)**

</div>
