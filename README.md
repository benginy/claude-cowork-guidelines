# Cowork Guidelines (Karpathy-Inspired)

Un skill pour Claude Cowork qui réduit les erreurs courantes des LLM lors de l'utilisation de Cowork.

## Le problème

Basé sur les observations d'Andrej Karpathy (ex-Tesla AI, OpenAI) :

> "Les modèles font des assumptions à ta place sans vérifier. Ils ne gèrent pas leur confusion, ne demandent pas de clarifications, ne surfacent pas les incohérences, ne présentent pas les tradeoffs."

> "Ils adorent overcomplicate le code et les APIs, bloater les abstractions, ne nettoient pas le dead code... implémentent une construction de 1000 lignes quand 100 suffiraient."

## La solution : 4 principes

| Principe | Problème résolu |
|----------|-----------------|
| **1. Think Before Coding** | Arrête les assumptions silencieuses |
| **2. Simplicity First** | Empêche le code bloated |
| **3. Surgical Changes** | Évite les modifications non demandées |
| **4. Goal-Driven Execution** | Transforme les tâches vagues en critères vérifiables |

## Installation

### Option 1 : Double-clic sur le fichier .skill
Télécharge `cowork-guidelines-karpathy-inspired.skill` et double-clique dessus.

### Option 2 : Copie manuelle
Copie le dossier dans `~/.claude/skills/` (ou ton dossier skills Cowork).

## Comment savoir si ça marche ?

### Tests à faire

**Test 1 : Clarification des ambiguïtés**
```
Toi : "Crée un script pour traiter les données"
```
❌ Avant : Claude crée un script générique sans demander
✅ Après : Claude demande "Quel format de données ? CSV, JSON ? Quel traitement ?"

**Test 2 : Simplicité**
```
Toi : "Fais une fonction qui calcule la moyenne d'une liste"
```
❌ Avant : Claude crée une classe MeanCalculator avec 5 méthodes
✅ Après : `def moyenne(lst): return sum(lst) / len(lst)`

**Test 3 : Changements chirurgicaux**
```
Toi : "Change le nom de la variable 'x' en 'count' dans ma fonction"
```
❌ Avant : Claude renomme + reformate + ajoute des docstrings + "améliore" le code
✅ Après : Claude change UNIQUEMENT le nom de la variable

**Test 4 : Critères de succès**
```
Toi : "Ajoute de la validation"
```
❌ Avant : Claude ajoute de la validation random
✅ Après : Claude demande "Quels inputs valider ? Quelles règles ?" ou propose des tests d'abord

## Checklist rapide pour tes coworkers

Avant de valider le code de Claude, vérifie :

- [ ] Claude a-t-il demandé des clarifications AVANT de coder ?
- [ ] Le code est-il le plus simple possible ?
- [ ] Les changements touchent-ils UNIQUEMENT ce qui était demandé ?
- [ ] Y a-t-il des critères de succès vérifiables ?

## Indicateurs de succès

Le skill fonctionne si tu observes :
- Moins de changements inutiles dans les diffs
- Moins de réécritures pour cause d'overcomplexité
- Les questions arrivent AVANT l'implémentation, pas après les erreurs
- Des outputs propres et minimaux

## Crédits

- Observations originales : [Andrej Karpathy](https://karpathy.ai/) (post X/Twitter, décembre 2025)
- Guidelines structurées : [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)
- Adaptation Cowork : Mister IA

## Licence

MIT
