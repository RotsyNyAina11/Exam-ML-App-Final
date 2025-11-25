RAPPORT

Score F1: Le F1-score est de 0.127, ce qui est relativement bas. Cela indique que le modèle a du mal à équilibrer la précision et le rappel pour la classe de fraude.
Rapport de classification:
Classe 0 (non-fraude): Très bonne précision (1.00) et un rappel de 0.73, résultant en un F1-score de 0.85.
Classe 1 (fraude): Faible précision (0.07) mais un rappel très élevé (0.97). Cela signifie que le modèle identifie la plupart des fraudes (bon rappel), mais il fait beaucoup de fausses alertes (mauvaise précision).
Matrice de Confusion:
Vrais positifs (fraudes correctement détectées): 115
Faux positifs (non-fraudes classées comme fraude): 1575
Faux négatifs (fraudes manquées): 4
Vrais négatifs (non-fraudes correctement détectées): 4306

La matrice confirme le déséquilibre : beaucoup de fausses alarmes pour ne pas manquer les rares fraudes.

Courbe ROC (AUC): L'AUC est de 0.920. Une valeur élevée indique que le modèle est bon pour distinguer les classes, même si le seuil par défaut ne donne pas un bon F1-score.

Courbe Precision-Recall (Average Precision): L'Average Precision est de 0.153. Cette métrique est souvent plus pertinente que l'AUC pour les jeux de données déséquilibrés comme celui-ci, et sa valeur relativement basse confirme les défis du modèle.
Coefficients de la Régression Logistique: Les caractéristiques les plus influentes, selon les coefficients (par ordre d'importance absolue), sont:
type_TRANSFER
type_PAYMENT
type_CASH_OUT
type_DEBIT
age
amount
step

