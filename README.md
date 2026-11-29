# Carte des échanges 2027-28

Carte interactive des partenaires d'échange emlyon (session 1, 2027-28), avec un classement top 15 réordonnable.

- **31 écoles retenues** et notées dans mon comparatif (`Comparatif_echanges_2027-28_v2.xlsx`, 29/11/2026).
- **101 écoles écartées** (cours peu adaptés ou conditions), masquées par défaut.
- **51 écoles exclues pour la géographie** (Afrique, Amérique du Sud, Inde, Thaïlande), masquées par défaut. Liste reprise de la page « Our academic partnerships » d'emlyon, sans précision de programme.

## Fonctionnement

- Fond de carte : [OpenFreeMap](https://openfreemap.org) (© OpenMapTiles, © OpenStreetMap). Si les tuiles ne chargent pas, la page utilise un fond Natural Earth (`world.json`) et la police Noto Sans (`fonts.json`, licence OFL).
- Le classement est enregistré dans le navigateur. Pour le partager entre appareils, la page se relie à une base Firestore : l'onglet « Mon top 15 » crée un lien privé.
- Avec ce lien, il y a un **classement général** et une **proposition par personne**. Une modification va par défaut dans la proposition de la personne ; « Appliquer au général » la rend officielle, et l'ancien général reste restaurable.
