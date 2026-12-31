# Delta Telecom — Dərin Araşdırma

> Tədqiqatçı: Mireli5656
> Tarix: 31 Dekabr 2026
> Repo: az-internet-map
> Mənbə: Hamısı açıq mənbələr — RIPE, IPinfo, OONI, Bloomberg, Cloudflare Radar

Azərbaycan internetinin əsl patronu AzFiberNet deyil, Delta-dır.
AzFiberNet Delta-nın verdiyini satır.

---

## 1. Delta kimdir?

| Məlumat | Dəyər |
| --- | --- |
| Ad | Delta Telecom Ltd |
| Əsas ASN | AS29049 |
| İkinci ASN | AS215148 — DT-SMB |
| Qeydiyyat | AS29049 köhnə, AS215148 02.07.2025 |
| IPv4 | 34,560 + 27,392 = 61,952 |
| Ölkə payı | Təxminən 7.8% |
| Prefiks | 124+ prefiks, anons 31,488 IP |
| Trafik | 1-5 Tbps |
| Tip | NSP — Network Service Provider |
| Ünvan | 69 Müzəffər Həsənov, AZ1012, Bakı |
| Abuse | abuse@delta-telecom.net |
| IRR | AS-AZERSATMEMBERS |
| Peering | Selective — seçici |

---

## 2. 2 ASN niyə var?

- **AS29049** — əsas, böyük müştərilər, ISP-lər
- **AS215148** — DT-SMB, kiçik biznes, 107 prefiks

Eynən AzFiberNet ailəsi kimi: 1 şirkət, 2 ASN, risk bölmək.

Delta-nın özündə də 2 ASN var.

---

## 3. Dünyaya 13 yol

Delta-nın upstream-ləri:

Lumen AS3356, Arelion AS1299, Cogent AS174, GTT AS3257,
TATA AS6453, NTT AS2914, Sparkle AS6762, RETN AS9002,
Zayo AS6461, Orange AS5511, Hurricane Electric AS6939,
NetIX AS57463, RASCOM AS20764

IXP-lər:
DE-CIX Frankfurt, AMS-IX, MSK-IX Moskva, PITER-IX,
NetIX, GNM-IX

Sənin paketin İmişlidən Bakıya, Bakıdan bu yollardan biri ilə
Frankfurta / Moskvaya / Amsterdama gedir.

---

## 4. Ən böyük blokları

- `94.20.0.0/16` — 65,536 IP
- `31.171.0.0/17` — 32,768 IP
- `31.170.224.0/21` — 2,048 IP
- `85.132.20.0/22` — 1,024 IP

Hamısında yazıb: **Leased IPv4 Blocks**

Yəni Delta da IP icarəyə verir. Kiçik ISP-lər Delta-dan IP alır.

Blokların çoxu boşdur: `94.20.160.0/24` — 0 aktiv,
`94.20.158.0/24` — 253 aktiv. Biri dolu, yanındakı boş.
Ehtiyat saxlayırlar.

---

## 5. Downstream-lər — Kim Delta-dan alır?

Delta-dan transit alanlar:

- AzFiberNet AS203971
- Azertelecom AS196925 — eyni zamanda peer dədir
- Seabak LLC AS57675
- Aztelekom, Uninet, CityNet və onlarla kiçik ISP
- MAXINET AS205317, NetPoint AS205367 — ailə vasitəsilə

Azərbaycanda Delta-dan asılı olmayan ISP demək olar ki, yoxdur.

---

## 6. DPI — Bloklama tarixi

### 2015
Avropa Oyunları üçün Allot Communications avadanlığı alındı,
təxminən $3 milyon. Sandvine Bestcomp Group vasitəsilə gətirildi.

### 27 Mart 2017, 11:30 UTC
Qurium tapdı: Delta-nın DPI-si azadliq.info, azadliq.org,
meydan.tv-ni bloklayır. HTTP Host + HTTPS SNI-yə baxır, RST atır.

### 26 Sentyabr 2020
46 gün kəsinti. Bloomberg: Delta + Sandvine YouTube,
Facebook, Instagram live-ı bloklayıb.

### 12 Oktyabr 2026
Instagram və TikTok səhər dayandı. OONI: 8 şəbəkənin hamısında.
Mexanizm: DNS düz gəlir, TCP açılır, ClientHello-da SNI görünən
kimi əlaqə susur. AS215148-də isə TCP reset atılır.

Səbəb: 21 Sentyabrda məktəb forması qaydaları, 12 Oktyabrda
etiraz videoları yayılırdı, həmin gün 37 nəfər həbs olundu.

### İndi
NextDNS, Google, Cloudflare, Quad9, AdGuard — 853 portu
bloklanıb, `*.nextdns.io` SNI-si tutulur. Yalnız DoH 443 ilə
AnExia node-u keçir.

---

## 7. İran məsələsi — 26 May 2026

2025-in aprelində Bakıda TIC (İran) ilə Delta-nın CEO-su
Ramazan Valiyev strateji müqavilə imzalayıb.

26 May 2026-da İran interneti qismən açılanda, AS29049-da
trafik sıçrayışı oldu. İranlı istifadəçilər dünyaya Azərbaycan
IP-si ilə çıxır.

Nəticə: ChatGPT, GitHub Copilot kimi OFAC sanksiyalı saytlar
Delta IP-sini görür, buraxır. O dövrdə AS29049 trafikinin
77.5%-i bot kimi qeydə alınıb.

Delta təkcə Azərbaycanın yox, İranın da çıxış qapılarından biridir.

---

## 8. Nəticə

> AzFiberNet satıcıdır, Delta patrondur.
> Sənin DNS-in, IP-n, blokun hamısı Delta-dan keçir.
> Delta-nın DPI-si sönməsə, AzFiberNet heç nə edə bilməz.

---

## Mənbələr

- RIPE NCC WHOIS — AS29049, AS215148
- IPinfo / WorldIP / DB-IP — 34,560 IP, 124 prefiks
- Cloud.me BGP — 13 upstream, RPKI Valid
- OONI — 12.10.2026 Instagram / TikTok bloklama
- Bloomberg 08.10.2020 — Sandvine + Delta
- Qurium 2017 — DPI, RST, SNI
- Cloudflare Radar — 26.05.2026 İran trafik sıçrayışı
- NextDNS Help Center — DPI, 853 bloklama

---

## Disclaimer

Bütün məlumatlar açıq mənbələrdəndir. Şəxsi məlumat paylaşılmayıb.
Məqsəd infrastrukturu anlamaqdır.
