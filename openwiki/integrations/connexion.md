---
type: guide
title: "Connexion au forum et suivi des catégories"
description: "Comprendre la redirection de connexion et les données envoyées pour la navigation."
tags: ["sso", "analytics"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T20:08:12.519Z
sources:
  - id: openwiki-source-b5bc8407fb5c2e8fc60425bb
    resource: repo://javascripts/discourse/api-initializers/sso.gjs
  - id: openwiki-source-f9f01e5651dc833af6d6ea10
    resource: repo://javascripts/discourse/tracking.gjs
  - id: openwiki-source-7451939a371345d4b4d02e79
    resource: repo://settings.yml
generated: { by: "codex", at: "2026-12-01T20:08:12.519Z" }
---

# Connexion au forum et suivi des catégories

L’[initializer SSO](../../javascripts/discourse/api-initializers/sso.gjs) examine l’état connecté du forum et le marqueur de session Propulse. Il utilise le lien configuré pour lancer la connexion. Le lien de gestion du compte vient aussi des [réglages du thème](../../settings.yml).

L’[initializer de suivi](../../javascripts/discourse/api-initializers/privacy-and-analytics.gjs) charge le conteneur TagCommander. Le code de [suivi](../../javascripts/discourse/tracking.gjs) associe les clics de catégorie à un événement de navigation et transmet l’environnement configuré.

Si la connexion change, vérifier la navigation en visite anonyme, après connexion et après déconnexion. Pour le suivi, vérifier un clic dans la barre latérale et un clic sur une carte de catégorie.
