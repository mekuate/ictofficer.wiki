L'équipe de démarrage (startup team) a commencé à implanter NRC Cameroun avec de simples Modem Nexttel que le département Finance rechargeait après chaque usage à la demande. A Yaoundé, nous avions commencé avec 25 staffs soit environ 15 mini modem à recharge basé sur les data plan. A Maroua, le choix un peu plus judicieux de la startup team pour un routeur/modem wifi 4G de grande portée pouvant connecté plus de 35 utilisateurs au même moment. C’est le même choix dans le bureau de Kousseri.  03 bureaux distincts (Yaoundé, Maroua, Kousseri), avec des difficultés de connectivité et des besoins très élevés.
### Inconvénients de l’existant 
* Difficulté d’administrer les cartes de recharge par la finance 
* Usage non contrôle des data par le staff (téléchargement intensif, mise à jour système et logiciel…) 

### Avantages de l’existant 
* La technologie 4G c’est rapide  
* Le cout des data plan reste abordable même pour une moyenne structure comparé au choix d’une connexion internet l’illimité 

###  Actions entreprises et palliatives 
* Bloquer les sites réseaux sociaux et de téléchargement sur chaque modem. 
* Configurer chaque ordinateur en limitant sa consommation des data via les connexions limitées. 

Bien que ces actions ont permis de sauver quelques Giga octets, elle restait difficile à gérer et en présence de plusieurs utilisateurs, la consommation des data devenait très élevée. Il devenait urgent de mettre en place une solution viable, plus professionnelle et à long terme. 

## La solution à long terme: Une connexion internet illimitée dans tous les bureaux

Pour une connexion internet répondant aux activités de l’ONG et ces différents services, il fallait se pencher sur des solutions beaucoup plus sophistiquées, payable en mensualité, sans recharge et sans interruption: bref, un service internet illimitée.  

Pour un débit de combien, cette solution répondrait-elle aux besoins? 
![parameter](https://evrl2q.db.files.1drv.com/y4mtvBR5qft36Gn7dzug6cmk8wB1rerxFMF1T3zShkvjMNSV22r4lIzOLoW0inncjoqbAvW6OKHom0WMJzd4KjsGVaF9KqRSBOQlbspqoqDcI3OHMAIMC8Pw0RscNMqCj61TW1OsDAMMnOEZFcZAOOYF58517Zk6yGpz48G4Pb-mBKlMCGxh2WKTO38OEclyGAmNrbSvZgV022E0Bpuz2gLyw?width=774&height=105&cropmode=none)

Le schéma ci-dessus aide à répondre à la question. Et suivant le coût d'internet dans la localité un débit de 500Mbps/staff assure une grande productivité du staff. Mais au vu du coût très élevée de la connexion internet au Cameroun, le pallier OK en jaune serait tout aussi satisfait pour les collègues.

# Le bureau de Yaounde
Avec cette option, nous avons trouvé à Yaoundé, une entreprise qui fournit la fibre optique et près de 2Mbit/2Mbit (upload/download) avec un prix concurrentisel, Créolink Communications.
Le choix de créolink Communications s’est fondé sur les critères suivants :
* Sa couverture géographique. Il couvrait parfaitement notre zone
* Son support et assistance technique
* Sa technologie de fibre optique 
* Sa stabilité de réseau en comparaison aux autres fournisseurs locaux tel que MTN, Orange, Nexttel
* * Et son prix 300 000 fcfa de redevance mensuel  pour un 2Mbits/2Mbits de bande passante.

Le service de créolink fourni la fibre optique en mode FTTB(Fiber to the building), ce qui signifie que Creolink Communication installe la fibre optique au pied de la porte de l'organisation et c'est à l'organisation d'assurer son installation dans tous ses bureaux avec un câble coaxial.  ce qui es en fait une installation hybride (Fibre Optique / Cable Coaxial).

## Le réseau Hybride : Cisco Meraki + Fibre Optique
Cisco Meraki est un ensemble d’équipement réseau utilisé pour étendre la connexion, réguler la bande passante, assurer la sécurité des données entrantes et sortantes.  Chaque équipement Cisco Meraki pour une installation dans un bureau comporte: 

1. des points d'accès WIFI MR18 et MR33
![](https://evqatg.db.files.1drv.com/y4mno7wclXYlyVQt0o-hYozFEeS1BZsXlsmMVSrax8uNrCblRf6rzNp9-ySFlKD1xLTT0NZZ-ZcVGf_Ib18u2Aotwt2bpbx1b7oLUFTQIOq0ACVf_W0eWEf7r86SyIBUVy9ocEnq5DWw4tNX9Xy7e5NLSpMB7dv5Vr8SITKUkpN496cy3Y_Dxcrd1iVBBpdwPJJFqPT0ECUkHIcHSrd5cbXdg?width=400&height=229&cropmode=none)

2. Le Switch MX220
![parefeu](https://evpkzq.db.files.1drv.com/y4mQlYKspawNGdRnE_xyD2V6RwL5oumR1v_8wNj4u4c22oEgLsMeKkYY3kquwLNZUZ3s1Go5E9pdHR3pi8j3Wn-7Zj3jjFl4yJfMt27dRHSqfYn5xPmKSFLJQERqQW7kTwniWdDJKP6fYrutoV0TUAH_e0TQLFlFCttMLVBPFowT50Xh259zDOgA_Y1kOFgR4n7p-IZf6JMnheNrX9z7Q3sXQ?width=968&height=152&cropmode=none)
3.  Le parefeu
![](https://evqhlq.db.files.1drv.com/y4mThcroCy_R1zvlEkuDUbPP8fk5-vcifI7CP61GkBtaOfrtZfSydBkzlrJHCd-xsMrSkaeI2-jd-CpoxBNXnyLEBAZDJFutBdTfSozPbMHgHq7ov6paqwTmPhU-eh3O1VH3p8Vv6EzGmQ_9SEfwLc2Qjpuz4DoZd06LoPj05g1GWU9v5kR5_HjcwMWrty7pJloPeryWKhULEuRl20cKO5o9g?width=1588&height=694&cropmode=none)

La particularité de Meraki est sa facilité de déploiement et la gestion du réseau via le cloud. Par conséquent la maintenance du réseau se fait de partout et n'importe quand via une simple connexion internet.

L’emplacement des points d’accès dépends fortement de l’architecture du bureaux et son découpage pour assurer une bonne couverture wifi dans chaque bureau. Le schéma suivant que j’ai mis en œuvre m’a permis de m’assurer de cette portabilité.

## Architecture Réseau Bureau de Yaoundé
![aechitecture](https://evrsia.db.files.1drv.com/y4me13zuCd6sH2jPTwcR2PQmFIkzNzVJae2gtTSZrOj_tXQ-MTciCT_5M5cEbLbOTZrxOSavnfOjKKw8SQeFf1HUdi9ksujQNhRlcDM07evSZ2E0wTweDe_TNA7YwlDt6-U4my8F8Vh1sJ76Qzew4T8A3dFnHMz3cdIBMdfYXZ4TBFRFFPoZhyIvZJ0fXeQdGVoN20Z_px5TEFGI7VpHBd-vg?width=727&height=470&cropmode=none)

## Le bureau de Kousseri
## Le bureau de Maroua
