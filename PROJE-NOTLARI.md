# US Plast TDS Projesi — Proje Notları (devir için)

Bu dosya, projeye yeni bir Claude oturumunda (ör. masaüstü uygulamasında, OneDrive klasöründe) devam edebilmek için hazırlandı.

## Durum (12/2026)

| Belge | Dosya | Doküman no |
|---|---|---|
| Multiwall Polycarbonate Sheet | `tds/pdf/TDS-Final-Multiwall-Polycarbonate.pdf` | TDS-PC-MW-01 Rev. 00 |
| Solid Polycarbonate Sheet | `tds/pdf/TDS-Final-Solid-Polycarbonate.pdf` | TDS-PC-S-01 Rev. 00 |
| Extruded Acrylic (PMMA) Sheet | `tds/pdf/TDS-Final-Extruded-Acrylic.pdf` | TDS-PMMA-X-01 Rev. 00 |
| Twin Wall (Fluted) Polypropylene Sheet | `tds/pdf/TDS-Final-Twin-Wall-Polypropylene.pdf` | TDS-PP-TW-01 Rev. 00 |
| Solid PC black speck şartnamesi (GP / OP) | `tds/pdf/QS-PC-S-Inclusion-Specification.pdf` | QS-PC-S-01 Rev. 00 |

Her ürün için ayrıca `TDS-Draft-*` (kaynak etiketli taslak) ve `TDS-Template-*` (boş şablon) üretilir. Müşteriye yalnızca `TDS-Final-*` gider.

## PDF'leri üretmek

Gerekenler: Node.js ve Playwright (Chromium).

```bash
npm install playwright
npx playwright install chromium
node tds/build.js        # 4 ürün: Template, Draft, Final
node tds/inclusion.js    # GP/OP black speck şartnamesi
node tds/benchmark.js    # rakip karşılaştırma sayfaları (yalnızca şirket içi)
```

- Bütün değerler `tds/build.js` içinde, ürün bloklarında (`buildDocs()`), `V('değer', 'kaynak')` biçiminde.
- Kaynak etiketleri yalnızca taslakta görünür; finalde otomatik kalkar. Finalde boş satır/sütunlar da gizlenir.
- `final: true` olan ürünler için Final PDF üretilir. `NO_SI = true` olan ürünlerde yalnızca ASTM / imperial birim gösterilir (dört üründe de açık).
- Uygulama fotoğrafları: `tds/assets/photos/` (lisans notları `README.txt` içinde). Final sürüm yalnızca var olan fotoğrafları gösterir.

## Verilen kararlar (özet)

- Birimler: yalnızca ASTM / imperial (SI kaldırıldı). Marka adı yok; ürün adı başlıkta, açıklamalarda "US Plast".
- İletişim: US Plast · 1128 Roosevelt Avenue, York, PA 17404, USA · +1 (717) 356-2448 · info@usplast.com · www.usplast.com
- Sertifika ve garanti bölümleri yok (Solid PC'de yalnızca UL 972 sertifikası var).
- "Product Availability" altında: "* For other colors and sizes, please contact our sales team."
- **Multiwall PC:** LT / U / R değerleri Işık Plastik TDS ve CE DoP'lerinden. Yanmazlık: ASTM E84-01 Class A, D635-74 CC1, D2843-93, D1929-68 > 650 °F. Dolu dayanımı PASS* (above 8 mm).
- **Solid PC:** değerler TUFFAK GP (PDS004) ile doğrulandı; kendi QAI testleri: E84 Class A (FS 10 / SD 250), D635 CC1, D1929 825 °F, D638 UV sonrası +%2,4 PASS (Miami-Dade #0445). QAI rapor numaraları belgeye yazılmayacak (QAI yazılı onayı önerildi). Kalınlık 1,5–15 mm; tolerans < 6 mm ±%10, ≥ 6 mm ±%5; en −0/+0.157 in, boy −0/+0.236 in, gönye max 0.197 in, düzlük %0,5 (0.06 in/ft, ISO 11963 / EN 16240). Renk Clear** (renkli üretim talebe göre).
- **Akrilik:** değerler OPTIX PDS204 ile; yanmazlık yalnızca UL 94 HB ve DIN 4102-1 B2. Kalınlık 2–12 mm; renkler Clear; White 7328, 7508, 2447; Gray 2064, 2074. En/boy/sehim ASTM D4802.
- **Twin Wall PP:** değerler Coroplast (resin CSS-001, tolerans tablosu) ağırlıklı; kalınlık 3–13 mm; gramaj 4 mm 550–750, 8 mm 1.800, 13 mm 2.200 g/m² (US Plast). Square-cut boy 0/+3/8 in; Cut-to-Size: en ±1/8 in, boy 0/+1/8 in. Yüzey direnci satırı yerine antistatik/iletken not.
- **Black speck şartnamesi:** GP 0.032"–0.0625" ≤ 2 / ft², OP ≤ 1 / ft²; < 0.032" sayılmaz; > 0.0625" yok (Plaskolite TCH-049 / TCH-051 ile aynı).

## Açık konular

- Twin Wall PP: 3, 5, 6 mm gramajları tipik değer; 10 mm (2.130 g/m², Primex) 13 mm'ye çok yakın — kontrol edilmeli. Options listesi teyit edilmeli.
- Multiwall PC: kalınlık tablosundaki ağırlık / bükme yarıçapı ve renkli LT/SHGC değerleri rakip kaynaklı.
- Benchmark PDF ve `ABD-Rakip-Analizi.md` içindeki Solid PC düzlük değeri eski (yanlış) — düzeltilmeli.
