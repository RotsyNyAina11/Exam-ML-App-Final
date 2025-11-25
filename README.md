# **Rapport de Projet - SEVENFOLD \- PoketraFinday**

## **Examen Final Machine Learning & Data Science**

Réalisé au sein de ISPM - Madagascar (www.ispm-edu.com)

### **1\. Informations sur le Groupe**


#### Membre 1 : 
* nom : RAKOTOMANANA NOMENJANAHARY
* prénom(s) : Aina
* classe : ESIIA 5
* numéro : 01
* rôle : Développeur, testeur

#### Membre 2 : 
* nom : RAZAFINANTOANDRO
* prénom(s) : Antsasoa
* classe : IMTICIA 5
* numéro : 11
* rôle : Développeur, testeur

#### Membre 3 : 
* nom : HERIMAMPIONONA
* prénom(s) : Tahiry Mariano
* classe : ESIIA 5
* numéro : 12
* rôle : Analyst développeur, testeur

#### Membre 4 : 
* nom : TIAHARISON 
* prénom(s) : Serge Eric
* classe : IMTICIA 5
* numéro : 13
* rôle : Développeur, monteur

#### Membre 5 : 
* nom : RABOANARY 
* prénom(s) : Kanto Faratiana Nicole
* classe : ESIIA 5
* numéro : 17
* rôle : Analyst développeur, testeur

#### Membre 6 : 
* nom : RANDRIAMBOAVONJY
* prénom(s) : Rotsy Ny Aina Miotisoa Landô
* classe : ESIIA 5
* numéro : 20
* rôle : Développeur, testeur

#### Membre 7 : 
* nom : RANDRIARINIAINA
* prénom(s) : Andritiana Jordi
* classe : ESIIA 5
* numéro : 24
* rôle : Développeur, testeur

### **2\. Résumé du Travail**

Problématique :  
Dans un contexte où les fraudes bancaires sont très rares mais extrêmement coûteuses, il devient essentiel de mettre en place un système automatique capable de distinguer efficacement les transactions frauduleuses des transactions normales. L’enjeu est de concevoir un modèle de Machine Learning performant malgré un déséquilibre massif de classes, tout en maximisant le F1-score pour concilier précision et rappel. Le défi consiste à identifier des patterns de fraude à partir d’un ensemble de variables transactionnelles, temporelles et comportementales.

### Méthodologie Adoptée :  
#### EDA:
Nous avons d’abord examiné la structure du dataset (30000 lignes, 7 colonnes), vérifié les types de variables et constaté l’absence de valeurs manquantes.

L’analyse de la distribution de la cible a révélé un fort déséquilibre, avec seulement ~2% de transactions frauduleuses.

L’exploration univariée a montré que les montants (amount) sont très asymétriques et nettement plus élevés dans les transactions frauduleuses.

L’analyse bivariée a mis en évidence que le type de transaction (TRANSFER) est fortement associé à la fraude, tandis que l’âge et le step brut sont moins discriminants.

Enfin, la heatmap a confirmé que les corrélations brutes sont faibles, ce qui justifie l’usage de features dérivées (temporalité, log-transform, statistiques client) et de modèles non linéaires pour capter des patterns complexes.

#### pré-traitement spécifique
Nous avons d’abord enrichi les données brutes à l’aide d’un Feature Engineering ciblé : extraction de variables temporelles (heure, jour, weekday, is_weekend, is_night), transformation logarithmique du montant (log_amount) pour réduire l’asymétrie, et création de statistiques comportementales par client (nombre de transactions, moyenne et variabilité des montants). Nous avons également encodé la variable catégorielle type via un OneHotEncoder et standardisé les features numériques afin de préparer efficacement les données pour les modèles supervisés.

#### Choix du modèle
Après une baseline en régression logistique pour établir un point de référence, nous avons entraîné et optimisé un Random Forest avec class_weight='balanced' pour gérer le fort déséquilibre entre fraudes et non-fraudes. Un RandomizedSearchCV a permis d’affiner les hyperparamètres critiques (profondeur maximale, nombre d’arbres, min_samples_split, min_samples_leaf, max_features), et le modèle final retenu est celui qui offrait le meilleur compromis performance/stabilité. Des tests avec XGBoost ont été effectués, mais le RandomForest optimisé s’est révélé significativement supérieur pour ce dataset.

