# ALTI-Connect — releases

Ce dépôt public contient uniquement les **installateurs Windows** d'ALTI-Connect et la
**politique de mise à jour** lue par l'application. Le code source est privé.

- Téléchargement : onglet [Releases](https://github.com/AlexTagne2005/ALTI-Connect-releases/releases/latest)
- Chaque installateur est accompagné de son empreinte SHA-256 (`.sha256`).
- `update-policy.json` (+ sa signature) : version minimale supportée, lue par l'application
  pour proposer ou exiger une mise à jour. Aucune donnée n'est envoyée lors de cette vérification.

Les releases sont publiées automatiquement par l'intégration continue du dépôt principal.
