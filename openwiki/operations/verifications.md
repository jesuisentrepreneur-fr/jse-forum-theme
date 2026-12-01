---
type: guide
title: "Contrôler le thème avant une livraison"
description: "Vérifier les traductions, le rendu des sujets et les transitions sur une instance compatible."
tags: ["qa", "localization", "delivery"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T20:08:12.519Z
sources:
  - id: openwiki-source-1cf0af07104754207c41f924
    resource: repo://.github/workflows/merge-main-on-staging.yml
  - id: openwiki-source-779eb2aa45e12ecce4254d67
    resource: repo://javascripts/discourse/api-initializers/seo-headings.gjs
generated: { by: "codex", at: "2026-12-01T20:08:12.519Z" }
---

# Contrôler le thème avant une livraison

Les fichiers [anglais](../../locales/en.yml) et [français](../../locales/fr.yml) définissent les chaînes locales du thème. Pour un nouveau texte, vérifier les deux langues et garder les paramètres interpolés attendus par le connecteur.

L’[adaptation des titres](../../javascripts/discourse/api-initializers/seo-headings.gjs) remplace un titre du cœur Discourse lorsque la bannière du thème fournit déjà le titre de page. Elle restaure le nœud original avant chaque transition. Vérifier le niveau des titres, la description de la liste de sujets et la navigation entre catégories.

Le [workflow](../../.github/workflows/merge-main-on-staging.yml) synchronise `main` vers `staging`. L’instance Discourse détermine quelle branche de thème elle charge. Vérifier ce réglage pour l’instance de recette avant de tester un changement.
