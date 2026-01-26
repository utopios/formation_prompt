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

---

### Partie 2 : Analyse du bon de commande (30%)

Creez un prompt pour que l'agent :

1. **Liste tous les produits commandes** avec quantites et prix
2. **Calcule le montant total** de la commande
3. **Identifie les informations de livraison** (date, adresse)
4. **Detecte les eventuelles anomalies** (prix inhabituels, quantites elevees)

---

### Partie 3 : Traitement des retours et reclamations (30%)

Creez un prompt pour que l'agent :

1. **Resume le rapport de retours** en 5 points cles
2. **Identifie les produits les plus retournes**
3. **Categorise la reclamation client** (taille, qualite, livraison, autre)
4. **Propose une reponse type** adaptee au probleme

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


