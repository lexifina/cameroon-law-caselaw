# Cameroon: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Cameroon's case law, which global-law reads at `cameroon/national/caselaw/`.

Decisions of Cameroon's courts and of the international courts that judge its cases, one file and one commit per decision, in decision-date order, each commit dated the day of decision:

| Folder | Contents | Source |
| --- | --- | --- |
| `cour-supreme/<année>/` | Cour suprême du Cameroun | Juricaf (AHJUCAF); the Court's own site coursupreme.cm (judgment PDFs, text layer) |
| `conseil-constitutionnel/<année>/` | Conseil constitutionnel | conseilconstitutionnel.cm (decision PDFs) |
| `ccja/<année>/` | OHADA Cour commune de justice et d'arbitrage judgments on appeals from Cameroonian courts | Juricaf (AHJUCAF); OHADA CCJA Court Decisions Corpus (Maathis-com, from OHADATA) |
| `cour-d-appel-*/, tribunal-*/` | Cameroonian appeal and first-instance decisions in OHADA business law | OHADA CCJA Court Decisions Corpus (Maathis-com, from OHADATA) |

Each file has YAML front matter (court, date, number, url, source). Protected cases (minors, family, sexual offences, health, asylum) are left out. Text as published: Juricaf's text is the version it publishes (pseudonymised by its rules); PDFs are reproduced from their text layer, uncorrected; scanned PDFs without a text layer are not included (no OCR is run).

Currently: 1,214 decisions from 1972-02-08 to 2026-09-03, 97.6% of the 1,244 published by these sources (Juricaf Cameroun collection 514; CCJA appeals from Cameroon 184; Cour suprême and Conseil constitutionnel sites; OHADATA decisions carried over; less copies of the same decision); 26 held back (protected, no text layer, or no readable date). By court folder: ccja 238, cour-supreme 214, cour-d-appel-du-littoral 103, tribunal-de-premiere-instance 101, cour-constitutionnelle 98, cour-d-appel 83, cour-d-appel-du-centre 46, tribunal-de-premiere-instance-de-douala-ndokoti 36, tribunal-de-premiere-instance-de-yaounde-ekounou 34, tribunal-de-premiere-instance-de-yaounde-centre-administratif 31, tribunal-de-premiere-instance-de-bafoussam 26, tribunal-de-premiere-instance-de-douala-bonanjo 26, tribunal-de-grande-instance 25, tribunal-de-grande-instance-du-moungo 20, tribunal-de-grande-instance-de-la-menoua 13, tribunal-de-grande-instance-de-la-mifi 13, tribunal-de-grande-instance-du-wouri 12, tribunal-de-grande-instance-du-mfoundi 12, tribunal-de-premiere-instance-d-edea 12, tribunal-de-premiere-instance-de-dschang 9, cour-d-appel-de-l-ouest 8, tribunal-de-premiere-instance-de-douala 7, tribunal-de-premiere-instance-de-ngaoundere 7, high-court-of-mezam 7, tribunal-de-premiere-instance-de-yaounde 6, tribunal-de-premiere-instance-de-nkongsamba 4, tribunal-de-grande-instance-de-douala 4, tribunal-de-grande-instance-de-yaounde 4, tribunal-de-premiere-instance-de-mbouda 2, cour-d-appel-de-l-adamaoua 2, conseil-constitutionnel 2, tribunal-de-grande-instance-du-haut-nkam 1, tribunal-de-premiere-instance-de-foumban 1, tribunal-de-premiere-instance-de-bangangte 1, tribunal-de-grande-instance-des-bamboutos 1, tribunal-de-grande-instance-de-nkongsamba 1, tribunal-de-bafoussam 1, tribunal-de-grande-instance-de-mbouda 1, tribunal-de-grande-instance-du-noun 1, tribunal-de-grande-instance-de-la-sanaga-maritime 1.

Contains information from Juricaf (https://juricaf.org), made available by the AHJUCAF under the Open Database License (ODbL) 1.0; see LICENSE.
