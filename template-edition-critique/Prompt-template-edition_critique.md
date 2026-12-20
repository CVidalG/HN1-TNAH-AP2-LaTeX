P · Pourquoi
Je prépare l'édition critique d'un manuscrit latin avec sa traduction française.
Je veux un template LaTeX court que je pourrai remplir avec mon propre texte.

R · Ressources
- Packages reledmac + reledpar (https://ctan.org/pkg/reledpar).
- Bibliographie : \usepackage[backend=biber, sorting=nyt, style=enc]{biblatex}
- Compilation avec LuaLaTeX ; je n'ai pas de police imposée.

É · Exemples (avec un contenu fictif)
- Une note d'apparat attendue : « 3 rexit] regebat T | prudens] om. T »
- Une note de commentaire attendue : « 6 fames : Sur cette famine, voir Martin, 2008… »

C · Critères de réussite
- Le latin et le français sont en deux colonnes sur la même page, pas en pages en regard.
- Il y a trois séries de notes : A = variantes, B = sources, C = commentaire.

- Le template montre : om., add. in marg., corr. ex, \lemma, un \edtext imbriqué,
  un changement de folio et un conspectus siglorum.

I · Instructions
- Utilise l'environnement `pairs` + `\Columns`.
- A et B en paragraphe continu (lemme + « ] »), C à raison d'une note par ligne
  (lemme en italique + « : »).
- Numérote les lignes de 5 en 5, sans le suffixe « R » à droite.
- Crée des macros pour les sigles et les abréviations, afin de pouvoir changer
  leur typographie en un seul endroit.
- Vérifie le rendu visuel avant de m'envoyer les fichiers.

S · Sortie
Un .tex commenté en français, un .bib (4 entrées fictives).
Ne compile rien toi-même