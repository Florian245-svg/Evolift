# Evolift — règles pour chaque mise à jour

- Les données restent sur le téléphone (localStorage `evo1` + photos dans IndexedDB `evoP`) : chaque mise à jour doit rester compatible avec les données existantes.
- À chaque mise à jour : augmenter `APPV` dans index.html et `VERSION` dans sw.js.
- À chaque mise à jour : ajouter une entrée en haut de `NEWS` (index.html) avec la nouvelle version et un résumé court des ajouts et améliorations. Ne jamais y mentionner une fonctionnalité supprimée ; si la mise à jour ne fait que supprimer, ne pas ajouter d'entrée.
- Le panneau « Nouveautés » s'affiche une seule fois après une mise à jour (clé `evo1seen`), avec toutes les entrées ratées, jamais à la première installation.
- Notifications : serveur partagé avec PRIME (dépôt Florian245-svg/Prime, dossier server). Ne pas le modifier sans accord.
- Après CHAQUE modification terminée : vérifier que l'app fonctionne, puis créer automatiquement un ZIP complet du projet (fichiers suivis par git, sans .git ni fichiers temporaires) dans le dossier partagé du projet `zips/<app>/`, avec un nom daté et versionné (ex. `evolift-1.12-AAAAMMJJ-HHMM.zip`). Ne jamais écraser un ZIP précédent. Joindre le ZIP au message de fin. Si les deux apps ont été modifiées, fournir les deux ZIP.
