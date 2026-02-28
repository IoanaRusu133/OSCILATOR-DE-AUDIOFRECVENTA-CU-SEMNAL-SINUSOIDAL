# Proiectarea și Realizarea unui Oscilator de Audiofrecvență ⚡

Proiect realizat pentru disciplina **Circuite Electronice Fundamentale 2 (CEF2)** în cadrul facultății de **Electronică, Telecomunicații și Tehnologia Informației (ETTI), UNSTPB**.

## 🎯 Obiectivul Proiectului
Proiectarea, simularea și pregătirea pentru fabricație a unui **oscilator armonic cu punte Wien**. Dispozitivul generează un semnal sinusoidal stabil, reglabil în frecvență și amplitudine, utilizând o structură de amplificator cu două etaje realizată cu tranzistoare bipolare.

## ⚙️ Date de Proiectare și Performanțe
* **Gama de frecvențe:** Reglabilă între **500 Hz și 5 kHz**.
* **Amplitudine ieșire:** Reglabilă în intervalul **0 - 500 mV**.
* **Alimentare:** Bipolară simetrică de **±15V**.
* **Rezistență de sarcină:** 1.2 kΩ.
* **Tehnologie PCB:** SMT (Surface Mount Technology) pe suport FR4 dublu strat, dimensiuni **40x40 mm**.

## 📋 Arhitectura Circuitului
Circuitul este construit în jurul a trei blocuri fundamentale:

1. **Amplificatorul cu două etaje:**
    * **Primul etaj:** Amplificator diferențial (Q1-Q4) pentru rejecția modului comun.
    * **Al doilea etaj:** Etaj de amplificare (Q7) pentru creșterea amplitudinii semnalului.
    * **Polarizare:** Realizată prin oglinzi de curent (Q5, Q6, Q8) pentru stabilitate termică.
2. **Bucla de Reacție Pozitivă:** O rețea Wien care determină frecvența de oscilație prin grupuri RC reglabile.
3. **Bucla de Reacție Negativă:** Un divizor rezistiv echipat cu **diode Zener (BZX84-C10)** pentru limitarea automată a amplitudinii și prevenirea saturării semnalului.



## 🛠️ Implementare și Simulare
* **Simulare SPICE (OrCAD):** Analiza în domeniul timp (Transient) a confirmat amorsarea oscilațiilor conform criteriului **Barkhausen**.
* **Analiza PSF:** Punctul static de funcționare a fost calculat pentru a menține ieșirea la o masă virtuală de **0V**, asigurând o excursie maximă a semnalului.
* **Design PCB:** Layout realizat cu respectarea regulilor de gardare (keep-out) de 1.2 mm și utilizarea componentelor SMD (capsulă 0805).

## 📂 Documentație și Producție
Proiectul include toate rapoartele necesare procesului de fabricație:
* **Bill of Materials (BOM):** Lista completă a componentelor necesare asamblării.
* **Design Rules Check (DRC):** Verificarea integrității conexiunilor electrice.
* **Layout PCB:** Straturi de proiectare (SilkScreen, Top, Bottom, Solder Mask).

---

**Student:** Rusu Ioana - Sorina  
**Grupa:** 433 B  
**An universitar:** 2025-2026  
**Coordonatori:** Prof. dr. ing. Dragoș Dobrescu, Ș.l. dr. ing. Mădălin Moise
