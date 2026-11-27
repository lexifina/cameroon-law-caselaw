# Cameroun : décisions de justice (privé)

Décisions de justice relatives au Cameroun, une par fichier : `<juridiction>/<année>/<date>-<numéro>.md`. Un commit par
décision, daté à midi (Africa/Douala) du jour de la décision ; trailers `Decided`, `Court`, `Source`, `Source-status`.

## Contenu actuel

- `ccja/` : arrêts de la Cour commune de justice et d'arbitrage (CCJA) de l'OHADA rendus sur des recours formés contre
  des décisions de juridictions du Cameroun ;
- `cour-supreme/` : arrêts de la Cour suprême du Cameroun publiés par la Cour (coursupreme.cm, PDF natifs), ainsi que des décisions de la Cour en droit OHADA ;
- `cour-d-appel-du-littoral/`, `cour-d-appel-du-centre/`, `tribunal-de-premiere-instance-de-douala-bonanjo/`, ... :
  décisions de juridictions camerounaises en droit OHADA.

Source : le jeu de données « OHADA CCJA Court Decisions Corpus » (Maathis-com, Hugging Face, CC-BY-4.0), compilé à
partir des arrêts publiés par la CCJA et de la base OHADATA (ohada.com). Copie secondaire : seul le texte de la décision
est repris ; les résumés du jeu de données, les sommaires d'OHADATA et les observations de doctrine sont omis.
Cour suprême : les arrêts mis en ligne par la Cour (www.coursupreme.cm, rubrique « Arrêts de la Cour Suprême »), texte du PDF publié par la Cour (aucune OCR) ; date et numéro lus dans l’en-tête de l’arrêt.
Exclues : les affaires protégées (mineurs, infractions sexuelles, statut personnel et famille). Les lignes sans date
sont écartées.

Pas repris : Juricaf (contrôle anti-robots sur ses pages de liste ; rien n'est fait pour le contourner) ; OHADATA (ohada.com : ses conditions d'utilisation interdisent l'extraction systématique sans autorisation) ; le Conseil constitutionnel ne publie pas de base de décisions qui nous réponde.
