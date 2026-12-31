# Delta Telecom — Dərin Araşdırma

> **Tədqiqatçı:** Mireli5656
> **Tarix:** 31 Dekabr 2026
> **Repo:** az-internet-map
> **Mənbə:** Hamısı açıq mənbələr — RIPE, IPinfo, OONI, Bloomberg, Cloudflare Radar, Qurium, Freedom House

Azərbaycan internetinin əsl patronu AzFiberNet deyil, Delta-dır.
AzFiberNet Delta-nın verdiyini satır.

---

## 1. Delta kimdir?

| Məlumat | Dəyər |
| --- | --- |
| Ad | Delta Telecom Ltd / Delta Telekom LTD |
| Əvvəlki ad | AzerSat |
| Qurulub | 2000 |
| Direktor | Ramazan Vəliyev — 2000-dən bəri eyni adam |
| Texniki direktor | Rəid Ələkbərli |
| Ünvan | 69 Müzəffər Həsənov, AZ1012, Bakı |
| Köhnə ünvan | 241 Şərifzadə, Bakı |
| Abuse | abuse@delta-telecom.net |
| Telefon | +994 12 404 12 12 |
| IRR | AS-AZERSATMEMBERS |

Freedom House 2013:

> Privately owned but government controlled Delta Telecom, previously known as AzerSat, holding 88% share of market

2014:

> Delta brings 99% of internet traffic into the country, sells to over 30 ISPs

Azərbaycanda beynəlxalq internetə çıxış üçün cəmi 2 lisenziyalı şirkət var: Delta və Azertelecom. Qalan hamı onlardan alır.

---

## 2. 3 ASN — Gizli ailə

Hamı 2 bilir, əslində 3-dür:

| ASN | Ad | IP | Nədir |
| --- | --- | --- | --- |
| AS29049 | Delta Telecom | 34,560 | Əsas backbone |
| AS215148 | DT-SMB | 27,136 | Kiçik biznes, 02.07.2025 |
| AS200446 | AZ-SELNET / SELNET LLC | ~25,000+ | Gizli pərakəndə |

Cəmi: ~87,000 IP, ölkənin ~11%-i

### SELNET = Delta-nın özüdür

Sübut — blok adları:

- `31.171.68.0/22` — DELTA Broadband Network
- `31.170.240.0/21` — DELTA Wimax Network
- `31.171.80.0/21` — DELTA Wimax Network
- `94.20.148.0/22` — DELTA Satellite Network
- `94.20.172.0/22` — DELTA DSL Network
- `62.212.229.0/24` — DELTA LeasedLine Network
- `85.132.108.0/24` — DELTA Broadband Network

Delta ev müştərisini SELNET adı ilə verir.
SELNET payı: 3.4%, 280,244 istifadəçi.

---

## 3. 4 böyük tarixi blok

| Blok | IP | Tarix |
| --- | --- | --- |
| `62.212.224.0/19` | 8,192 | 15.05.2003 — ən köhnə |
| `85.132.0.0/17` | 32,768 | 25.11.2004 |
| `94.20.0.0/16` | 65,536 | 07.07.2008 |
| `31.171.0.0/17` | 32,768 | 31.03.2011 |

Hamısında yazıb: Leased IPv4 Blocks

İçindəki bölgü:

- `94.20.158.0/24` — 253 aktiv, dolu
- `94.20.159.0/24` — 253 aktiv, dolu
- `94.20.160.0/24` — 0 aktiv, boş
- `94.20.91.0/24` — 0 aktiv, boş

Biri dolu, yanındakı boş — ehtiyat saxlayırlar.

---

## 4. Dünyaya 13 yol

Upstream-lər:

Lumen AS3356, Arelion AS1299, Cogent AS174, GTT AS3257,
TATA AS6453, NTT AS2914, Sparkle AS6762, RETN AS9002,
Zayo AS6461, Orange AS5511, Hurricane Electric AS6939,
NetIX AS57463, RASCOM AS20764

