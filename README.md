# Behind the Door (La Poupée & Le Manoir)

Jeu GDevelop. Ouvrir `odyssey-game.json` avec GDevelop 5.

## Organisation du dossier

```
odyssey-game.json      le projet GDevelop (scènes, événements, objets)
README.md
assets/
  backgrounds/         fonds d'écran (titre, game over, niveau 1)
  boutons/             images des boutons (violet, rouge, gris)
  decor/               meubles et éléments de décor
  interface/           HUD : icônes, cœurs, touches, barre de volume, panneaux
  lumieres/            halos, obscurité, flash rouge, fondu noir
  objets/              objets interactifs (clé, autel, piège...)
  personnages/         poupée, fantôme, citrouille (animations)
  ecran_intro/         images de la scène d'introduction
  ecran_titre/         images de l'écran titre
  intro_hall/          images de la scène Intro_Hall
  fonts/               polices
  sons/                musiques et effets sonores
_a_trier/              fichiers que le jeu n'utilise pas (à supprimer quand c'est confirmé)
```

## Travailler à plusieurs avec Git

- Une branche par personne ou par fonctionnalité (`git switch -c ma-branche`).
- `git pull` avant de commencer, `git push` en finissant.
- Tout le jeu est dans `odyssey-game.json` : évitez de modifier la même scène en même temps.
- Nouvelle image ou nouveau son : le mettre directement dans le bon sous-dossier de `assets/`.
- Ne pas versionner de `.zip` ni de fichiers `.autosave`.
