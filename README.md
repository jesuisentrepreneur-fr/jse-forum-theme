# Thème Discourse du forum Propulse

Ce thème habille le forum et adapte les catégories, la navigation et la connexion à l’identité Propulse. Il se charge dans une instance Discourse.

## Travailler sur le thème

- `about.json` décrit le thème et sa palette.
- `settings.yml` déclare les liens de connexion et de gestion du compte ainsi que l’environnement de suivi.
- `javascripts/discourse/` contient les initializers, les connecteurs et le suivi des interactions.
- `locales/`, `common/` et `mobile/` contiennent les traductions et les points d’entrée des styles.

Utiliser une instance Discourse de test qui correspond à la version exploitée. Charger le thème depuis la branche de travail. Renseigner les réglages de test dans l’administration de l’instance. Les fichiers YAML et JSON se vérifient localement. Les composants et leurs sélecteurs se vérifient dans Discourse.

## Vérifications avant la PR

Ouvrir la PR vers `staging`. Vérifier l’affichage des sujets et catégories sur ordinateur et mobile, le parcours de connexion et de déconnexion, ainsi que l’accessibilité des titres si le changement les touche.

Le [wiki développeur](openwiki/quickstart.md) contient les points de contrôle par type de modification.
