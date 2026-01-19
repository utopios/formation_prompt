1. prompt 1
ROLE : Tu es un expert Excel 2019.

CONTEXTE : Table commandes.
Colonnes : A=Date, B=Client, C=Produit, D=Quantite, E=Prix unitaire HT.
Donnees a partir de la ligne 2.

CONSIGNE : Donne la formule pour calculer le CA HT en H2,
extensible sur toutes les lignes, avec gestion d’erreur.

FORMAT : Formule Excel + 1 ligne d’explication.

2. prompt 2
ROLE : Tu es un analyste Excel 2019.

CONTEXTE : CA HT calcule en colonne F. La liste des clients est en B2:B50.
Je veux une table de synthese client.

CONSIGNE : Donne les formules pour :
- Total CA par client (colonne I)
- Nombre de commandes (colonne J)
- Panier moyen (colonne K)

FORMAT : Formules pour I2, J2, K2, a recopier vers le bas.

3. Prompt 3
ROLE : Tu es un expert Excel.

CONTEXTE : Table commandes en A:F. CA HT en H.
Les anomalies sont : quantite <= 0, prix <= 0,
ou CA dans le top 5% (H:H1000).

CONSIGNE : Propose
1) une formule en L2 qui marque "ANOMALIE" ou "OK"
2) les regles de mise en forme conditionnelle pour surligner les lignes anormales

FORMAT : Formule L2 + regles avec formules.

