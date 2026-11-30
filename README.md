# plc-scl-bootcamp

![Platform](https://img.shields.io/badge/Platform-Siemens%20TIA%20Portal-009999?style=flat-square)
![Language](https://img.shields.io/badge/Language-SCL%20(IEC%2061131--3)-blue?style=flat-square)
![PLC](https://img.shields.io/badge/PLC-S7--1200%20%2F%20S7--1500-informational?style=flat-square)
![Progress](https://img.shields.io/badge/Completed-40%20%2F%2040%20Days-brightgreen?style=flat-square)

Siemens TIA Portal (S7-1200 / S7-1500) için temel dijital mantıktan ölçeklenebilir Multi-Instance mimarilerine uzanan **40 günlük SCL (Structured Control Language)** çalışma notları ve saha odaklı kod örnekleri.

Her modül, gerçek bir endüstriyel otomasyon problemini (sinyal gürültüsü, sensör sıkışması, reçete güvenliği, alarm paketleme, durum makinesi kurtarma vb.) modüler ve temiz kod prensipleriyle çözecek şekilde kurgulanmıştır.

---

## Öne Çıkan Mühendislik Prensipleri

- **Kapsülleme ve Modülerlik:** Global DB kirliliğini önleyen `FB` + `Multi-Instance` mimarisi ve `UDT` tabanlı veri paketleme.
- **Deterministik Güvenlik:** Dizi sınır kontrolleri (*Bounds Checking*), `WHILE` Watchdog korumaları, kopuk kablo teşhisi ve `Default-Off` çıkış desenleri.
- **Endüstriyel FSM Mimarisi:** `CASE OF` dışında merkezi zamanlayıcı yönetimi, adım zaman aşımı (*Timeout*), süre donduran `Pause/Resume` ve `First-Out` kök sebep kilitleme.
- **HMI / SCADA Uyumluluğu:** `SHL`/`OR`/`AND` ile `Word` bazlı 16-bit alarm paketleme, `DTL` zaman damgalama ve `Retain` bellek disiplini.

---

## Klasör Yapısı

```text
plc-scl-bootcamp/
├── notes/          # 01–40 arası teorik notlar, kod örnekleri ve saha ipuçları (.md)
├── src/            # TIA Portal'a aktarılabilir SCL kaynak dosyaları (.scl)
└── README.md
```

---

## Müfredat (01–40)

### 1. Dijital Mantık ve FC Temelleri
| # | Konu | Not |
| :--- | :--- | :--- |
| 01 | Boolean Mantığı ve Mühürleme (Latching) | [01-boolean-logic-latching.md](notes/01-boolean-logic-latching.md) |
| 02 | Kenar Algılama (`R_TRIG`/`F_TRIG`) ve Toggle | [02-edges-toggle-button.md](notes/02-edges-toggle-button.md) |
| 03 | `IF / ELSIF / ELSE` Karar Yapıları | [03-if-else-structures.md](notes/03-if-else-structures.md) |
| 04 | FC Arayüz Bacakları (`IN`, `OUT`, `IN_OUT`, `TEMP`) | [04-fc-interface-pins.md](notes/04-fc-interface-pins.md) |
| 05 | Modüler Motor Kontrol FC | [05-modular-fc.md](notes/05-modular-fc.md) |

### 2. Analog Sinyal İşleme
| # | Konu | Not |
| :--- | :--- | :--- |
| 06 | Sayısal Veri Tipleri ve Normalizasyon (`NORM_X`) | [06-data-types-and-normalization.md](notes/06-data-types-and-normalization.md) |
| 07 | Skalalama (`SCALE_X`), `LIMIT` ve Kopuk Kablo | [07-scaling-and-limit.md](notes/07-scaling-and-limit.md) |
| 08 | Analog Limitler ve Alarmlar (`HH`, `H`, `L`, `LL`) | [08-analog-limits-and-alarms.md](notes/08-analog-limits-and-alarms.md) |
| 09 | Histerezis / Ölü Bant (Deadband) | [09-hysteresis-deadband.md](notes/09-hysteresis-deadband.md) |
| 10 | Alçak Geçiren Filtre (EWMA) | [10-low-pass-filter.md](notes/10-low-pass-filter.md) |

### 3. FB, Zamanlayıcılar ve Sayaçlar
| # | Konu | Not |
| :--- | :--- | :--- |
| 11 | FB vs. FC Mimarisi ve `TON` Zamanlayıcı | [11-fb-vs-fc-and-timers.md](notes/11-fb-vs-fc-and-timers.md) |
| 12 | `TOF` ve `TP` Zamanlayıcılar | [12-tof-and-tp-timers.md](notes/12-tof-and-tp-timers.md) |
| 13 | Sensör Debounce Filtresi (`TON` + `TOF`) | [13-sensor-debounce-logic.md](notes/13-sensor-debounce-logic.md) |
| 14 | Flaşör / Osilatör (Blinker FB) | [14-scl-blinker-logic.md](notes/14-scl-blinker-logic.md) |
| 15 | Kalıcı Çalışma Saati Sayacı (`Retain`) | [15-hour-counter-logic.md](notes/15-hour-counter-logic.md) |
| 16 | IEC Sayaçları (`CTU`, `CTD`, `CTUD`) | [16-counters-ctu-ctd.md](notes/16-counters-ctu-ctd.md) |

### 4. Diziler, Döngüler ve Filtreler
| # | Konu | Not |
| :--- | :--- | :--- |
| 17 | Diziler (`Array`) ve `FOR` Döngüsü | [17-arrays-and-for-loops.md](notes/17-arrays-and-for-loops.md) |
| 18 | Dizi Toplama ve Ortalama | [18-array-sum-average.md](notes/18-array-sum-average.md) |
| 19 | Dizi Min / Max Arama Algoritması | [19-array-min-max-search.md](notes/19-array-min-max-search.md) |
| 20 | `WHILE` / `REPEAT` ve Watchdog Koruması | [20-while-repeat-watchdog.md](notes/20-while-repeat-watchdog.md) |
| 21 | Dinamik Dizi İndeksleme (Basit Reçete) | [21-recipe-system.md](notes/21-recipe-system.md) |
| 22 | Shift Register / FIFO (`FOR ... BY -1`) | [22-shift-register-fifo.md](notes/22-shift-register-fifo.md) |
| 23 | Kayan Ortalama Filtresi (Moving Average) | [23-moving-average-filter.md](notes/23-moving-average-filter.md) |

### 5. UDT, String ve Veri Kaydı
| # | Konu | Not |
| :--- | :--- | :--- |
| 24 | PLC Data Types (UDT) | [24-udt-plc-data-types.md](notes/24-udt-plc-data-types.md) |
| 25 | `Array of UDTs` Reçete ve Sınır Güvenliği | [25-array-of-udts-recipe.md](notes/25-array-of-udts-recipe.md) |
| 26 | String Fonksiyonları ve Barkod Ayrıştırma | [26-strings-and-barcode-parsing.md](notes/26-strings-and-barcode-parsing.md) |
| 27 | `CONCAT` ve `VAL_STRG` ile Barkod Üretimi | [27-string-concat-and-val-strg.md](notes/27-string-concat-and-val-strg.md) |
| 28 | `DTL`, `RD_LOC_T` ve Vardiya Takibi | [28-dtl-and-shift-tracking.md](notes/28-dtl-and-shift-tracking.md) |
| 29 | Üretim Log Tamponu (`Array of UDT` + FIFO) | [29-production-log-buffer.md](notes/29-production-log-buffer.md) |

### 6. Durum Makineleri (FSM)
| # | Konu | Not |
| :--- | :--- | :--- |
| 30 | Pnömatik Silindir Sekansı (`A+ B+ B- A-`) | [30-pneumatic-fsm-sequence.md](notes/30-pneumatic-fsm-sequence.md) |
| 31 | `CASE OF` ve Temiz Çıkış Mimarisi | [31-case-and-state-machines.md](notes/31-case-and-state-machines.md) |
| 32 | Sabitler (`Constants`) ve Sihirli Sayılar | [32-enumerations-and-constants.md](notes/32-enumerations-and-constants.md) |
| 33 | Adım Zaman Aşımı (Watchdog Timeout) | [33-state-machine-timeouts.md](notes/33-state-machine-timeouts.md) |
| 34 | Çalışma Modları (`STOP` / `MANUEL` / `AUTO`) | [34-operating-modes-fsm.md](notes/34-operating-modes.md) |
| 35 | Merkezi Adım Zamanlayıcısı (Shared Step Timer) | [35-centralized-step-timer-management.md](notes/35-centralized-step-timer-management.md) |
| 36 | `Pause`, Süre Dondurma, `Resume` ve `Error` | [36-fsm-pause-resume-error.md](notes/36-fsm-pause-resume-error.md) |

### 7. Bitwise ve Ölçeklenebilir Mimari
| # | Konu | Not |
| :--- | :--- | :--- |
| 37 | Bitwise `SHL` ve `OR` Alarm Paketleme | [37-bitwise-shl-or-masking.md](notes/37-bitwise-shl-or-masking.md) |
| 38 | `Word` Bazlı Arıza Analizi (`AND` Maskeleme) | [38-word-based-fault-analysis.md](notes/38-word-based-fault-analysis.md) |
| 39 | Multi-Instance FB Mimarisi | [39-multi-instance-architecture.md](notes/39-multi-instance-architecture.md) |
| 40 | Ölçeklenebilir SCL (`Array of TON_TIME` + First-Out) | [40-scalable-scl-mastery.md](notes/40-scalable-scl-mastery.md) |

---

## Ortam ve Kullanım

- **Geliştirme & Simülasyon:** Siemens TIA Portal (SCL) · S7-PLCSIM (S7-1200 / S7-1500)
- **İçe Aktarma:** `.scl` dosyaları TIA Portal'da **External source files → Add new external file → Generate blocks from source** adımlarıyla doğrudan projeye blok olarak üretilebilir.