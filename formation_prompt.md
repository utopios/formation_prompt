# Formation IA : Prompt engineering

## Objectif
Apprendre a formuler des prompts clairs, reproductibles et utiles pour obtenir des reponses fiables de modeles d'IA.

## Public cible
- Equipes produit, marketing, support, data
- Developpeurs et non-developpeurs

## Pre-requis
- Connaitre les bases d'un LLM (prompts, reponses, limitations)
- Savoir decrire un besoin de maniere precise

## Duree
- 1 jour (7 heures) ou 2 demi-journees

## Programme
### 1) Fondamentaux des prompts
- Objectifs: comprendre ce qu'un LLM fait (prediction de texte), ses limites, et pourquoi la formulation compte.
- Contenu:
  - Difference entre instruction, contexte, donnees et contraintes.
  - Effets du ton, de la precision, et des exemples sur la sortie.
  - Erreurs frequentes: ambiguite, objectifs multiples, manque de contexte.
- Atelier: comparer 3 versions d'un meme prompt et mesurer la qualite des reponses.

### 2) Structure d'un bon prompt
- Objectifs: apprendre un squelette reutilisable pour produire des reponses fiables.
- Contenu:
  - Contexte: but, audience, niveau de detail attendu.
  - Objectif: resultat mesurable (ex: resume en 5 points, plan en 8 titres).
  - Contraintes: longueur, ton, format (tableau, JSON, liste).
  - Exemples: entree/sortie qui fixent le style.
  - Verification: criteres de qualite et conditions d'arret.
- Atelier: transformer un prompt vague en prompt structure, puis tester la stabilite.

### 3) Techniques utiles
- Objectifs: utiliser des techniques simples pour guider le modele sans le surcharger.
- Contenu:
  - Few-shot: 1 a 3 exemples courts, bien choisis.
  - Roles: demander un point de vue (expert, auditeur, coach) pour cadrer la reponse.
  - Delimiters: baliser les donnees (<<< >>>) pour eviter les confusions.
  - Iteration: boucle test > feedback > prompt ajuste.
- Atelier: creer un prompt avec exemples, puis l'alleger sans perdre en qualite.

### 4) Cas pratiques
- Objectifs: appliquer les prompts a des besoins metier concrets.
- Contenu:
  - Redaction: email client, brief creatif, FAQ interne.
  - Analyse: resume de documents, extraction d'informations, classification.
  - Ideation: generation d'angles, plans, slogans.
  - Dev: tests unitaires, documentation, refactor de fonctions.
- Atelier: 2 cas au choix selon les equipes (marketing, support, produit, dev).

### 5) Evaluation et qualite
- Objectifs: evaluer la qualite et reduire les risques.
- Contenu:
  - Criteres objectifs: format, completude, factualite, ton.
  - Tests A/B: comparer deux prompts et mesurer l'impact.
  - Gestion des risques: hallucinations, biais, donnees sensibles.
- Atelier: definir une grille de qualite pour un cas d'usage reel.

### 6) Prompt library et gouvernance
- Objectifs: industrialiser l'usage des prompts dans l'equipe.
- Contenu:
  - Fiches prompt: but, entree attendue, format de sortie, exemples.
  - Versioning: historiser les changements et les resultats.
  - Gouvernance: ownership, revue, validation, partage interne.
- Atelier: creer 2 fiches prompt standardes pour un processus metier.

## Exercices (exemples)
1. Transformer un prompt vague en prompt structure
2. Creer un prompt pour extraire des donnees d'un texte
3. Obtenir un format JSON stable
4. Produire deux variantes et comparer les resultats

## Livrables
- Pack de prompts (10 a 20)
- Guide court de bonnes pratiques
- Checklist de qualite

## Evaluation
- Quizz court
- Atelier final avec feedback

## Ressources
- Cheatsheet de structure de prompt
- Templates reutilisables

## Contact
- Formation IA - Prompt engineering
