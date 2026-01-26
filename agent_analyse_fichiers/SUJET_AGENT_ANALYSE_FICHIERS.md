# Exercice : Creer un Agent d'Analyse de Documents

## Contexte

**Duree estimee : 1h30**

Vous travaillez dans une equipe e-commerce qui recoit quotidiennement des documents de fournisseurs : fiches produits, bons de commande, rapports qualite. Aujourd'hui, ces documents sont traites manuellement, ce qui prend beaucoup de temps.

**Votre mission** : Creer un agent IA capable de lire ces documents et d'en extraire automatiquement les informations importantes.

---

## Documents fournis

Dans le dossier `documents_entree/`, vous trouverez :

| Document | Type | Contenu |
|----------|------|---------|
| `fiche_produit_pull_cachemire.pdf` | PDF | Fiche technique d'un produit textile |
| `fiche_produit_canape.pdf` | PDF | Fiche technique d'un meuble |
| `fiche_produit_linge_lit.pdf` | PDF | Fiche technique linge de maison |
| `bon_commande_janvier.pdf` | PDF | Bon de commande fournisseur |
| `rapport_retours_semaine.docx` | Word | Synthese des retours clients |
| `reclamation_client_exemple.docx` | Word | Exemple de reclamation a traiter |

---

## Travail demande

### Partie 1 : Extraction de fiches produits (40%)

Creez un prompt pour que l'agent extraie de chaque fiche produit :

- **Reference produit** (code SKU)
- **Nom du produit**
- **Categorie** (vetement, meuble, linge de maison)
- **Composition / Materiaux**
- **Dimensions ou tailles disponibles**
- **Prix d'achat et prix de vente**
- **Fournisseur et pays d'origine**
- **Certifications** (Oeko-Tex, REACH, etc.)

**Format de sortie attendu** : Un tableau recapitulatif simple

```
Tu es un assistant specialise dans l'analyse de fiches produits e-commerce.

Je vais te fournir une fiche produit au format PDF. Analyse-la et extrais les informations suivantes :

1. **Reference produit (SKU)** : le code unique du produit
2. **Nom du produit** : le libelle commercial complet
3. **Categorie** : Vetement, Meuble, ou Linge de maison
4. **Composition/Materiaux** : les matieres utilisees avec leurs pourcentages
5. **Dimensions/Tailles** : les dimensions ou tailles disponibles
6. **Prix d'achat HT** : le prix auquel on achete au fournisseur
7. **Prix de vente TTC** : le prix de vente au client final
8. **Fournisseur** : nom et pays du fournisseur
9. **Pays d'origine** : lieu de fabrication
10. **Certifications** : labels et normes (Oeko-Tex, REACH, FSC, etc.)

Presente les resultats dans un tableau a deux colonnes (Champ | Valeur).
Si une information est absente du document, indique "Non specifie".
Je veux récupérer le résultat en fichier excel.
```


---

### Partie 2 : Analyse du bon de commande (30%)

Creez un prompt pour que l'agent :

1. **Liste tous les produits commandes** avec quantites et prix
2. **Calcule le montant total** de la commande
3. **Identifie les informations de livraison** (date, adresse)
4. **Detecte les eventuelles anomalies** (prix inhabituels, quantites elevees)

```
Tu es un assistant specialise dans l'analyse de bons de commande fournisseurs.

Analyse le bon de commande PDF fourni et produis un rapport structure :

## 1. Liste des produits commandes
Pour chaque ligne, indique :
- Reference
- Designation
- Coloris
- Quantite
- Prix unitaire HT
- Total ligne HT

## 2. Recapitulatif financier
- Total HT avant remise
- Remise appliquee (montant et pourcentage)
- Total HT apres remise
- TVA
- Total TTC

## 3. Informations de livraison
- Fournisseur (nom et adresse)
- Adresse de livraison
- Date de livraison souhaitee
- Mode de transport
- Incoterm

## 4. Alertes et anomalies
Signale si tu detectes :
- Des quantites inhabituellement elevees (>200 unites)
- Des montants importants (>5000 EUR par ligne)
- Des delais de livraison courts (<15 jours)
- Toute autre anomalie
```


---

### Partie 3 : Traitement des retours et reclamations (30%)

Creez un prompt pour que l'agent :

1. **Resume le rapport de retours** en 5 points cles
2. **Identifie les produits les plus retournes**
3. **Categorise la reclamation client** (taille, qualite, livraison, autre)
4. **Propose une reponse type** adaptee au probleme

```
Tu es un analyste e-commerce specialise dans les retours clients.

Analyse le rapport de retours hebdomadaire et produis une synthese structuree :

## 1. Resume en 5 points cles
Presente les 5 informations les plus importantes a retenir de cette semaine.

## 2. Top 5 des produits les plus retournes
Pour chaque produit, indique :
- Reference et nom
- Nombre de retours
- Motif principal
- Impact financier estime

## 3. Analyse par motif de retour
Repartition des retours par motif avec pourcentages.

## 4. Recommandations
Propose 3 actions concretes pour reduire les retours.
```

---

## Exemple de prompt a adapter

```
Tu es un assistant specialise dans l'analyse de documents e-commerce.

Je vais te fournir un document [TYPE DE DOCUMENT].

Ta mission :
1. Lis attentivement le document
2. Extrais les informations suivantes : [LISTE]
3. Presente les resultats sous forme de [FORMAT]

Si une information est absente, indique "Non specifie".
Si une information est illisible, indique "Illisible".
```

---

## Conseils pratiques

1. **Commencez simple** : testez votre prompt sur un seul document avant de passer aux autres

2. **Soyez precis** : plus votre demande est claire, meilleur sera le resultat

3. **Iterez** : si le resultat n'est pas satisfaisant, modifiez votre prompt et reessayez

4. **Pensez a l'usage** : les informations extraites doivent etre utiles pour votre equipe


