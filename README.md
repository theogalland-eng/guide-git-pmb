# Git pas à pas : ta branche, tes commits, ta Pull Request

Guide pour débutants du dépôt **PMB-interface**. Version web interactive (les commandes s'adaptent à tes initiales) : https://theogalland-eng.github.io/guide-git-pmb/

**Règles de l'équipe**
- Une branche par personne, nommée avec ses initiales : `SI_PMB`, `RM_PMB`, `CH_PMB`, `TG_PMB`.
- Le code n'arrive dans `main` que par une **Pull Request relue** par un coéquipier.
- Jamais de `git push --force`.

> Dans tout ce guide, remplace `XX_PMB` par **ta** branche (par exemple `RM_PMB`).

```
main   ──●────────────●──────────────────────●──   (ligne officielle, doit toujours marcher)
          \            \ (git merge main)    /
XX_PMB     ●──commit──commit──●──push───────●       (ta ligne, revient dans main par une Pull Request)
```

## Sommaire
- [Les mots à connaître](#les-mots-à-connaître)
- [0. Une seule fois : installer et récupérer le projet](#0-une-seule-fois--installer-et-récupérer-le-projet)
- [1. Créer ta branche à partir de main](#1-créer-ta-branche-à-partir-de-main)
- [2. Enregistrer ton travail : le commit](#2-enregistrer-ton-travail--le-commit)
- [3. Envoyer ta branche sur GitHub : le push](#3-envoyer-ta-branche-sur-github--le-push)
- [4. Te remettre à jour de main](#4-te-remettre-à-jour-de-main)
- [5. Faire entrer ton travail dans main : la Pull Request](#5-faire-entrer-ton-travail-dans-main--la-pull-request)
- [La routine d'une séance](#la-routine-dune-séance)
- [En cas de pépin](#en-cas-de-pépin)
- [Aide-mémoire](#aide-mémoire)

## Les mots à connaître

| Mot | Ce que c'est |
| --- | --- |
| **Dépôt** (repository) | Le dossier du projet suivi par Git. Il existe sur GitHub (le dépôt *distant*, appelé `origin`) et en copie sur ton PC (le dépôt *local*). |
| **Branche** | Une ligne de travail. `main` est la ligne officielle. Ta branche `XX_PMB` est à toi : tu peux y casser des choses sans gêner les autres. |
| **Commit** | Une photo de tes fichiers à un instant, avec un message qui dit ce qui a changé. On peut toujours revenir à une photo. |
| **Push** | Envoyer tes commits de ton PC vers GitHub. Tant que tu n'as pas poussé, ton travail n'est que sur ton PC. |
| **Pull** | Récupérer sur ton PC ce qui a changé sur GitHub. |
| **Merge** (fusion) | Mélanger le travail d'une branche dans une autre. |
| **Pull Request** (PR) | Une demande, sur le site GitHub, pour fusionner ta branche dans `main`. Un coéquipier relit, puis on fusionne. |

## 0. Une seule fois : installer et récupérer le projet

Installe Git depuis [git-scm.com](https://git-scm.com/download/win) (options par défaut), puis ouvre **PowerShell** ou **Git Bash**. Il faut un compte GitHub ajouté comme collaborateur du dépôt, sinon le push est refusé. Au premier push, Windows ouvre une fenêtre de connexion GitHub dans le navigateur : connecte-toi une fois, c'est retenu.

```bash
# Le nom et l'adresse qui apparaîtront sur tes commits (une fois par PC).
# Mets l'adresse de ton compte GitHub pour que GitHub te reconnaisse.
git config --global user.name "Prénom Nom"
git config --global user.email "ton.adresse@exemple.com"

# Va dans le dossier où ranger le projet, par exemple :
cd ~/Documents
# « clone » télécharge tout le dépôt, avec son historique.
git clone https://github.com/theogalland-eng/PMB-interface.git
# Entre dans le dossier créé : toutes les commandes git se tapent DEDANS.
cd PMB-interface
```

## 1. Créer ta branche à partir de main

Créer une branche, c'est copier `main` dans une nouvelle ligne. On part donc d'un `main` **à jour**.

```bash
# 1. Se placer sur main.
git switch main
# 2. Récupérer la dernière version de main depuis GitHub.
git pull
# 3. Créer ta branche (copie de main) et aller dessus. -c = « create ».
git switch -c XX_PMB
# 4. La publier sur GitHub. -u relie ta branche locale à celle de GitHub :
#    ensuite un simple « git push » ou « git pull » suffit.
git push -u origin XX_PMB
```

**Ta branche existe déjà sur GitHub ?** Ne la recrée pas :

```bash
# Télécharge la liste des branches de GitHub.
git fetch
# Git voit que la branche existe sur GitHub et crée la copie locale, déjà reliée.
git switch XX_PMB
# Vérifie : la ligne avec * est la branche où tu es.
git branch
```

## 2. Enregistrer ton travail : le commit

Deux temps : `git add` choisit les fichiers à mettre dans la photo, `git commit` prend la photo avec un message.

```bash
# Où suis-je, qu'est-ce qui a changé ?
#   rouge = modifié mais pas encore ajouté, vert = prêt pour le commit.
git status
# Détail des lignes modifiées (touche q pour sortir).
git diff
# Ajouter un fichier précis (guillemets si le chemin contient des espaces)...
git add "Programme Carte_PMB_2U_with_wifi_interface/fichier.ino"
# ...ou tout ce qui a changé dans le dossier courant.
git add .
# Prendre la photo avec un message clair. -m = message.
git commit -m "Ajoute l'affichage OLED du bus 5 V"
# Les 5 derniers commits, un par ligne.
git log --oneline -5
```

**Un bon message** dit ce que fait le changement : `Ajoute l'affichage OLED du bus 5 V`. À éviter : `modif`, `test`, `fix`. Mieux vaut un commit par petite étape qui marche qu'un énorme commit en fin de séance.

> ⚠️ Vérifie que tu es sur `XX_PMB` avant de commiter, jamais sur `main`. `git status` l'affiche en première ligne.

## 3. Envoyer ta branche sur GitHub : le push

Le push envoie tes commits dans **ta** branche sur GitHub. Ça ne touche pas à `main` : pousse aussi souvent que tu veux, au moins à chaque fin de séance (c'est ta sauvegarde).

```bash
# Envoie les commits de ta branche vers sa copie sur GitHub.
git push
# Si Git répond « has no upstream branch » (branche jamais publiée) :
git push -u origin XX_PMB
```

Push refusé (« rejected », « fetch first ») ? GitHub a des commits que tu n'as pas, par exemple poussés depuis un autre PC. Fais `git pull`, puis recommence le push. **Jamais `--force`.**

## 4. Te remettre à jour de main

Pendant que tu travailles, les autres fusionnent leurs PR dans `main` et ta branche prend du retard. Tu récupères leur travail en fusionnant `main` **dans ta branche**. À faire en début de séance et avant chaque Pull Request. Commite d'abord ton travail en cours.

```bash
# 1. Aller sur main et la mettre à jour depuis GitHub.
git switch main
git pull
# 2. Revenir sur ta branche.
git switch XX_PMB
# 3. Fusionner main dans ta branche. Si un éditeur s'ouvre pour le message,
#    enregistre et ferme-le tel quel.
git merge main
# 4. Envoyer le résultat sur GitHub.
git push
```

### Et s'il y a un conflit ?

Un conflit arrive quand toi et quelqu'un d'autre avez modifié les mêmes lignes. Git s'arrête et marque le fichier :

```text
<<<<<<< HEAD
ta version des lignes
=======
la version venue de main
>>>>>>> main
```

```bash
# Liste les fichiers en conflit (« both modified »).
git status
# Ouvre chaque fichier, garde la bonne version (ou un mélange des deux),
# puis SUPPRIME les trois lignes de marqueurs <<<<<<<, ======= et >>>>>>>.
# Ensuite, marque le conflit comme réglé et termine la fusion :
git add .
git commit -m "Fusionne main dans XX_PMB"
git push
# Perdu au milieu ? Annule la fusion et reviens à l'état d'avant :
git merge --abort
```

## 5. Faire entrer ton travail dans main : la Pull Request

On ne pousse jamais directement sur `main`. Quand une partie marche et est testée sur la carte :

1. Fais l'étape 4 et vérifie que ton code compile toujours.
2. Sur la page du dépôt, clique sur **Compare & pull request** (bandeau jaune), ou onglet **Pull requests** → **New pull request**.
3. Règle les menus : `base: main` ← `compare: XX_PMB`.
4. Titre clair, et en description : ce qui change, comment tu l'as testé.
5. À droite, **Reviewers** : choisis un coéquipier. Puis **Create pull request**.

**Pour celui qui relit**
1. Onglet **Files changed** : lis les modifications, commente une ligne si besoin.
2. **Review changes** → **Approve** si c'est bon.
3. **Merge pull request** → **Confirm merge**. Le travail est dans `main`.

Après une fusion, tout le monde refait l'étape 4. Tu continues sur la même branche `XX_PMB`, pas besoin d'en recréer une. Si GitHub affiche « This branch has conflicts », fais l'étape 4 sur ton PC, règle les conflits et pousse : la PR se met à jour toute seule.

## La routine d'une séance

```bash
# ---- En arrivant ----
cd PMB-interface
git switch main
git pull
git switch XX_PMB
git merge main
git status

# ---- En partant (même si ce n'est pas fini) ----
git status
git add .
git commit -m "Ce que j'ai fait aujourd'hui, en une phrase"
git push    # sauvegarde sur GitHub, ta branche seulement
```

Si une partie est terminée et testée : ouvre une Pull Request (étape 5).

## En cas de pépin

**Je ne sais plus où j'en suis**
```bash
git status                                # branche actuelle et fichiers modifiés : à taper en premier
git branch -a                             # toutes les branches, locales et sur GitHub (remotes/...)
git log --oneline --graph --all -15       # historique en arbre
```

**Git refuse de changer de branche (« would be overwritten »)**
```bash
git stash            # range tes modifications non commitées dans un tiroir
git switch main
# ... plus tard, de retour sur ta branche :
git switch XX_PMB
git stash pop        # ressort tes modifications
```

**J'ai commité sur main par erreur (pas encore poussé)**
```bash
# Tu es sur main avec des commits en trop. Crée une branche qui les garde :
git switch -c XX_PMB_secours
# Remets main exactement comme sur GitHub.
# ATTENTION : seulement après la ligne au-dessus, sinon tu perds les commits.
git switch main
git reset --hard origin/main
# Récupère ces commits dans ta vraie branche.
git switch XX_PMB
git merge XX_PMB_secours
```

**Annuler mon dernier commit (pas encore poussé)**
```bash
# Le commit disparaît, tes modifications restent dans les fichiers.
git reset --soft HEAD~1
```

Déjà poussé ? Ne réécris pas l'historique : corrige avec un nouveau commit.

## Aide-mémoire

| Je veux… | Commande | Remarque |
| --- | --- | --- |
| Copier le dépôt (une fois) | `git clone https://github.com/theogalland-eng/PMB-interface.git` | Crée le dossier `PMB-interface` |
| Savoir où j'en suis | `git status` | À taper avant tout le reste |
| Créer ma branche depuis main | `git switch main` · `git pull` · `git switch -c XX_PMB` | Puis `git push -u origin XX_PMB` |
| Aller sur ma branche | `git switch XX_PMB` | `git branch` montre la branche active (*) |
| Préparer un commit | `git add .` | Ou un fichier précis |
| Faire un commit | `git commit -m "message clair"` | Sur ma branche, jamais sur main |
| Envoyer sur GitHub | `git push` | Ne modifie pas main |
| Me mettre à jour de main | `git switch main` · `git pull` · `git switch XX_PMB` · `git merge main` | Puis `git push` |
| Abandonner une fusion ratée | `git merge --abort` | Retour à l'état d'avant |
| Mettre de côté des modifs | `git stash` · `git stash pop` | Pour changer de branche |
| Voir l'historique | `git log --oneline --graph --all -15` | |
| Entrer dans main | Pull Request sur GitHub | Relue par un coéquipier |
