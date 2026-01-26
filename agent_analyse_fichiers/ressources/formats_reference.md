# Documentation des Formats de Fichiers

## 1. Fichier Commandes (JSON)

### Chemin
`donnees_entree/commandes_journalieres.json`

### Structure
```json
{
  "date_export": "YYYY-MM-DD",
  "periode": {
    "debut": "ISO8601",
    "fin": "ISO8601"
  },
  "commandes": [
    {
      "id": "CMD-YYYY-XXXX",
      "date": "ISO8601",
      "client_id": "CLT-XXXXX",
      "statut": "livree|en_preparation|en_livraison|retournee|annulee",
      "montant_ht": float,
      "montant_ttc": float,
      "nb_articles": int,
      "mode_livraison": "standard|express|point_relais",
      "articles": [
        {
          "sku": "CODE-PRODUIT",
          "qte": int,
          "prix_unit": float
        }
      ]
    }
  ],
  "resume": {
    "total_commandes": int,
    "commandes_livrees": int,
    "commandes_en_cours": int,
    "commandes_retournees": int,
    "commandes_annulees": int
  }
}
```

### Statuts possibles
| Statut | Description |
|--------|-------------|
| `livree` | Commande livree au client |
| `en_preparation` | Commande en cours de preparation |
| `en_livraison` | Commande expediee, en transit |
| `retournee` | Commande retournee par le client |
| `annulee` | Commande annulee avant expedition |

### Modes de livraison
| Mode | Description | Delai moyen |
|------|-------------|-------------|
| `standard` | Livraison a domicile | 3-5 jours |
| `express` | Livraison express | 24-48h |
| `point_relais` | Retrait en point relais | 3-5 jours |

---

## 2. Catalogue Produits (CSV)

### Chemin
`donnees_entree/catalogue_produits.csv`

### Format
- Encodage: UTF-8
- Separateur: `;` (point-virgule)
- Premiere ligne: En-tetes

### Colonnes
| Colonne | Type | Description |
|---------|------|-------------|
| `sku` | string | Code unique produit (Stock Keeping Unit) |
| `nom_produit` | string | Libelle commercial |
| `categorie` | string | Categorie principale (Femme, Homme, Maison, etc.) |
| `sous_categorie` | string | Sous-categorie (Robes, Pulls, Canapes, etc.) |
| `prix_achat` | float | Prix d'achat HT |
| `prix_vente` | float | Prix de vente TTC |
| `stock_actuel` | int | Quantite en stock |
| `seuil_alerte` | int | Seuil de reapprovisionnement |
| `fournisseur` | string | Nom du fournisseur |
| `pays_origine` | string | Pays de fabrication |
| `date_creation` | date | Date d'ajout au catalogue (YYYY-MM-DD) |
| `actif` | boolean | Produit actif (true/false) |

### Exemple
```csv
sku;nom_produit;categorie;sous_categorie;prix_achat;prix_vente;stock_actuel;seuil_alerte;fournisseur;pays_origine;date_creation;actif
ROBE-FLEUR-M-BLU;Robe fleurie midi;Femme;Robes;22.50;49.95;145;30;TextilEurope;Portugal;2023-09-15;true
```

### Convention de nommage SKU
Format: `TYPE-STYLE-TAILLE-COULEUR`

Exemples:
- `ROBE-FLEUR-M-BLU` = Robe fleurie, taille M, bleue
- `PULL-CASH-S-GRI` = Pull cachemire, taille S, gris
- `CANAP-CONV-3P-GRI` = Canape convertible, 3 places, gris

---

## 3. Retours Clients (LOG)

### Chemin
`donnees_entree/retours_clients.log`

### Format
- Encodage: UTF-8
- Separateur: ` | ` (pipe avec espaces)
- Une ligne par retour

### Structure de ligne
```
DATE_HEURE | ID_RETOUR | ID_COMMANDE | SKU | MOTIF | COMMENTAIRE | RESOLUTION | MONTANT
```

### Champs
| Position | Champ | Type | Description |
|----------|-------|------|-------------|
| 1 | `DATE_HEURE` | datetime | Format `YYYY-MM-DD HH:MM:SS` |
| 2 | `ID_RETOUR` | string | Format `RET-YYYY-XXXX` |
| 3 | `ID_COMMANDE` | string | Format `CMD-YYYY-XXXX` |
| 4 | `SKU` | string | Code produit retourne |
| 5 | `MOTIF` | enum | Code motif de retour |
| 6 | `COMMENTAIRE` | string | Commentaire client (entre guillemets) |
| 7 | `RESOLUTION` | enum | Type de resolution |
| 8 | `MONTANT` | float | Montant rembourse/echange |

### Motifs de retour
| Code | Libelle |
|------|---------|
| `TAILLE_INCORRECTE` | Le produit ne correspond pas a la taille attendue |
| `QUALITE_DECEVANTE` | La qualite ne correspond pas aux attentes |
| `COULEUR_DIFFERENTE` | La couleur differe des photos |
| `DEFAUT_FABRICATION` | Defaut constate sur le produit |
| `LIVRAISON_ENDOMMAGEE` | Produit endommage pendant le transport |

### Resolutions
| Code | Description |
|------|-------------|
| `REMBOURSE` | Client rembourse |
| `ECHANGE` | Produit echange |
| `SAV` | Prise en charge par le SAV |

### Exemple
```
2024-01-10 08:23:45 | RET-2024-0001 | CMD-2024-0012 | BLAZE-LAIN-M-MAR | TAILLE_INCORRECTE | "Taille trop grande" | REMBOURSE | 99.90
```

---

## 4. Fichier Configuration (YAML)

### Chemin
`donnees_entree/config.yaml`

### Sections principales
- `agent` : Identification de l'agent
- `input` : Sources de donnees
- `output` : Configuration des sorties
- `analysis` : Parametres d'analyse
- `categories` : Arborescence des categories
- `motifs_retour` : Codes et criticites des retours
- `reports` : Options de formatage des rapports

---

## 5. Calculs et Formules

### Taux de retour produit
```
taux_retour = (nb_retours_produit / nb_ventes_produit) * 100
```

### Panier moyen
```
panier_moyen = somme_montants_ttc / nb_commandes_livrees
```

### Marge brute produit
```
marge_brute = ((prix_vente - prix_achat) / prix_vente) * 100
```

### Score de performance produit
```
score = (nb_ventes * prix_vente) - (nb_retours * cout_retour)
```
Avec `cout_retour` = prix_vente + frais_logistique (estime a 10 EUR)

### Detection anomalie stock
```
alerte_stock = stock_actuel < seuil_alerte
rupture_imminente = stock_actuel < 5
```

---

## 6. Codes Erreur Parsing

| Code | Description | Action |
|------|-------------|--------|
| `E001` | Fichier introuvable | Verifier le chemin |
| `E002` | Format JSON invalide | Verifier la syntaxe |
| `E003` | Colonne CSV manquante | Verifier les en-tetes |
| `E004` | Format de date invalide | Utiliser ISO8601 |
| `E005` | Valeur numerique attendue | Verifier le type |
| `E006` | SKU inconnu | Verifier le catalogue |
| `E007` | Motif retour non reconnu | Verifier la liste |
