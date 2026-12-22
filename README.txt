LE COMPTOIR 2.0 - GUIDE DE MISE A JOUR ET DE MAINTENANCE

URL: https://vincentvantroyen.github.io/le-comptoir/
Depot: https://github.com/vincentvantroyen/le-comptoir

MISE A JOUR
1. Dans l'application actuelle: Archives > Exporter JSON. Conserver le fichier dans Fichiers/iCloud Drive.
2. Sur ordinateur: decompresser le ZIP 2.0.
3. Dans le depot GitHub > Code, remplacer les anciens fichiers par TOUS les fichiers de ce ZIP (index.html, app.js, style.css, lessons.json, sw.js, manifest.webmanifest, icones). Ne PAS envoyer le ZIP lui-meme. Les fichiers doivent etre a la racine.
4. Commit changes. GitHub Pages publie depuis main / (root).
5. Attendre la publication. Sur l'iPhone, fermer l'app et la rouvrir avec Internet. Si l'ancienne version persiste, ouvrir le site dans Safari et recharger. Les mises a jour PWA peuvent demander un second lancement.
6. Verifier que la page Archives indique Le Comptoir 2.0, que le parcours affiche 60 missions et que l'ancienne progression est conservee. Sinon, Archives > Restaurer JSON.

POUR DEMANDER UN BUGFIX PLUS TARD
Dans Copilot: "Reprends le projet Le Comptoir / Finance Quest 2.0, depot GitHub vincentvantroyen/le-comptoir. Je joins le ZIP de la version actuelle et ma description du bug. Corrige-le sans perdre la compatibilite des sauvegardes financequest_v01 et comptoir_v2. Rends-moi un ZIP complet avec numero de version et instructions de deploiement." Joindre le ZIP de la version actuellement publiee, et idealement une capture de l'erreur. Ne jamais envoyer les sauvegardes personnelles publiquement.

CONTENU ET LIMITES
60 missions, 6 examens de 10 questions, revisions adaptatives, XP, suivi hebdomadaire, portefeuille fictif a prix fixes, sauvegardes export/import. Les questions de rappel reutilisent certaines questions deja vues; elles ne sont pas toutes uniques. Le simulateur n'utilise pas de prix reels. L'apprentissage n'est pas une recommandation d'investissement. 60 missions = environ 12 semaines a 5 jours/semaine, pas encore les six mois complets.

DONNEES
La sauvegarde est locale a l'installation et au navigateur. L'app importe l'ancienne sauvegarde FinanceQuest si disponible et accepte les anciens fichiers JSON. Conserver un export avant toute mise a jour. Ne pas supprimer les donnees du site sans sauvegarde.