IXP-lər:

DE-CIX Frankfurt, AMS-IX, MSK-IX Moskva, PITER-IX,
NetIX, GNM-IX

---

## 5. Texnika — 8.8 Tbit/s

- DWDM / SDH: 8.8 Tbit/s, Nokia + Huawei, 80/88/96 dalğa, 100/200/400 Gbit/s kanallar
- İnternet backbone: 1 Tbit/s-dən çox
- IP/MPLS: 1/10/100 Gbit/s, şifrəli SD-WAN
- Nokia 400G: 25.10.2022 — Bakıda 400GE, ölkə boyu 100GE
- Alcatel-Lucent 2009: IP/MPLS, WiMAX 802.16e — ölkədə ilk
- 2008: backbone-dan sonra ISP üçün 1 Mbit/s $35,000-dən $500-ə düşüb

---

## 6. EPEG Kabeli — Avropa → İran

EPEG — Europe Persia Express Gateway
Avropa — Rusiya — Azərbaycan — İran — Oman

Azərbaycan tərəfi: Delta Telecom
Tərəfdaşlar: İran TIC, Oman Omantel, Rusiya Rostelecom
İşə düşüb: 23.05.2012

Bu kabelə görə 2025-də İranla müqavilə asan imzalanıb.

---

## 7. Peyk — Jupiter + Azerspace

- Jupiter Mərkəzi Peyk Stansiyası — 2018, Cənubi Qafqazda yeganə
- Azercosmos ilə tərəfdaşlıq, Azerspace peykləri
- 500+ VSAT nöqtəsi — dağ kəndləri, fiber getməyən yerlər
- EUTELSAT-ın Qafqazda rəsmi distribütoru

---

## 8. Data Center — DTMDC

- Delta Telecom Baku Main Data Center (DTMDC)
- Ünvan: 69 Müzəffər Həsənov, Bakı
- Uptime Tier III Design + Tier III Facility — 99.982%
- 2009-da ilk data-center, 2 mərtəbəli bina
- İçində: Aztelekom, Gcore, AZ-SELNET, Alfanet, HOSTART, INNET.AZ, Net Sat AB — 7 şəbəkə
- Azərbaycanda cəmi 7 data-center var, Delta-nınkı ən böyüyüdür
- Hosting: 11 AZN/ay + 18% ƏDV, VPS 1 CPU 1 GB RAM
- Co-location: 30 AZN/ay, 1U server

2012-də Delta deyirdi: AzNET-in 60%-i bu data-center-dədir, hədəf 85%-dir.

Reseller-lər: DataCenter.az, Smarthost.az

---

## 9. Downstream-lər — Kim Delta-dan alır?

Birbaşa:

- AzFiberNet AS203971 — sənin provayderin
- MAXINET AS205317, NetPoint AS205367 — ailə vasitəsilə
- Seabak AS57675 — korporativ, 37.32.64.0/20
- Azertelecom AS196925 — həm peer, həm downstream
- Aztelekom AS28787 / AS34170 — dövlət
- Xüsusi Rabitə Dövlət Xidməti AS206977 — 26 prefiks
- KATV1 / AG Telekom AS57293 — 5.197.0.0/16, 65,536 IP
- Azercell AS31721 — 5.191.0.0/16 LTE, Google Cache
- BEEONLINE AS49345 — 94.20.25.0/24, 94.20.162.0/24
- Caspian Telecom AS201167 — 94.20.98.0/24, 62.212.235.0/24
- AZINTEX AS209489 — 94.20.35-39.0/24, 5,632 IP, 01.10.2025 qeydiyyat, 04.12.2026-da 22 prefiks birdən görünüb

Delta-nın özü yazır: Azərbaycandakı bütün ISP-lər, Qafqazda ISP-lərin 78%-i

---

## 10. Müştərilər — Kimlər?

