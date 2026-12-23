# Node directory · Répertoire des nœuds

[Network index / Index du réseau](https://github.com/Albagher/Faverton-3/wiki/Network) · [Schematic / Schéma](https://github.com/Albagher/Faverton-3/wiki/Schematic)

Find a node by ID or name. Arrows always run from supplier to recipient. Positions are illustrative 3D coordinates. Missing links mean the model has no corresponding record. No flow rates have been measured in this dataset.

Rechercher un identifiant ou un nom. Les flèches vont du fournisseur au destinataire. Les coordonnées 3D sont indicatives. Une liaison absente signifie que le graphe ne la renseigne pas. Aucun débit mesuré ne figure dans ces données.

## solar

**Solar panels / Panneaux solaires** · Planned / Prévu · XYZ `[-7, 1, -4]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| → Output / Sortie | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |

## wind

**Wind turbine / Éolienne** · Planned / Prévu · XYZ `[-9, 4.7, -8]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| → Output / Sortie | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |

## hydro

**Hydrokinetic turbine / Turbine hydrocinétique** · Planned / Prévu · XYZ `[-13.5993, 0.25, -5]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| → Output / Sortie | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |

## energy_hub

**Energy hub / Gestion énergétique** · Planned / Prévu · XYZ `[-5, 1.35, -0.65]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Solar panels / Panneaux solaires](https://github.com/Albagher/Faverton-3/wiki/Interfaces#solar) | Planned / Prévu |
| ← Input / Entrée | Electricity / Électricité | [Wind turbine / Éolienne](https://github.com/Albagher/Faverton-3/wiki/Interfaces#wind) | Planned / Prévu |
| ← Input / Entrée | Electricity / Électricité | [Hydrokinetic turbine / Turbine hydrocinétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#hydro) | Planned / Prévu |
| ← Input / Entrée | Electricity / Électricité | [Battery storage / Batteries](https://github.com/Albagher/Faverton-3/wiki/Interfaces#battery) | Conditional / Sous conditions |
| ← Input / Entrée | Electricity / Électricité | [Biogas generator / Générateur à biogaz](https://github.com/Albagher/Faverton-3/wiki/Interfaces#generator) | Conditional / Sous conditions |
| → Output / Sortie | Electricity / Électricité | [Hydroponics / Hydroponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#hydroponics) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Aquaponics / Aquaponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#aquaponics) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Orchard / Verger](https://github.com/Albagher/Faverton-3/wiki/Interfaces#orchard) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Saffron greenhouse / Serre safran](https://github.com/Albagher/Faverton-3/wiki/Interfaces#saffron) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Water treatment / Traitement des eaux](https://github.com/Albagher/Faverton-3/wiki/Interfaces#treatment) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Processing / Transformation](https://github.com/Albagher/Faverton-3/wiki/Interfaces#processing) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Packaging / Conditionnement](https://github.com/Albagher/Faverton-3/wiki/Interfaces#packaging) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Restaurant](https://github.com/Albagher/Faverton-3/wiki/Interfaces#restaurant) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Farm shop / Boutique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#shop) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Tiny houses](https://github.com/Albagher/Faverton-3/wiki/Interfaces#tiny) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Yurts / Yourtes](https://github.com/Albagher/Faverton-3/wiki/Interfaces#yurts) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Green coworking / Coworking vert](https://github.com/Albagher/Faverton-3/wiki/Interfaces#cowork) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Seminar hall / Salle de séminaire](https://github.com/Albagher/Faverton-3/wiki/Interfaces#seminar) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Farmer training / Formation agricole](https://github.com/Albagher/Faverton-3/wiki/Interfaces#training) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Artist residency / Résidence artistique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#artists) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Event space / Espace événementiel](https://github.com/Albagher/Faverton-3/wiki/Interfaces#events) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Family activities / Activités familiales](https://github.com/Albagher/Faverton-3/wiki/Interfaces#family) | Planned / Prévu |
| → Output / Sortie | Electricity / Électricité | [Battery storage / Batteries](https://github.com/Albagher/Faverton-3/wiki/Interfaces#battery) | Conditional / Sous conditions |
| → Output / Sortie | Electricity / Électricité | [Electricity grid / Réseau électrique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#grid) | Conditional / Sous conditions |
| → Output / Sortie | Electricity / Électricité | [EV charging / Recharge électrique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#ev) | Conditional / Sous conditions |
| → Output / Sortie | Knowledge / Connaissances | [Farmer training / Formation agricole](https://github.com/Albagher/Faverton-3/wiki/Interfaces#training) | Planned / Prévu |

## battery

**Battery storage / Batteries** · Conditional / Sous conditions · XYZ `[-4.1, 0.85, -0.65]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Conditional / Sous conditions |
| → Output / Sortie | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Conditional / Sous conditions |

## grid

**Electricity grid / Réseau électrique** · Conditional / Sous conditions · XYZ `[-16, 2, -10]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Conditional / Sous conditions |

## ev

**EV charging / Recharge électrique** · Conditional / Sous conditions · XYZ `[10.4, 1, -1.7]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Conditional / Sous conditions |

## generator

**Biogas generator / Générateur à biogaz** · Conditional / Sous conditions · XYZ `[-1.6, 0.7, -6.8]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Biogas / Biogaz | [Biogas distribution / Distribution biogaz](https://github.com/Albagher/Faverton-3/wiki/Interfaces#gas) | Conditional / Sous conditions |
| → Output / Sortie | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Conditional / Sous conditions |

## rain

**Rainwater collection / Collecte pluviale** · Planned / Prévu · XYZ `[6, 2.4, -5.7]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| → Output / Sortie | Water / Eau | [Water treatment / Traitement des eaux](https://github.com/Albagher/Faverton-3/wiki/Interfaces#treatment) | Conditional / Sous conditions |

## grey

**Greywater collection / Collecte eaux grises** · Planned / Prévu · XYZ `[4.6, 0.4, 3.3]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Wastewater / Eaux usées | [Restaurant](https://github.com/Albagher/Faverton-3/wiki/Interfaces#restaurant) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Tiny houses](https://github.com/Albagher/Faverton-3/wiki/Interfaces#tiny) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Yurts / Yourtes](https://github.com/Albagher/Faverton-3/wiki/Interfaces#yurts) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Green coworking / Coworking vert](https://github.com/Albagher/Faverton-3/wiki/Interfaces#cowork) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Seminar hall / Salle de séminaire](https://github.com/Albagher/Faverton-3/wiki/Interfaces#seminar) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Artist residency / Résidence artistique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#artists) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Event space / Espace événementiel](https://github.com/Albagher/Faverton-3/wiki/Interfaces#events) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Farmer training / Formation agricole](https://github.com/Albagher/Faverton-3/wiki/Interfaces#training) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Family activities / Activités familiales](https://github.com/Albagher/Faverton-3/wiki/Interfaces#family) | Planned / Prévu |
| → Output / Sortie | Water / Eau | [Water treatment / Traitement des eaux](https://github.com/Albagher/Faverton-3/wiki/Interfaces#treatment) | Conditional / Sous conditions |

## black

**Blackwater collection / Collecte eaux noires** · Planned / Prévu · XYZ `[7.8, 0.4, 3.3]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Wastewater / Eaux usées | [Restaurant](https://github.com/Albagher/Faverton-3/wiki/Interfaces#restaurant) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Tiny houses](https://github.com/Albagher/Faverton-3/wiki/Interfaces#tiny) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Yurts / Yourtes](https://github.com/Albagher/Faverton-3/wiki/Interfaces#yurts) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Green coworking / Coworking vert](https://github.com/Albagher/Faverton-3/wiki/Interfaces#cowork) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Seminar hall / Salle de séminaire](https://github.com/Albagher/Faverton-3/wiki/Interfaces#seminar) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Artist residency / Résidence artistique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#artists) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Event space / Espace événementiel](https://github.com/Albagher/Faverton-3/wiki/Interfaces#events) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Farmer training / Formation agricole](https://github.com/Albagher/Faverton-3/wiki/Interfaces#training) | Planned / Prévu |
| ← Input / Entrée | Wastewater / Eaux usées | [Family activities / Activités familiales](https://github.com/Albagher/Faverton-3/wiki/Interfaces#family) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Blackwater treatment / Assainissement](https://github.com/Albagher/Faverton-3/wiki/Interfaces#sanitation) | Conditional / Sous conditions |
| → Output / Sortie | Wastewater / Eaux usées | [HomeBiogas](https://github.com/Albagher/Faverton-3/wiki/Interfaces#homebiogas) | Conditional / Sous conditions |

## treatment

**Water treatment / Traitement des eaux** · Planned / Prévu · XYZ `[-7.4, 1, 0.6]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Water / Eau | [Rainwater collection / Collecte pluviale](https://github.com/Albagher/Faverton-3/wiki/Interfaces#rain) | Conditional / Sous conditions |
| ← Input / Entrée | Water / Eau | [Greywater collection / Collecte eaux grises](https://github.com/Albagher/Faverton-3/wiki/Interfaces#grey) | Conditional / Sous conditions |
| → Output / Sortie | Water / Eau | [Water storage / Stockage eau](https://github.com/Albagher/Faverton-3/wiki/Interfaces#storage) | Conditional / Sous conditions |
| → Output / Sortie | Knowledge / Connaissances | [Farmer training / Formation agricole](https://github.com/Albagher/Faverton-3/wiki/Interfaces#training) | Planned / Prévu |

## sanitation

**Blackwater treatment / Assainissement** · Conditional / Sous conditions · XYZ `[12, 0.8, 4]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Wastewater / Eaux usées | [Blackwater collection / Collecte eaux noires](https://github.com/Albagher/Faverton-3/wiki/Interfaces#black) | Conditional / Sous conditions |
| → Output / Sortie | Wastewater / Eaux usées | [Approved discharge / Rejet autorisé](https://github.com/Albagher/Faverton-3/wiki/Interfaces#discharge) | Conditional / Sous conditions |

## storage

**Water storage / Stockage eau** · Planned / Prévu · XYZ `[0, 1.1, 0]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Water / Eau | [Water treatment / Traitement des eaux](https://github.com/Albagher/Faverton-3/wiki/Interfaces#treatment) | Conditional / Sous conditions |
| ← Input / Entrée | Water / Eau | [External water supply / Eau externe](https://github.com/Albagher/Faverton-3/wiki/Interfaces#freshwater) | Planned / Prévu |
| → Output / Sortie | Water / Eau | [Hydroponics / Hydroponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#hydroponics) | Conditional / Sous conditions |
| → Output / Sortie | Water / Eau | [Aquaponics / Aquaponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#aquaponics) | Conditional / Sous conditions |
| → Output / Sortie | Water / Eau | [Orchard / Verger](https://github.com/Albagher/Faverton-3/wiki/Interfaces#orchard) | Conditional / Sous conditions |
| → Output / Sortie | Water / Eau | [Saffron greenhouse / Serre safran](https://github.com/Albagher/Faverton-3/wiki/Interfaces#saffron) | Conditional / Sous conditions |
| → Output / Sortie | Water / Eau | [Nutrient preparation / Préparation nutriments](https://github.com/Albagher/Faverton-3/wiki/Interfaces#nutrients) | Conditional / Sous conditions |

## freshwater

**External water supply / Eau externe** · Planned / Prévu · XYZ `[-16, 0.5, 2]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| → Output / Sortie | Water / Eau | [Water storage / Stockage eau](https://github.com/Albagher/Faverton-3/wiki/Interfaces#storage) | Planned / Prévu |

## discharge

**Approved discharge / Rejet autorisé** · Conditional / Sous conditions · XYZ `[15, 0.5, 5]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Wastewater / Eaux usées | [Blackwater treatment / Assainissement](https://github.com/Albagher/Faverton-3/wiki/Interfaces#sanitation) | Conditional / Sous conditions |

## waste

**Organic waste collection / Collecte déchets organiques** · Planned / Prévu · XYZ `[-3.7, 0.7, -2.35]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Organic waste / Déchets organiques | [Hydroponics / Hydroponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#hydroponics) | Planned / Prévu |
| ← Input / Entrée | Organic waste / Déchets organiques | [Aquaponics / Aquaponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#aquaponics) | Planned / Prévu |
| ← Input / Entrée | Organic waste / Déchets organiques | [Orchard / Verger](https://github.com/Albagher/Faverton-3/wiki/Interfaces#orchard) | Planned / Prévu |
| ← Input / Entrée | Organic waste / Déchets organiques | [Saffron greenhouse / Serre safran](https://github.com/Albagher/Faverton-3/wiki/Interfaces#saffron) | Planned / Prévu |
| ← Input / Entrée | Organic waste / Déchets organiques | [Processing / Transformation](https://github.com/Albagher/Faverton-3/wiki/Interfaces#processing) | Planned / Prévu |
| ← Input / Entrée | Organic waste / Déchets organiques | [Restaurant](https://github.com/Albagher/Faverton-3/wiki/Interfaces#restaurant) | Planned / Prévu |
| ← Input / Entrée | Organic waste / Déchets organiques | [Farm shop / Boutique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#shop) | Planned / Prévu |
| ← Input / Entrée | Organic waste / Déchets organiques | [Partner organic waste / Déchets partenaires](https://github.com/Albagher/Faverton-3/wiki/Interfaces#external_waste) | Planned / Prévu |
| → Output / Sortie | Organic waste / Déchets organiques | [HomeBiogas](https://github.com/Albagher/Faverton-3/wiki/Interfaces#homebiogas) | Conditional / Sous conditions |
| → Output / Sortie | Organic waste / Déchets organiques | [Composting / Compostage](https://github.com/Albagher/Faverton-3/wiki/Interfaces#compost) | Conditional / Sous conditions |

## homebiogas

**HomeBiogas** · Planned / Prévu · XYZ `[-2.7, 1.2, -4.8]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Wastewater / Eaux usées | [Blackwater collection / Collecte eaux noires](https://github.com/Albagher/Faverton-3/wiki/Interfaces#black) | Conditional / Sous conditions |
| ← Input / Entrée | Organic waste / Déchets organiques | [Organic waste collection / Collecte déchets organiques](https://github.com/Albagher/Faverton-3/wiki/Interfaces#waste) | Conditional / Sous conditions |
| → Output / Sortie | Biogas / Biogaz | [Biogas distribution / Distribution biogaz](https://github.com/Albagher/Faverton-3/wiki/Interfaces#gas) | Planned / Prévu |
| → Output / Sortie | Nutrients / Nutriments | [Digestate treatment / Traitement digestat](https://github.com/Albagher/Faverton-3/wiki/Interfaces#digestate) | Conditional / Sous conditions |
| → Output / Sortie | Knowledge / Connaissances | [Farmer training / Formation agricole](https://github.com/Albagher/Faverton-3/wiki/Interfaces#training) | Planned / Prévu |

## gas

**Biogas distribution / Distribution biogaz** · Planned / Prévu · XYZ `[-2, 0.9, -3.37]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Biogas / Biogaz | [HomeBiogas](https://github.com/Albagher/Faverton-3/wiki/Interfaces#homebiogas) | Planned / Prévu |
| → Output / Sortie | Biogas / Biogaz | [Restaurant](https://github.com/Albagher/Faverton-3/wiki/Interfaces#restaurant) | Planned / Prévu |
| → Output / Sortie | Biogas / Biogaz | [Biogas generator / Générateur à biogaz](https://github.com/Albagher/Faverton-3/wiki/Interfaces#generator) | Conditional / Sous conditions |

## digestate

**Digestate treatment / Traitement digestat** · Conditional / Sous conditions · XYZ `[-1.25, 0.7, -4.4]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Nutrients / Nutriments | [HomeBiogas](https://github.com/Albagher/Faverton-3/wiki/Interfaces#homebiogas) | Conditional / Sous conditions |
| → Output / Sortie | Nutrients / Nutriments | [Nutrient preparation / Préparation nutriments](https://github.com/Albagher/Faverton-3/wiki/Interfaces#nutrients) | Conditional / Sous conditions |

## nutrients

**Nutrient preparation / Préparation nutriments** · Planned / Prévu · XYZ `[2.6, 0.45, 1.6]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Water / Eau | [Water storage / Stockage eau](https://github.com/Albagher/Faverton-3/wiki/Interfaces#storage) | Conditional / Sous conditions |
| ← Input / Entrée | Nutrients / Nutriments | [Digestate treatment / Traitement digestat](https://github.com/Albagher/Faverton-3/wiki/Interfaces#digestate) | Conditional / Sous conditions |
| ← Input / Entrée | Nutrients / Nutriments | [External nutrients / Nutriments externes](https://github.com/Albagher/Faverton-3/wiki/Interfaces#external_nutrients) | Planned / Prévu |
| → Output / Sortie | Nutrients / Nutriments | [Hydroponics / Hydroponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#hydroponics) | Conditional / Sous conditions |
| → Output / Sortie | Nutrients / Nutriments | [Orchard / Verger](https://github.com/Albagher/Faverton-3/wiki/Interfaces#orchard) | Conditional / Sous conditions |
| → Output / Sortie | Nutrients / Nutriments | [Saffron greenhouse / Serre safran](https://github.com/Albagher/Faverton-3/wiki/Interfaces#saffron) | Conditional / Sous conditions |

## compost

**Composting / Compostage** · Planned / Prévu · XYZ `[-3.7, 0.8, 0]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Organic waste / Déchets organiques | [Organic waste collection / Collecte déchets organiques](https://github.com/Albagher/Faverton-3/wiki/Interfaces#waste) | Conditional / Sous conditions |
| → Output / Sortie | Nutrients / Nutriments | [Orchard / Verger](https://github.com/Albagher/Faverton-3/wiki/Interfaces#orchard) | Conditional / Sous conditions |
| → Output / Sortie | Nutrients / Nutriments | [Saffron greenhouse / Serre safran](https://github.com/Albagher/Faverton-3/wiki/Interfaces#saffron) | Conditional / Sous conditions |

## external_waste

**Partner organic waste / Déchets partenaires** · Planned / Prévu · XYZ `[-16, 0.6, -1]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| → Output / Sortie | Organic waste / Déchets organiques | [Organic waste collection / Collecte déchets organiques](https://github.com/Albagher/Faverton-3/wiki/Interfaces#waste) | Planned / Prévu |

## external_nutrients

**External nutrients / Nutriments externes** · Planned / Prévu · XYZ `[15, 0.5, 1]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| → Output / Sortie | Nutrients / Nutriments | [Nutrient preparation / Préparation nutriments](https://github.com/Albagher/Faverton-3/wiki/Interfaces#nutrients) | Planned / Prévu |

## hydroponics

**Hydroponics / Hydroponie** · Planned / Prévu · XYZ `[6, 1, -3]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Water / Eau | [Water storage / Stockage eau](https://github.com/Albagher/Faverton-3/wiki/Interfaces#storage) | Conditional / Sous conditions |
| ← Input / Entrée | Nutrients / Nutriments | [Nutrient preparation / Préparation nutriments](https://github.com/Albagher/Faverton-3/wiki/Interfaces#nutrients) | Conditional / Sous conditions |
| → Output / Sortie | Organic waste / Déchets organiques | [Organic waste collection / Collecte déchets organiques](https://github.com/Albagher/Faverton-3/wiki/Interfaces#waste) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Processing / Transformation](https://github.com/Albagher/Faverton-3/wiki/Interfaces#processing) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Restaurant](https://github.com/Albagher/Faverton-3/wiki/Interfaces#restaurant) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Farm shop / Boutique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#shop) | Planned / Prévu |
| → Output / Sortie | Knowledge / Connaissances | [Farmer training / Formation agricole](https://github.com/Albagher/Faverton-3/wiki/Interfaces#training) | Planned / Prévu |

## aquaponics

**Aquaponics / Aquaponie** · Concept / À l’étude · XYZ `[8.7, 0.7, -0.96]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Water / Eau | [Water storage / Stockage eau](https://github.com/Albagher/Faverton-3/wiki/Interfaces#storage) | Conditional / Sous conditions |
| ← Input / Entrée | Nutrients / Nutriments | [Fish feed / Aliments poissons](https://github.com/Albagher/Faverton-3/wiki/Interfaces#fish_feed) | Planned / Prévu |
| → Output / Sortie | Organic waste / Déchets organiques | [Organic waste collection / Collecte déchets organiques](https://github.com/Albagher/Faverton-3/wiki/Interfaces#waste) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Processing / Transformation](https://github.com/Albagher/Faverton-3/wiki/Interfaces#processing) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Restaurant](https://github.com/Albagher/Faverton-3/wiki/Interfaces#restaurant) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Farm shop / Boutique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#shop) | Planned / Prévu |
| → Output / Sortie | Knowledge / Connaissances | [Farmer training / Formation agricole](https://github.com/Albagher/Faverton-3/wiki/Interfaces#training) | Planned / Prévu |

## fish_feed

**Fish feed / Aliments poissons** · Planned / Prévu · XYZ `[10, 0.4, -0.4]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| → Output / Sortie | Nutrients / Nutriments | [Aquaponics / Aquaponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#aquaponics) | Planned / Prévu |

## orchard

**Orchard / Verger** · Planned / Prévu · XYZ `[12.9, 1.7, -5]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Water / Eau | [Water storage / Stockage eau](https://github.com/Albagher/Faverton-3/wiki/Interfaces#storage) | Conditional / Sous conditions |
| ← Input / Entrée | Nutrients / Nutriments | [Nutrient preparation / Préparation nutriments](https://github.com/Albagher/Faverton-3/wiki/Interfaces#nutrients) | Conditional / Sous conditions |
| ← Input / Entrée | Nutrients / Nutriments | [Composting / Compostage](https://github.com/Albagher/Faverton-3/wiki/Interfaces#compost) | Conditional / Sous conditions |
| → Output / Sortie | Organic waste / Déchets organiques | [Organic waste collection / Collecte déchets organiques](https://github.com/Albagher/Faverton-3/wiki/Interfaces#waste) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Processing / Transformation](https://github.com/Albagher/Faverton-3/wiki/Interfaces#processing) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Restaurant](https://github.com/Albagher/Faverton-3/wiki/Interfaces#restaurant) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Farm shop / Boutique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#shop) | Planned / Prévu |

## saffron

**Saffron greenhouse / Serre safran** · Concept / À l’étude · XYZ `[2, 1.3, -9.6]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Water / Eau | [Water storage / Stockage eau](https://github.com/Albagher/Faverton-3/wiki/Interfaces#storage) | Conditional / Sous conditions |
| ← Input / Entrée | Nutrients / Nutriments | [Nutrient preparation / Préparation nutriments](https://github.com/Albagher/Faverton-3/wiki/Interfaces#nutrients) | Conditional / Sous conditions |
| ← Input / Entrée | Nutrients / Nutriments | [Composting / Compostage](https://github.com/Albagher/Faverton-3/wiki/Interfaces#compost) | Conditional / Sous conditions |
| → Output / Sortie | Organic waste / Déchets organiques | [Organic waste collection / Collecte déchets organiques](https://github.com/Albagher/Faverton-3/wiki/Interfaces#waste) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Processing / Transformation](https://github.com/Albagher/Faverton-3/wiki/Interfaces#processing) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Restaurant](https://github.com/Albagher/Faverton-3/wiki/Interfaces#restaurant) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Farm shop / Boutique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#shop) | Planned / Prévu |

## microalgae

**Microalgae / Microalgues** · Concept / À l’étude · XYZ `[11, 0.85, -10]`

No recorded links. / Aucune liaison renseignée.

## processing

**Processing / Transformation** · Planned / Prévu · XYZ `[6.4, 1.5, -9.55]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Hydroponics / Hydroponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#hydroponics) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Aquaponics / Aquaponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#aquaponics) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Orchard / Verger](https://github.com/Albagher/Faverton-3/wiki/Interfaces#orchard) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Saffron greenhouse / Serre safran](https://github.com/Albagher/Faverton-3/wiki/Interfaces#saffron) | Planned / Prévu |
| → Output / Sortie | Organic waste / Déchets organiques | [Organic waste collection / Collecte déchets organiques](https://github.com/Albagher/Faverton-3/wiki/Interfaces#waste) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Packaging / Conditionnement](https://github.com/Albagher/Faverton-3/wiki/Interfaces#packaging) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Restaurant](https://github.com/Albagher/Faverton-3/wiki/Interfaces#restaurant) | Planned / Prévu |

## packaging

**Packaging / Conditionnement** · Planned / Prévu · XYZ `[8.25, 1.3, -9.55]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Processing / Transformation](https://github.com/Albagher/Faverton-3/wiki/Interfaces#processing) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Farm shop / Boutique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#shop) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Farmers market / Marché](https://github.com/Albagher/Faverton-3/wiki/Interfaces#market) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Online shop / Boutique en ligne](https://github.com/Albagher/Faverton-3/wiki/Interfaces#online) | Planned / Prévu |
| → Output / Sortie | Products / Produits | [Local distribution / Distribution locale](https://github.com/Albagher/Faverton-3/wiki/Interfaces#distribution) | Planned / Prévu |

## restaurant

**Restaurant** · Planned / Prévu · XYZ `[6, 1.5, 7.74]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Biogas / Biogaz | [Biogas distribution / Distribution biogaz](https://github.com/Albagher/Faverton-3/wiki/Interfaces#gas) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Hydroponics / Hydroponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#hydroponics) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Aquaponics / Aquaponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#aquaponics) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Orchard / Verger](https://github.com/Albagher/Faverton-3/wiki/Interfaces#orchard) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Saffron greenhouse / Serre safran](https://github.com/Albagher/Faverton-3/wiki/Interfaces#saffron) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Processing / Transformation](https://github.com/Albagher/Faverton-3/wiki/Interfaces#processing) | Planned / Prévu |
| ← Input / Entrée | Visitors / Visiteurs | [Visitors / Visiteurs](https://github.com/Albagher/Faverton-3/wiki/Interfaces#visitors) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Greywater collection / Collecte eaux grises](https://github.com/Albagher/Faverton-3/wiki/Interfaces#grey) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Blackwater collection / Collecte eaux noires](https://github.com/Albagher/Faverton-3/wiki/Interfaces#black) | Planned / Prévu |
| → Output / Sortie | Organic waste / Déchets organiques | [Organic waste collection / Collecte déchets organiques](https://github.com/Albagher/Faverton-3/wiki/Interfaces#waste) | Planned / Prévu |
| → Output / Sortie | Services | [World culture festival / Festival des cultures du monde](https://github.com/Albagher/Faverton-3/wiki/Interfaces#festival) | Planned / Prévu |

## shop

**Farm shop / Boutique** · Planned / Prévu · XYZ `[3.98, 0.85, 6.7]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Hydroponics / Hydroponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#hydroponics) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Aquaponics / Aquaponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#aquaponics) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Orchard / Verger](https://github.com/Albagher/Faverton-3/wiki/Interfaces#orchard) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Saffron greenhouse / Serre safran](https://github.com/Albagher/Faverton-3/wiki/Interfaces#saffron) | Planned / Prévu |
| ← Input / Entrée | Products / Produits | [Packaging / Conditionnement](https://github.com/Albagher/Faverton-3/wiki/Interfaces#packaging) | Planned / Prévu |
| ← Input / Entrée | Visitors / Visiteurs | [Visitors / Visiteurs](https://github.com/Albagher/Faverton-3/wiki/Interfaces#visitors) | Planned / Prévu |
| → Output / Sortie | Organic waste / Déchets organiques | [Organic waste collection / Collecte déchets organiques](https://github.com/Albagher/Faverton-3/wiki/Interfaces#waste) | Planned / Prévu |
| → Output / Sortie | Services | [World culture festival / Festival des cultures du monde](https://github.com/Albagher/Faverton-3/wiki/Interfaces#festival) | Planned / Prévu |

## market

**Farmers market / Marché** · Planned / Prévu · XYZ `[3.6, 1.5, 0]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Products / Produits | [Packaging / Conditionnement](https://github.com/Albagher/Faverton-3/wiki/Interfaces#packaging) | Planned / Prévu |

## online

**Online shop / Boutique en ligne** · Planned / Prévu · XYZ `[15, 1, -9]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Products / Produits | [Packaging / Conditionnement](https://github.com/Albagher/Faverton-3/wiki/Interfaces#packaging) | Planned / Prévu |

## distribution

**Local distribution / Distribution locale** · Planned / Prévu · XYZ `[15, 1, -5]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Products / Produits | [Packaging / Conditionnement](https://github.com/Albagher/Faverton-3/wiki/Interfaces#packaging) | Planned / Prévu |

## tiny

**Tiny houses** · Planned / Prévu · XYZ `[10, 1.4, 4]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Visitors / Visiteurs | [Visitors / Visiteurs](https://github.com/Albagher/Faverton-3/wiki/Interfaces#visitors) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Greywater collection / Collecte eaux grises](https://github.com/Albagher/Faverton-3/wiki/Interfaces#grey) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Blackwater collection / Collecte eaux noires](https://github.com/Albagher/Faverton-3/wiki/Interfaces#black) | Planned / Prévu |
| → Output / Sortie | Services | [World culture festival / Festival des cultures du monde](https://github.com/Albagher/Faverton-3/wiki/Interfaces#festival) | Planned / Prévu |

## yurts

**Yurts / Yourtes** · Planned / Prévu · XYZ `[9.1, 1.7, 7]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Visitors / Visiteurs | [Visitors / Visiteurs](https://github.com/Albagher/Faverton-3/wiki/Interfaces#visitors) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Greywater collection / Collecte eaux grises](https://github.com/Albagher/Faverton-3/wiki/Interfaces#grey) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Blackwater collection / Collecte eaux noires](https://github.com/Albagher/Faverton-3/wiki/Interfaces#black) | Planned / Prévu |
| → Output / Sortie | Services | [World culture festival / Festival des cultures du monde](https://github.com/Albagher/Faverton-3/wiki/Interfaces#festival) | Planned / Prévu |

## cowork

**Green coworking / Coworking vert** · Planned / Prévu · XYZ `[7.9, 0.95, 6.76]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Visitors / Visiteurs | [Visitors / Visiteurs](https://github.com/Albagher/Faverton-3/wiki/Interfaces#visitors) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Greywater collection / Collecte eaux grises](https://github.com/Albagher/Faverton-3/wiki/Interfaces#grey) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Blackwater collection / Collecte eaux noires](https://github.com/Albagher/Faverton-3/wiki/Interfaces#black) | Planned / Prévu |

## seminar

**Seminar hall / Salle de séminaire** · Planned / Prévu · XYZ `[-7.45, 1.45, 5]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Knowledge / Connaissances | [Farmer training / Formation agricole](https://github.com/Albagher/Faverton-3/wiki/Interfaces#training) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Greywater collection / Collecte eaux grises](https://github.com/Albagher/Faverton-3/wiki/Interfaces#grey) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Blackwater collection / Collecte eaux noires](https://github.com/Albagher/Faverton-3/wiki/Interfaces#black) | Planned / Prévu |

## training

**Farmer training / Formation agricole** · Planned / Prévu · XYZ `[-5.3, 1.4, 5]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Knowledge / Connaissances | [Hydroponics / Hydroponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#hydroponics) | Planned / Prévu |
| ← Input / Entrée | Knowledge / Connaissances | [Aquaponics / Aquaponie](https://github.com/Albagher/Faverton-3/wiki/Interfaces#aquaponics) | Planned / Prévu |
| ← Input / Entrée | Knowledge / Connaissances | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Knowledge / Connaissances | [HomeBiogas](https://github.com/Albagher/Faverton-3/wiki/Interfaces#homebiogas) | Planned / Prévu |
| ← Input / Entrée | Knowledge / Connaissances | [Water treatment / Traitement des eaux](https://github.com/Albagher/Faverton-3/wiki/Interfaces#treatment) | Planned / Prévu |
| ← Input / Entrée | Visitors / Visiteurs | [Visitors / Visiteurs](https://github.com/Albagher/Faverton-3/wiki/Interfaces#visitors) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Greywater collection / Collecte eaux grises](https://github.com/Albagher/Faverton-3/wiki/Interfaces#grey) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Blackwater collection / Collecte eaux noires](https://github.com/Albagher/Faverton-3/wiki/Interfaces#black) | Planned / Prévu |
| → Output / Sortie | Knowledge / Connaissances | [Seminar hall / Salle de séminaire](https://github.com/Albagher/Faverton-3/wiki/Interfaces#seminar) | Planned / Prévu |
| → Output / Sortie | Knowledge / Connaissances | [External farmers / Agriculteurs externes](https://github.com/Albagher/Faverton-3/wiki/Interfaces#farmers) | Planned / Prévu |
| → Output / Sortie | Knowledge / Connaissances | [Family activities / Activités familiales](https://github.com/Albagher/Faverton-3/wiki/Interfaces#family) | Planned / Prévu |

## artists

**Artist residency / Résidence artistique** · Planned / Prévu · XYZ `[-9.85, 1.2, 5.25]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Visitors / Visiteurs | [Visitors / Visiteurs](https://github.com/Albagher/Faverton-3/wiki/Interfaces#visitors) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Greywater collection / Collecte eaux grises](https://github.com/Albagher/Faverton-3/wiki/Interfaces#grey) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Blackwater collection / Collecte eaux noires](https://github.com/Albagher/Faverton-3/wiki/Interfaces#black) | Planned / Prévu |
| → Output / Sortie | Services | [World culture festival / Festival des cultures du monde](https://github.com/Albagher/Faverton-3/wiki/Interfaces#festival) | Planned / Prévu |

## events

**Event space / Espace événementiel** · Planned / Prévu · XYZ `[-6, 1, 10.95]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Greywater collection / Collecte eaux grises](https://github.com/Albagher/Faverton-3/wiki/Interfaces#grey) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Blackwater collection / Collecte eaux noires](https://github.com/Albagher/Faverton-3/wiki/Interfaces#black) | Planned / Prévu |
| → Output / Sortie | Services | [World culture festival / Festival des cultures du monde](https://github.com/Albagher/Faverton-3/wiki/Interfaces#festival) | Planned / Prévu |

## family

**Family activities / Activités familiales** · Planned / Prévu · XYZ `[8.05, 1.74, 10.7]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Electricity / Électricité | [Energy hub / Gestion énergétique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#energy_hub) | Planned / Prévu |
| ← Input / Entrée | Knowledge / Connaissances | [Farmer training / Formation agricole](https://github.com/Albagher/Faverton-3/wiki/Interfaces#training) | Planned / Prévu |
| ← Input / Entrée | Visitors / Visiteurs | [Visitors / Visiteurs](https://github.com/Albagher/Faverton-3/wiki/Interfaces#visitors) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Greywater collection / Collecte eaux grises](https://github.com/Albagher/Faverton-3/wiki/Interfaces#grey) | Planned / Prévu |
| → Output / Sortie | Wastewater / Eaux usées | [Blackwater collection / Collecte eaux noires](https://github.com/Albagher/Faverton-3/wiki/Interfaces#black) | Planned / Prévu |

## festival

**World culture festival / Festival des cultures du monde** · Planned / Prévu · XYZ `[-4.25, 0.6, 11.9]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Visitors / Visiteurs | [Visitors / Visiteurs](https://github.com/Albagher/Faverton-3/wiki/Interfaces#visitors) | Planned / Prévu |
| ← Input / Entrée | Services | [Tiny houses](https://github.com/Albagher/Faverton-3/wiki/Interfaces#tiny) | Planned / Prévu |
| ← Input / Entrée | Services | [Yurts / Yourtes](https://github.com/Albagher/Faverton-3/wiki/Interfaces#yurts) | Planned / Prévu |
| ← Input / Entrée | Services | [Restaurant](https://github.com/Albagher/Faverton-3/wiki/Interfaces#restaurant) | Planned / Prévu |
| ← Input / Entrée | Services | [Artist residency / Résidence artistique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#artists) | Planned / Prévu |
| ← Input / Entrée | Services | [Event space / Espace événementiel](https://github.com/Albagher/Faverton-3/wiki/Interfaces#events) | Planned / Prévu |
| ← Input / Entrée | Services | [Farm shop / Boutique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#shop) | Planned / Prévu |

## visitors

**Visitors / Visiteurs** · Planned / Prévu · XYZ `[0, 1, 13]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| → Output / Sortie | Visitors / Visiteurs | [Tiny houses](https://github.com/Albagher/Faverton-3/wiki/Interfaces#tiny) | Planned / Prévu |
| → Output / Sortie | Visitors / Visiteurs | [Yurts / Yourtes](https://github.com/Albagher/Faverton-3/wiki/Interfaces#yurts) | Planned / Prévu |
| → Output / Sortie | Visitors / Visiteurs | [Green coworking / Coworking vert](https://github.com/Albagher/Faverton-3/wiki/Interfaces#cowork) | Planned / Prévu |
| → Output / Sortie | Visitors / Visiteurs | [Farmer training / Formation agricole](https://github.com/Albagher/Faverton-3/wiki/Interfaces#training) | Planned / Prévu |
| → Output / Sortie | Visitors / Visiteurs | [Artist residency / Résidence artistique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#artists) | Planned / Prévu |
| → Output / Sortie | Visitors / Visiteurs | [World culture festival / Festival des cultures du monde](https://github.com/Albagher/Faverton-3/wiki/Interfaces#festival) | Planned / Prévu |
| → Output / Sortie | Visitors / Visiteurs | [Restaurant](https://github.com/Albagher/Faverton-3/wiki/Interfaces#restaurant) | Planned / Prévu |
| → Output / Sortie | Visitors / Visiteurs | [Farm shop / Boutique](https://github.com/Albagher/Faverton-3/wiki/Interfaces#shop) | Planned / Prévu |
| → Output / Sortie | Visitors / Visiteurs | [Family activities / Activités familiales](https://github.com/Albagher/Faverton-3/wiki/Interfaces#family) | Planned / Prévu |

## farmers

**External farmers / Agriculteurs externes** · Planned / Prévu · XYZ `[-10, 1, 12]`

| Direction | Resource / Ressource | Other node / Autre nœud | Status / Statut |
|---|---|---|---|
| ← Input / Entrée | Knowledge / Connaissances | [Farmer training / Formation agricole](https://github.com/Albagher/Faverton-3/wiki/Interfaces#training) | Planned / Prévu |
