# Validering av sammanfattningsparser

- Stickprov: **200** sammanfattningar.
- Fullständigt manuellt kontrollerade rader: **157**.
- Precision: **93.5 %** (95 % Wilson 90.6 %–95.5 %).
- Täckningsgrad/recall: **97.4 %** (95 % Wilson 95.2 %–98.6 %).
- Korrigeringsfaktor för extraherat antal: **0.960** (konservativt Wilson-baserat intervall 0.919–1.003; bootstrap på sammanfattningsnivå 0.928–0.994).
- Luleå: manuellt räknade underhändelser/parserträffar i kontrollerade rader: **95/130**, faktor **0.731** (bootstrap 95 % 0.624–0.836).
- Luleå, extra sammanfattningshändelser efter deduplicering: observerat **3939**; indikativt korrigerat **2878** (bootstrap 95 % cirka **2457–3293**).

## Tolkning

Precision mäter hur stor andel av parserns träffar som är riktiga underhändelser. Täckningsgrad mäter hur stor andel av de manuellt identifierade underhändelserna som parsern hittar. Korrigeringsfaktorn är precision/täckningsgrad och ska endast användas som osäkerhetsanalys, inte för att ersätta den observerade serien i dashboarden utan tydlig märkning.
