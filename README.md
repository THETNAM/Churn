# Churn
prediction du churn client

Dans un marché de plus en plus concurrentiel, fidéliser les clients est devenu un enjeu stratégique majeur pour les entreprises. Le churn, ou attrition client, correspond au fait qu’un client cesse d’utiliser les services ou produits d’une entreprise. Identifier les clients susceptibles de partir permet de mettre en place des actions ciblées, telles que des promotions, des offres personnalisées ou des campagnes de rétention, afin de réduire les pertes financières et d’améliorer la satisfaction client.L’analyse des données Disponible permet de détecter les signaux précoces de churn et d’anticiper le départ des clients.

Les objectifs de ce projet reposent sur:
 - l'analyse exploratoire des donnees clients pour identifier les facteurs influencant le churn
 - Construction d'un modele de machine learning capable de predire si le client va quitter l'entreprise ou pas 
 - Evaluer la performance du modele grace a des metriques d'evaluation en occurence l'accuracy, le score f1, la precision et le recall
 - Fournir des recommandations actionnables a l'equipe marketing afin de reduire le churn


 Structure du projet: 
  * Dans "dataset/WA_Fn-UseC_-Telco-Customer-Churn.csv" on retrouve l'ensemble des donnees utilisees pour l'entrainement et l'evaluation du modele 
  * Rapport presente un recapitulatif des observations a l'issu de l'analyse exploratoire des donnees
  * Churn_client.ipynb presente le code python utilise

  la question qui brule les levres: comment faire des prediction: 

  pour cela, il suffit de ............................

  Les resultats obtenus
    Durant le projet, j'ai pris la peine d'entrainer trois modeles qui etaient : Randomforestclassifier, la regression logistique ainsi que la decisionTreeclassifier. et a la fin du projet la regression logistique presentait de meilleures performances avec un accuracy score de 80 pourcent, une precision, un recall et un score f1  de respectivement 84, 90 et 87 pour la classe 0.

    le stack technique utilise:
        - python
        - pandas
        - seanborn
        - matplotlib
        - sklearn 
  
  ---------------------------------------------------------------------------
  10-sept-2025

  Update:
  
      Entrainement du modele avec un reseau de neuronnes artificiels avec tensorflow et keras.
      observations: performance meilleur sur la precision , le recall et le score f1 de la classe 1 ! accuracy reste legerement moins eleve qu'avec la regression logistique
