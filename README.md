# 📊 Analýza trendov na trhu s nehnuteľnosťami v Poprade

Kompletná analýza realitného trhu v meste Poprad, zahŕňajúca spracovanie relačnej databázy, SQL analýzu (čistenie dát a trendové výpočty) a vytvorenie interaktívneho investičného dashboardu pre odhad návratnosti investície (ROI).

---

## 🛠️ Použité technológie a nástroje
* **Databáza & SQL:** Supabase (PostgreSQL) – správa tabuliek, čistenie dát, agregačné dopyty, okenné funkcie (`LAG`, `EXTRACT`).
* **Vizualizácia & BI:** Google Looker Studio – tvorba kalkulačky ROI a interaktívneho dashboardu.
* **Dokumentácia:** GitHub Markdown.

---

## 🗄️ 1. Štruktúra databázy
Dáta sú uložené v tabuľke `poprad_reality`:
* `id` (SERIAL PRIMARY KEY)
* `datum_inzercie` (DATE)
* `typ_nehnutelnosti` (VARCHAR)
* `lokalita` (VARCHAR)
* `cena_eur` (INT)
* `rozloha_m2` (NUMERIC)
* `stav` (VARCHAR)
* `balkon_loggia` (BOOLEAN)

---

## 🔍 2. Kľúčové SQL Dopyty

<details>
<summary><b>Čistenie dát (Odstránenie anomálií)</b></summary>

```sql
SELECT * FROM poprad_reality
WHERE (cena_eur / rozloha_m2) BETWEEN 800 AND 6000;