#### Stratégie de validation
Nous avons adopté une validation rigoureuse via un split train/validation stratifié afin de conserver la même proportion de fraudes dans les deux ensembles. Les performances ont été évaluées exclusivement sur la validation, avec comme métrique principale le F1-score, plus adapté que l’accuracy à un problème de classes fortement déséquilibrées. Enfin, nous avons optimisé le seuil de décision à partir des probabilités prédites, en testant une large gamme de seuils afin de maximiser le F1-score sur le jeu de validation.


#### Résultats Obtenus :  
La découverte majeure de notre analyse est que les fraudes ne sont pas réparties aléatoirement : elles se concentrent principalement sur les transactions de type TRANSFER associées à des montants anormalement élevés, et suivent également des patterns temporels spécifiques (certaines heures sensibles, activité nocturne).
Ces observations montrent que la fraude est fortement liée à des comportements transactionnels atypiques, ce qui justifie la création de features dérivées (variables temporelles, log-transform du montant, statistiques client) et l’utilisation de modèles non linéaires comme le Random Forest pour capturer ces patterns complexes.

F1 Validation : 0.8592057761732852

#### Mots-clés :  
Random Forest, GridSearchCV, Tuning seuil, Features Engineering, XGBoost, EarlyStopping

### **3\. Contenu du Repository**

Voici la liste des fichiers et liens importants pour évaluer notre travail :

* **notebook.ipynb** : Le code complet (EDA, Preprocessing, Modélisation) avec commentaires.  
* **submission.csv** : Nos prédictions sur le fichier test.csv.  
* **readme.md** : Ce présent rapport.

  **🔗 Liens Utiles :**

* [**LIEN VERS LA VIDÉO DE PRÉSENTATION** (YouTube)]((https://youtu.be/lmajE8jrIjg)  


### **4\. Réponses aux Questions d'Analyse**

*Répondez de manière précise aux questions posées dans le sujet. Utilisez des chiffres ou des références à vos graphiques pour justifier vos réponses.*

**Q1. Pourquoi on utilise F1-Score au lieu de accuracy ?**

*Nous utilisons le F1-score au lieu de l’accuracy parce que notre problème est extrêmement déséquilibré : seulement ~2 % des transactions sont frauduleuses.
Dans ce contexte, un modèle pourrait prédire “pas de fraude” pour toutes les transactions et obtenir plus de 98 % d’accuracy, tout en ratant 100 % des vraies fraudes.
L’accuracy devient donc totalement trompeuse, car elle mesure seulement si le modèle “devine” la majorité dominante.

Le F1-score, lui, combine précision (qualité des prédictions positives) et rappel (capacité à détecter les fraudes).
*

**Q2. Qu'est ce qui est plus grave ici, les Faux Positifs ou les Faux Négatifs ?**

*Les faux-négatifs sont beaucoup plus graves, car ils correspondent à de vraies fraudes non détectées.
*

**Q3. Stratégie de Modélisation : Quelles nouvelles variables (Feature Engineering) ont le plus amélioré votre modèle par rapport à la Baseline ?**

*Temporalité → meilleure compréhension du contexte (gros gain recall)

log_amount → meilleure gestion des montants extrêmes (gain précision)

customer_txn_count → meilleure détection des comptes atypiques

Statistiques client (avg & std) → repérage des comportements inhabituels*

**Q4. Enoncez tous les types de fraudes que vous avez décelé lors de votre analyse**

* *Fraudes liées aux transferts (TRANSFER)*
* *Fraudes par montant anormalement élevés*
* *Fraudes à motifs temporels*

**Q5. Selon vous, quelle décision prendre si une transaction *en cours* est détectée comme *fraude* par le modèle ?**
*En cas de détection de fraude, la transaction doit être bloquée en temps réel afin de prévenir un déboursement frauduleux. Une étape de vérification supplémentaire est alors engagée : soit un contrôle automatisé (authentification du client, code SMS), soit une analyse manuelle par un agent. La transaction n’est autorisée qu’après validation, afin d’assurer un équilibre entre sécurité et fluidité de l’expérience utilisateur.*

### **5\. Bibliographie**
*[regression logistic python](https://www.datacamp.com/fr/tutorial/understanding-logistic-regression-python
www.datacamp.com)*