Beynəlxalq Bank, Kapital Bank, Respublika Bank,
Vergilər Nazirliyi, Azercot, Respublika Seysmik Mərkəzi,
Dövlət Gömrük Komitəsi, DİN, Dövlət Sərhəd Xidməti,
Yol Polisi, FHN, bütün rayon icra hakimiyyətləri.

İşçi sayı: 101-250 nəfər. Kiçik komanda, böyük güc.

---

## 11. DPI — Bloklama tarixi

### 2015

Avropa Oyunları üçün Allot Communications avadanlığı alındı, təxminən $3 milyon. Sandvine Bestcomp Group vasitəsilə gətirildi.

### 27 Mart 2017, 11:30 UTC

Qurium tapdı: Delta-nın DPI-si azadliq.info, azadliq.org, meydan.tv-ni bloklayır. HTTP Host + HTTPS SNI-yə baxır, RST atır.

### 26 Sentyabr 2020

46 gün kəsinti. Bloomberg: Delta + Sandvine YouTube, Facebook, Instagram live-ı bloklayıb.

### 12 Oktyabr 2026

Instagram və TikTok səhər dayandı. OONI: 8 şəbəkənin hamısında. Mexanizm: DNS düz gəlir, TCP açılır, ClientHello-da SNI görünən kimi əlaqə susur. AS215148-də isə TCP reset atılır.

Səbəb: 21 Sentyabrda məktəb forması qaydaları, 12 Oktyabrda etiraz videoları yayılırdı, həmin gün 37 nəfər həbs olundu.

### İndi

NextDNS, Google, Cloudflare, Quad9, AdGuard — 853 portu bloklanıb, `*.nextdns.io` SNI-si tutulur. Yalnız DoH 443 ilə AnExia node-u keçir.

---

## 12. İran məsələsi — 26 May 2026

2025-in aprelində Bakıda TIC (İran) ilə Delta-nın CEO-su Ramazan Vəliyev strateji müqavilə imzalayıb.

26 May 2026-da İran interneti qismən açılanda, AS29049-da trafik sıçrayışı oldu. İranlı istifadəçilər dünyaya Azərbaycan IP-si ilə çıxır.

Nəticə: ChatGPT, GitHub Copilot kimi OFAC sanksiyalı saytlar Delta IP-sini görür, buraxır. O dövrdə AS29049 trafikinin 77.5%-i bot kimi qeydə alınıb.

Delta təkcə Azərbaycanın yox, İranın da çıxış qapılarından biridir.

---

## 13. 2015 Yanğın — Ölkə dayandı

BGPmon: Bir gün 12:04 UTC-də Azərbaycanın 94% prefiksi birdən yox oldu.

Səbəb: Delta-nın avadanlığında yanğın.

O gün Delta-dan asılı olmayan yeganə şəbəkə Azertelecom idi, o işlədi, qalan hamı dayandı.

1 bina yansa, ölkə dayanır.

---

## 14. Monopoliya sualı — 2008

Turan.az: "IS DELTA TELECOM MONOPOLIST?"
Osman Gündüz Delta-nı monopoliyada günahlandırıb — internet inkişafına və qiymət düşməsinə mane olur deyə. Ramazan Vəliyev rədd edib.

2007-nin ikinci yarısından Azərbaycanda pulsuz IXP yoxdur. Delta yeganə IXP-ə nəzarət edir və yerli trafiklə beynəlxalq trafikə eyni qiymət qoyur.

---

## 15. Tam xəritə

```text
DÜNYA (Lumen, Telia, Cogent, GTT, TATA, NTT...)
        ↓
  DELTA AS29049 (backbone)
        ↓
  ┌───────┬──────────┬──────────┐
  DT-SMB  SELNET     AZINTEX    BEEONLINE
  AS215148 AS200446  AS209489   AS49345
  (biznes) (ev)       (təzə)     (kiçik)
        ↓
  AzFiberNet → MAXINET → SƏN (İmişli)
  Seabak → korporativ
  KATV1 → kabel TV
  Azercell → mobil + Google Cache
  Xüsusi Rabitə → dövlət
