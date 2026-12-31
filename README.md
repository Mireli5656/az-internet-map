# AZ Internet Map — Azərbaycan İnternet Xəritəsi

> Tədqiqatçı: Mireli5656
> Mənbə: Hamısı açıq mənbələr — RIPE, IPinfo, BGP, IP-DB

Bir DNS gecikməsindən başlayan araşdırma, bütün Azərbaycan internetinin xəritəsinə çevrildi.

## Xəritə

SƏN -> MAXINET -> AzFiberNet -> Delta / Azertelecom -> DÜNYA

## Bölmələr

### 1. AzFiberNet Ailəsi
- AS203971 AzFiberNet, AS205317 MAXINET, AS205367 NetPoint
- AS219485 ELFIBER, AS219253 UNI, AS218873 AZFIBER-X
- Təzə NAT-POOL: 89.213.132.0/23 — GCI London-dan transfer, IPXO

### 2. Patronlar
- Delta Telecom AS29049 — DPI, əsas yol
- Azertelecom AS196925 — fiber sahibi, ehtiyat yol

### 3. Digər Oyunçular
- Seabak LLC AS57675 — 37.32.64.0/20, Flexnet, GO LINE, ATF
- Uninet, Aztelekom, AzInTelecom və s. — əlavə olunacaq

### 4. Problemlər
- CGNAT: 1 IP-yə 146 adam
- DNSSEC yoxdur, 3 nameserver 1 binada
- IPv6 verilmir
- IP-lər proxy bazarında satılır

## Mənbələr
RIPE NCC, IPinfo, Cloudflare Radar, QuanticData, IP-DB, URLhaus

## Disclaimer
Bütün məlumatlar açıq mənbələrdəndir.
