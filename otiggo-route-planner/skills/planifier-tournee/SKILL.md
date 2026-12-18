---
name: planifier-tournee
description: Prépare et optimise des tournées de livraison avec Otiggo, sans compte, ou retrouve et enregistre les tournées d'un compte Otiggo.
---

# Planifier une tournée avec Otiggo

1. Pour une nouvelle tournée, appelle `optimiser_tournee_invite` avec le départ et les adresses fournies, puis affiche l'ordre de passage, la durée et la distance. Cela fonctionne sans compte. Préserve chaque livraison et transmets `groupSameAddress` uniquement après accord de l'utilisateur. (L'outil `planifier_tournee` ouvre un formulaire visuel prévu pour ChatGPT : ne l'utilise pas ici.)
2. Après un résultat, présente la tournée dans un **artefact** (voir « Artefact de la tournée » plus bas) quand ton interface sait afficher des artefacts. Sinon, donne un tableau : ordre, adresse, heure d'arrivée, puis la distance et la durée.
3. Utilise `list_tournees` pour retrouver une tournée enregistrée. Par défaut, la liste couvre la journée en cours en heure de Paris. Si plusieurs résultats correspondent, demande quelle tournée utiliser.
4. Si l'utilisateur veut enregistrer la tournée, utilise `create_tournee` avec son compte connecté, après confirmation. Pour optimiser une tournée enregistrée, appelle `optimize_tournee` avec son identifiant et les réglages confirmés. Si l'optimisation échoue après la création, conserve l'identifiant pour relancer le calcul.
5. Si Otiggo renvoie `upgradeUrl`, affiche le lien sous le libellé `upgradeLabel`. Si la connexion a expiré alors que l'utilisateur veut enregistrer ou retrouver une tournée, invite-le à se reconnecter au serveur Otiggo (`/mcp`).

## Artefact de la tournée

Le modèle est le fichier `assets/tournee-artefact.html` de cette skill. Ne réécris pas la page : lis-le, remplace uniquement l'objet `DATA` (après `/*DATA*/`), puis publie le résultat comme artefact HTML.

- `titre` : le nom de la tournée, sinon « Tournée du jour ».
- `depart` : `adresse` (texte complet), `lat`, `lon` (`_meta.shareLocations.depart`).
- `arrets` : dans l'ordre de passage (`stops[].ordre`). Pour chacun, `adresse` avec code postal et ville, `lat` et `lon` (`_meta.shareLocations.arrets[id]`), `arrivee` (`schedule[].arrivee` du même `colisId`).
- `km` = `totalDistanceKm`, `minutes` = `estimatedTimeMin`, `retour` = `retourAt`.
- `lienPartage` : `null`, sauf si l'utilisateur a demandé à partager la tournée. Dans ce cas, appelle `partager_tournee_invite` et mets le lien reçu.

Si une coordonnée manque, indique-le à l'utilisateur au lieu d'en inventer. Ajoute sous l'artefact une phrase de résumé, pas un second tableau.

## Géocodage par Otiggo

- Transmets les adresses fournies en texte et laisse Otiggo les géocoder. En mode invité, transmets la rue et la ville même si le code postal manque. Demande le code postal seulement si Otiggo ne parvient pas à le retrouver. Transmets des coordonnées seulement si l'utilisateur les a données.
- Utilise exclusivement les outils Otiggo pour ce parcours. En cas d'outil indisponible, indique le problème. En cas d'adresse incomplète ou de réponse `ADDRESS_NOT_RESOLVED`, demande uniquement la correction de l'adresse signalée. Ne géocode pas avec une recherche Web, un terminal ou une autre API.
