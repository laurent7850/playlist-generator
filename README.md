# playlist-generator

Formulaire public du **générateur de playlist classique** Radio Nostalgie, utilisé
toute l'année.

- Page : https://laurent7850.github.io/playlist-generator/
- Webhook : `POST /webhook/playlist-generator` (VPS Hostinger)
- Workflow n8n : `Génération Playlist Personnalisée` (`8N7Vb3R8mrBK6DLl`)
- Jours de passage antenne : **lundi-vendredi**

## Édition Été : projet séparé

L'édition Été **ne vit plus dans ce repo**. Elle a son propre projet, son propre site et
son propre workflow :

- Repo : [`playlist-generator-ete`](https://github.com/laurent7850/playlist-generator-ete)
- Page : https://laurent7850.github.io/playlist-generator-ete/
- Workflow n8n : `Génération Playlist Personnalisée — ÉTÉ` (`Mrvg6cCeYZEcpv1y`)
- Jours de passage antenne : samedi uniquement, et seulement pendant la saison

`ete.html` n'est plus qu'une page de redirection vers ce nouveau site, conservée pour les
liens et favoris existants.

Cette séparation vient d'une régression réelle : les deux pages ayant longtemps cohabité
ici, la règle « samedi uniquement » de l'été a été appliquée par erreur au générateur
classique, qui refusait alors toutes les dates valides. **Aucune modification faite pour
l'été ne doit atterrir dans ce repo.**

## Fonctionnement

`index.html` est une page statique sans build ni dépendance : elle poste le formulaire au
webhook n8n. Un push sur `main` déploie via GitHub Pages (compter ~1 minute).

Règles de date : lundi-vendredi. Un samedi ou un dimanche est refusé avec un message
persistant et le champ revient à la dernière valeur valide — jamais de correction
silencieuse (l'ancien comportement décalait la date choisie au lundi suivant sans le dire).
Le parsing ISO est fait en heure locale pour éviter la dérive UTC.

Texte collé : le workflow (fonction `parseAnswers`, copiée à l'identique dans les nœuds
`1b` et `4`) lit les deux formats connus — l'ancien (`Participant:` puis la valeur à la
ligne) et celui en vigueur depuis le 2026-11-24 (intitulés sans deux-points, lignes vides
entre les blocs et entre chaque question et sa réponse). Si le format change encore et que
l'email affiche « - » pour le participant, c'est cette fonction qu'il faut adapter : sans
elle, les réponses aux questions n'arrivent plus non plus au modèle.

Code d'accès (depuis le 2026-12-19) : la page demande un code, le garde dans le
`localStorage` du navigateur (clé `playlistAccessCode`) et l'envoie dans l'en-tête
`X-Playlist-Token` de chaque POST. Aucun code n'est écrit dans ce dépôt. La valeur de
référence est dans 1Password (« Dev - Claude » › `n8n Playlist-Generator-Webhook token`) et,
côté serveur, dans un credential n8n Header Auth porté par le nœud `1. Webhook`. Un HTTP
**401/403** efface le code mémorisé et la page en redemande un.

## Données

Catalogue et feuille `Blacklist` (exclusion 21 jours) sur Google Sheets, côté n8n. Ils
restent partagés avec l'édition Été : un titre sorti d'un côté est écarté de l'autre
pendant 21 jours. C'est le seul lien restant entre les deux projets, et il est volontaire.

## Mémoire des auditeurs (depuis le 2026-09-24)

Un auditeur déjà passé à l'antenne dans les **12 derniers mois** n'est pas repris sans
confirmation. Le workflow n8n (nœuds `1b` à `1g`) vérifie l'auditeur **avant** tout appel
au LLM :

- **même prénom ET même téléphone** → seul cas d'alerte (depuis le 2026-10-22) : le
  workflow répond **HTTP 409** avec `{ alreadyAired, certain, occurrences[] }`, la page
  affiche les passages (bandeau rouge) et propose **Générer quand même** (renvoi avec
  `force: true`) ;
- **prénom seul, ou téléphone seul avec un autre prénom** → aucune alerte : ni blocage,
  ni avertissement dans l'email. `possibles[]` est toujours vide (`possibleRepeat: false`),
  gardé pour ne pas casser les nœuds email et réponse. Motif : les 144 lignes importées
  de l'historique ne contiennent qu'un prénom et signalaient tous les homonymes.
Une régénération pour la même date de passage (même téléphone) n'est pas considérée comme
un doublon.

Stockage : onglet `Auditeurs` du même Google Sheet — `Date passage`, `Nom`, `Localite`,
`Empreinte tel`, `Source`, `Enregistre le`.

- Le téléphone n'est **jamais stocké en clair** : empreinte HMAC-SHA256 dont la clé
  `LISTENER_HMAC_KEY` vit dans `/root/.env` sur le VPS (lue par le nœud `1c` via `$env`).
  Perdre ou changer cette clé rend les empreintes existantes inutilisables.
- Numéros normalisés au format `+32…` avant hachage (`0470…`, `+32 470…`, `0032470…`
  donnent la même empreinte).
- Purge automatique le 1er de chaque mois (nœuds `P0` à `P3`) : lignes de plus de 12 mois
  supprimées.
- Historique importé : passages des 12 derniers mois repris de l'onglet `Blacklist`
  (nom seul, source `historique-blacklist`) et des exécutions n8n encore conservées
  (téléphone + localité, source `historique-execution`).

Ce traitement doit figurer au registre RGPD (finalité : éviter de reprogrammer un même
auditeur ; conservation : 12 mois).
