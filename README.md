# millions-questions

Banque de questions d'un jeu de quiz francais personnel, non publie, qui tourne
sur quelques telephones d'une seule famille.

Ce depot ne contient qu'un fichier, `bank.json` : des questions de culture
generale en francais. L'application le telecharge au demarrage pour ajouter de
nouvelles questions sans avoir a reinstaller le binaire.

Aucune donnee personnelle, aucune statistique de joueur, aucun compte : juste
des questions, leurs reponses et une anecdote.

## Forme du fichier

```json
{
  "version": "2026-12-31 18:00",
  "total": 2,
  "questions": [
    {
      "id": "exemple-1",
      "theme": "geo",
      "sub": "Cartes",
      "level": 3,
      "text": "Quel fleuve traverse le plus de pays au monde ?",
      "answers": ["Le Danube", "Le Nil", "Le Rhin", "L'Amazone"],
      "close": ["Le Nil", "Le Congo", "Le Mekong"],
      "fact": "Dix pays, de la Foret-Noire a la mer Noire."
    }
  ]
}
```

`answers` : quatre reponses, la bonne en premier. `close` : trois mauvaises
reponses plus dures, servies en fin de partie. `level` : 1 a 5.

L'application valide chaque question separement et ignore celles qui ne
respectent pas cette forme. Une question d'ici ne peut pas en remplacer une
deja installee.

## Sources

Les anecdotes s'appuient sur Wikipedia. Les images et les sons ne sont pas
distribues ici : ils sont livres avec l'application.
