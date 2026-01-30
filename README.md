# Claude Cowork Guidelines (Karpathy-Inspired)

Un skill pour Claude Cowork qui réduit les erreurs courantes des LLM lors de **toutes les tâches** : documents, spreadsheets, présentations, scripts, automatisations.

## Le problème

Basé sur les observations d'Andrej Karpathy (ex-Tesla AI, OpenAI) sur Claude Code, **adaptées pour Cowork** :

> "Les modèles font des assumptions à ta place sans vérifier. Ils ne gèrent pas leur confusion, ne demandent pas de clarifications, ne surfacent pas les incohérences, ne présentent pas les tradeoffs."

> "Ils adorent overcomplicate... implémentent une construction de 1000 lignes quand 100 suffiraient."

Ces problèmes s'appliquent aussi aux docs, spreadsheets et présentations — pas qu'au code.

## La solution : 4 principes

| Principe | Problème résolu |
|----------|-----------------|
| **1. Réfléchir Avant d'Agir** | Arrête les assumptions silencieuses |
| **2. Simplicité d'Abord** | Empêche les outputs bloated |
| **3. Changements Chirurgicaux** | Évite les modifications non demandées |
| **4. Exécution Orientée Objectif** | Transforme les tâches vagues en critères vérifiables |

## Installation

### Option 1 : Double-clic sur le fichier .skill
Télécharge `claude-cowork-guidelines.skill` et double-clique dessus.

### Option 2 : Copie manuelle
Copie le dossier dans ton dossier skills Cowork.

## Comment savoir si ça marche ?

### Tests à faire

**Test 1 : Clarification des ambiguïtés**
```
Toi : "Fais-moi un récap de ce document"
```
❌ Avant : Claude produit un récap générique
✅ Après : Claude demande "Pour quel public ? Quelle longueur ? Points clés à inclure ?"

**Test 2 : Simplicité**
```
Toi : "Crée un tableau avec les ventes par mois"
```
❌ Avant : Claude crée un spreadsheet avec 10 onglets, graphiques, et formules complexes
✅ Après : Un seul tableau simple avec les colonnes demandées

**Test 3 : Changements chirurgicaux**
```
Toi : "Corrige la faute d'orthographe dans le titre"
```
❌ Avant : Claude corrige + reformate + réorganise les sections + "améliore" le style
✅ Après : Claude corrige UNIQUEMENT la faute d'orthographe

**Test 4 : Critères de succès**
```
Toi : "Améliore cette présentation"
```
❌ Avant : Claude fait des changements random
✅ Après : Claude demande "Améliorer quoi ? Le design ? Le contenu ? Pour quel objectif ?"

## Checklist rapide pour tes coworkers

Avant de valider l'output de Claude, vérifie :

- [ ] Claude a-t-il demandé des clarifications AVANT d'agir ?
- [ ] L'output est-il le plus simple possible ?
- [ ] Les changements touchent-ils UNIQUEMENT ce qui était demandé ?
- [ ] Y a-t-il des critères de succès vérifiables ?

## Indicateurs de succès

Le skill fonctionne si tu observes :
- Moins de changements inutiles dans les outputs
- Moins de réécritures pour cause d'overcomplexité
- Les questions arrivent AVANT l'exécution, pas après les erreurs
- Des outputs propres et minimaux

## Crédits

- Observations originales : [Andrej Karpathy](https://karpathy.ai/) (post X/Twitter, décembre 2025)
- Guidelines structurées : [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)
- Adaptation Cowork : Mister IA

## Licence

MIT
