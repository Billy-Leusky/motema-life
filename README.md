# Motema Life

Application web d'accompagnement au quotidien pour une prise de masse musculaire : nutrition, courses, entraînement, mobilité, hygiène de vie et suivi des progrès.

![Aperçu](apercu.png)

## Fonctionnalités

- **Aujourd'hui** : parole biblique et citation girlie du jour, planning de la journée selon tes horaires, rappels, suivi des calories et macros, eau, pas, sommeil, énergie et récupération.
- **Repas** : besoins calculés (Mifflin-St Jeor + surplus), menus de la semaine avec portions personnalisées, alternatives, adaptation jours de séance / repos.
- **Courses** : liste générée depuis le menu, classée par rayon, quantités au paquet, coût estimé et budget, remplacement des produits indisponibles, prix modifiables.
- **Sport** : programme Motema (4 séances, priorité fessiers & jambes) ou **ton propre programme** (séances, exercices, séries, reps, repos et jours au choix, exercices personnalisés, **exercices suggérés automatiquement** selon le type de séance et le matériel : salle ou maison), suivi des charges, progression conseillée, minuteur de repos.
- **Mobilité** : routine du matin, étirements après séance, récupération jour off, minuteur guidé, calendrier de régularité.
- **Progrès** : poids et poids objectif, mensurations, photos, performances, apports, bilan hebdomadaire ou mensuel avec ajustements recommandés, badges.
- **Au quotidien** : navigation entre les jours pour compléter un oubli, humeur et journal, suivi du cycle menstruel (optionnel), recherche d'aliments, aliments perso et ajouts rapides.
- **Préférences** : menus végétariens, plats à ne plus proposer, remplacement d'exercice selon le matériel, thème clair / sombre.
- **Rappels** : export du planning vers le calendrier du téléphone (.ics avec alerte), notifications quand l'app est ouverte.
- **Installable** : ajoute l'app à l'écran d'accueil, elle fonctionne hors connexion.

## Utilisation

Ouvre `index.html` dans un navigateur ou publie le dépôt avec GitHub Pages. Sur téléphone, utilise « Ajouter à l'écran d'accueil » pour l'installer comme une app.

## Compte et sauvegarde cloud

Dans **Profil → Mon compte**, chaque utilisatrice peut créer un compte (e-mail + mot de passe). Ses données et photos sont alors sauvegardées automatiquement dans le cloud (Supabase, hébergé à Paris) et elle les retrouve sur tous ses appareils en se connectant. Chaque compte ne peut lire que ses propres données (Row Level Security).

## Données

Sans compte, les données restent **dans le navigateur de chaque personne** (localStorage), sur son appareil uniquement. Avec un compte, elles sont aussi sauvegardées dans le cloud. Pour changer d'appareil ou ne rien perdre, utilise **Profil → Mes données → Télécharger une sauvegarde**, puis « Restaurer une sauvegarde ».

Les prix des aliments sont des estimations indicatives et modifiables dans l'app.
