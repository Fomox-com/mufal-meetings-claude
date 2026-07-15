# Mufal pour Claude Code — manuel d'utilisation

Mufal Meetings donne à Claude Code le contexte réel de vos projets à partir des réunions synchronisées dans Mufal Cloud. L'intégration est en lecture seule : elle consulte et analyse les données, sans modifier ni supprimer un projet ou un meeting.

## Préparer Mufal

1. Connectez-vous à l'application Mufal.
2. Créez un projet avec un nom explicite, un objectif et, si utile, une mémoire persistante.
3. Associez chaque meeting au bon projet.
4. Vérifiez que les meetings sont synchronisés dans Mufal Cloud.

Les meetings et documents uniquement stockés sur l'appareil ne sont pas accessibles à Claude Code.

## Installer le plugin

```bash
claude plugin marketplace add https://github.com/Fomox-com/mufal-meetings-claude
claude plugin install mufal-meetings@fomox
```

Redémarrez Claude Code ou exécutez `/reload-plugins` après une installation ou une mise à jour.

## Connecter le compte Mufal

1. Lancez Claude Code en mode interactif.
2. Exécutez `/mcp`.
3. Sélectionnez `plugin:mufal-meetings:mufal`.
4. Choisissez l'authentification et connectez votre compte Mufal dans le navigateur.

Important : la dernière redirection OAuth de Claude Code va vers une URL locale du type `http://localhost:<port>/callback`. C'est normal : Claude Code ouvre un serveur local temporaire pour recevoir le code. Si Chrome affiche `ERR_CONNECTION_REFUSED`, relancez l'authentification depuis une session Claude Code encore ouverte avec `/mcp`, car le serveur local n'écoutait plus au moment du retour.

Claude Code découvre automatiquement OAuth à partir du serveur Mufal. Sur une version récente qui fournit la commande, la connexion peut aussi être lancée avec :

```bash
claude mcp login plugin:mufal-meetings:mufal
```

## Poser des questions

Le skill se déclenche automatiquement. Vous pouvez aussi l'appeler explicitement avec `/mufal-meetings:mufal-meeting-context`.

Exemples :

- « Donne-moi le statut du projet Atlas à partir de tous ses meetings, avec les dates et les actions ouvertes. »
- « Construis la chronologie des décisions du projet Atlas depuis le 1er juin. »
- « Quelles exigences discutées dans les meetings du projet Atlas concernent ce repository ? »
- « Retrouve qui s'est engagé sur la migration et dans quel meeting. »
- « Prépare mon prochain meeting : dernières décisions, risques, actions et questions non résolues. »
- « Compare les deux derniers meetings et signale les contradictions. »

Claude commence par identifier le projet, charge son objectif et sa mémoire, puis parcourt ses meetings. Pour une preuve précise, il recherche les transcripts et ouvre le meeting correspondant.

## Données accessibles

- nom, objectif et mémoire persistante du projet ;
- nombre de meetings et période couverte ;
- titre, date, durée et résumé de chaque meeting ;
- points clés, actions, speakers et interactions IA disponibles ;
- extraits ou transcript complet lorsqu'ils sont nécessaires ;
- historique de chat sauvegardé dans un meeting.

Les réponses doivent citer les titres et dates. Le skill distingue les paroles du transcript, les résumés générés par IA et la mémoire du projet.

## Utilisation avec un repository

Ouvrez le repository dans Claude Code, puis demandez :

> Analyse le contexte du projet Mufal « Atlas », identifie les exigences décidées dans les meetings, puis compare-les à l'implémentation actuelle de ce repository. Cite les meetings et dates pour chaque écart.

Claude combine alors les fichiers présents dans le repository et le contexte récupéré depuis Mufal. Une décision de meeting n'est pas considérée comme implémentée tant que le code ne le confirme pas.

## Confidentialité et dépannage

- OAuth protège la connexion ; Claude Code ne reçoit pas le mot de passe Mufal.
- Les outils sont en lecture seule et limités au compte connecté.
- L'accès utilise les permissions `meetings:read` et `projects:read`.
- Utilisez `/mcp` pour réauthentifier ou effacer l'authentification.
- Si un meeting manque, vérifiez sa synchronisation et son association au bon projet.
- Si le navigateur arrive sur `localhost` avec une erreur de connexion refusée, retournez dans Claude Code et relancez l'authentification sans fermer la session Claude.
- Si les nouveaux outils n'apparaissent pas, exécutez `/reload-plugins` ou redémarrez Claude Code.
