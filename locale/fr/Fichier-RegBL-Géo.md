Le fichier RegBL/Géo est un fichier base de données qui comprends quatre tables.
La table « Buildings » en est la table principale et représente la base pour les enrichissements. Il contient les adresses de tous les immeubles pertinents de Suisse et les variables de localisation correspondantes. Les adresses sont issues du Registre fédéral bâtiments et logements (RegBL). Les variables de localisation proviennent de sources publiques de données géolocalisées. L’OFS assure qu’aucune combinaison de variables n’apparaisse moins que trois fois dans la table « Buildings » (Facteur K). Pour les trois autres tables « CenterStreets », « CenterCommunities » et « AlternativeZipcodes », il s’agit de tables d’appui qui servent à lier les données mais pas à leur anonymisation.

Il est possible de télécharger la version actuelle du fichier RegBL/Géo à l'adresse: https://github.com/bfs-preis/impi/releases .

Définition des champs de la table « Buildings » :
<br/>

| Champs                   | Type        | Description                              | Nomenclature                                                                                                  |
| :--- | :--- | :--- | :--- |
| EGID			 | Number(,0)  | Identificateur fédéral de bâtiment      |
| Street                 | String(200) | Rue |
| StreetNumber           | String(10)  | Numéro de maison|
| ZipCode                | Number(4)   | NAP           |
| Community              | String(200) | Lieu           |
| DesignationOfBuilding  | String(200) | Désignation du bâtiment |
| Canton             	 |  Nomenclature | Canton                         | 1=Zurich;<br/> 2=Berne;<br/> 3=Lucerne;<br/> 4=Uri;<br/> 5=Schwyz;<br/> 6=Obwald;<br/> 7=Nidwald;<br/> 8=Glaris;<br/> 9=Zoug;<br/> 10=Fribourg;<br/> 11=Soleure;<br/> 12=Bâle-Ville;<br/> 13=Bâle-Campagne;<br/> 14=Schaffhouse;<br/> 15=Appenzell Rh.-Ext.;<br/> 16=Appenzell Rh.-Int.;<br/> 17=Saint-Gall;<br/> 18=Grisons;<br/> 19=Argovie;<br/> 20=Thurgovie;<br/> 21=Tessin;<br/> 22=Vaud;<br/> 23=Valais;<br/> 24=Neuchâtel;<br/> 25=Genève;<br/> 26=Jura |
| MajorStatisticalRegion | Nomenclature | Grande région               | 1=Région lémanique<br/> 2=Espace Mittelland<br/> 3=Suisse du Nord-Oues<br/> 4=Zürich<br/> 5=Suisse orientale<br/> 6=Suisse centrale<br/> 7=Ticino |
| CommunityType          | Nomenclature | Type de commune    | 1=Commune urbaine d'une grande agglomération<br/> 2=Commune urbaine d'une agglomération moyenne<br/> 3=Commune urbaine d'une petite ou hors agglomération<br/> 4=Commune périurbaine de forte densité<br/> 5=Commune périurbaine de moyenne densité<br/> 6=Commune périurbaine de faible densité<br/> 7=Commune d'un centre rural<br/> 8=Commune rurale en situation centrale<br/> 9=Commune rurale périphérique |
| SecondAppartement<br/>Quota | Boolean     | Proportion de résidences secondaires (au dessus 20%) |  |
| TaxBurden              | Nomenclature | Charge fiscale par commune (en % pour un ménage type) | 1=petite (0 jusqu'à 5.1%)<br/>  2=moyenne (plus que 5.1 jusqu'à 7.1%)<br/> 3=élevée (plus de 7.1)% |
| TravelTimeToCenters    | Nomenclature | Temps de trajet aux centres (moyenne standardisée) | 1=court<br/> 2=moyen<br/> 3=long |
| PublicTransportQuality | Nomenclature | Qualité de desserte par les transports publics | 1=Classe A<br/> 2=Classe B<br/> 3=Classe C<br/> 4=Classe D<br/> 5=Classe E |
| NoiseExposure | Nomenclature | Exposition au bruit (en décibels) | 1=0 jusqu'à 45db<br/>  2=plus que 45 jusqu'à 52db<br/> 3=plus que 52db |
| Slope          | Nomenclature | Déclivité du terrain | 1=0 jusqu'à 4 degrés<br/> 2=plus que 4 jusqu'à 9 degrés<br/> 3=plus que 9 degrés|
| Exposure       | Nomenclature | Exposition du terrain (selon les points cardinaux) | 1=nord, nord-ouest, est, nord-est<br/> 2=ouest, sud-ouest, sud, sud-est |
| LakeView       | Nomenclature | Surface visible des lacs (en hectares) | 1=0ha<br/> 2=plus que 0 jusqu'à 100ha<br/> 3=plus que 100ha |
| MountainView   | Nomenclature | Nombre de sommets visibles | 1=0 jusqu'à 4 sommets<br/> 2=5 jusqu'à 13 sommets<br/> 3=plus que 13 sommets |
| DistanceToLakes| Nomenclature | Distance jusqu'au lac le plus proche (en mètres) | 1=0 jusqu'à 100m<br/> 2=plus que 100m |
| DistanceToRivers| Nomenclature | Distance jusqu'au cours d'eau le plus proche (en mètres) | 1=0 jusqu'à 100m<br/> 2=plus que 100m |
| DistanceToHighVoltage<br/>PowerLines| Nomenclature | Distance jusqu'à la ligne à haute tension la plus proche (en mètres) | 1=0 jusqu'à 100m<br/> 2=plus que 100m |

<br/>
Définition des champs de la table « CenterStreets »:
<br/>
<br/>

| Champs                   | Type        | Description                              | Nomenclature                                                                                                  |
| :---- | :---- | :---- | :---- |
| Street                 | String(200) | Rue |
| ZipCode                | Number(4)   | NPA          |
| Community              | String(200) | Lieu           |
| EGID			 | Number(,0)  | Identificateur fédéral de bâtiment      |

<br/>
Définition des champs de la table « CenterCommunities »:
<br/>
<br/>

| Champs                   | Type        | Description                              | Nomenclature                                                                                                  |
| :---- | :---- | :---- | :---- |
| ZipCode                | Number(4)   | NPA           |
| Community              | String(200) | Lieu           |
| EGID			 | Number(,0)  | Identificateur fédéral de bâtiment     |

<br/>
Définition des champs de la table « AlternativeZipcodes »:
<br/>
<br/>

| Champs                   | Type        | Description                              | Nomenclature                                                                                                  |
| :---- | :---- | :---- | :---- |
| ZipCode original       | Number(4)   | NPA           |
| ZipCode alternativ     | Number(4)   | NPA          |






