# Schéma YAML des personnages — V1

Commun à Branca Récit et Branca Illustrations. Préserver les corrections manuelles et les corps Markdown.

Champs racine : id, nom, type, espece, genre, classe, taille_cm, origine, physique, variantes, premiere_apparition, derniere_apparition, statut_vital, graphisme, relations, statut_fiche. Genre : feminin, masculin, autre, indetermine ou null. Type : PJ, PNJ, groupe, familier, entite ; les anciens types restent à migrer sans perte de sens.

Physique : peau, pelage, cheveux, yeux, morphologie, age_apparent, signes_distinctifs, tenue_reference, taille_precision, taille_fin_cm. Null si non renseigné ou non pertinent ; ne pas inventer. Variantes : liste de nom, chapitre, temporaire et détails éventuels.

Apparitions : CH_01 etc., null si non établi. Dernière apparition = dernière intervention documentée, pas nécessairement décès. Statut vital : vivant, mort, disparu, inconnu, non_applicable. Ne pas déduire un décès d’une absence.

Relations directionnelles : liste de id, nature (dernier état connu), evolution (liste chronologique de chapitre, nature, description facultative). Chapitre null si date inconnue. Plusieurs relations simultanées possibles. Exemple Psodia → Personne : méfiance initiale, amitié finale, chapitre du rapprochement inconnu.

Graphisme : conserver les références existantes ; cible de normalisation : mapping de rôles vers chemins relatifs. Ne pas supprimer de référence. Les anciens formats et valeurs sont à auditer avant migration.
