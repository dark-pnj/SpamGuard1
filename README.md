# SpamGuard
Détection de SMS frauduleux : modèle scikit-learn + API FastAPI + app Android (TP Sup'Ptic,
Licence 3).
## 1. Entraîner le modèle
python -m venv .venv && source .venv/bin/activate # Windows : .venv\Scripts\activate
pip install -r requirements.txt
python ml/train.py
## 2. Lancer l'API
cd api
uvicorn main:app --reload --host 0.0.0.0 --port 8000
# Documentation : http://localhost:8000/docs
## 3. Lancer l'app
Ouvrir android/ dans Android Studio, démarrer un émulateur, Run.
## Résultats obtenus (jeu de test)
| Modèle | Exactitude | Précision spam | Rappel spam | F1 spam |
|---|---|---|---|---|
| Naive Bayes | ... | ... | ... | ... |
| Régression logistique | ... | ... | ... | ... |
## Captures
| Analyse (arnaque) | Analyse (fiable) | Historique | Modèle |
|---|---|---|---|
| ![](captures/spam.png) | ![](captures/fiable.png) | ![](captures/historique.png) |
![](captures/modele.png) |
## Données
Almeida, T. & Hidalgo, J. (2011). SMS Spam Collection [Dataset]. UCI Machine Learning
Repository.
https://doi.org/10.24432/C5CC84 - licence CC BY 4.0
## Auteurs
- SIME NTENCHOU DAVID ROSTAND _IIT3IR(étudiant A)
- DJOUKOUO KENGNE ANGE RAYANNE _ITT3IR (étudiant B)

# SpamGuard
Détection de SMS frauduleux : modèle scikit-learn + API FastAPI + app Android (TP Sup'Ptic,
Licence 3).
## 1. Entraîner le modèle
python -m venv .venv && source .venv/bin/activate # Windows : .venv\Scripts\activate
pip install -r requirements.txt
python ml/train.py
## 2. Lancer l'API
cd api
uvicorn main:app --reload --host 0.0.0.0 --port 8000
# Documentation : http://localhost:8000/docs
## 3. Lancer l'app
Ouvrir android/ dans Android Studio, démarrer un émulateur, Run.
## Résultats obtenus (jeu de test)
| Modèle | Exactitude | Précision spam | Rappel spam | F1 spam |
|---|---|---|---|---|
| Naive Bayes | ... | ... | ... | ... |
| Régression logistique | ... | ... | ... | ... |
## Captures
| Analyse (arnaque) | Analyse (fiable) | Historique | Modèle |
|---|---|---|---|
| ![](captures/spam.png) | ![](captures/fiable.png) | ![](captures/historique.png) |
![](captures/modele.png) |
## Données
Almeida, T. & Hidalgo, J. (2011). SMS Spam Collection [Dataset]. UCI Machine Learning
Repository.
https://doi.org/10.24432/C5CC84 - licence CC BY 4.0
## Auteurs
- SIME NTENCHOU DAVID ROSTAND _ ITT3IR (étudiant A)
- DJOUKOUO KENGNE ANGE RAYANNE _ITT3IR (étudiant B)


# SpamGuard1

# Presentation du binome
    Binome A : SIME NTENCHOU David Rostand ITT3-IR
    Binome B : DJOUKOUO KENGNE Ange Rayanne ITT3-IR  

# Elements de reponse a la question demandée
5574 messages chargés
label
ham     0.866
spam    0.134
Name: proportion, dtype: float64
     label                                                                                                                                                            texte
1447   ham  Looks like u wil b getting a headstart im leaving here bout 2.30ish but if u r desperate for my company I could head in earlier-we were goin to meet in rummer.
2032   ham                                                                                                   I noe la... U wana pei bf oso rite... K lor, other days den...
4432   ham                                                                                                                   2mro i am not coming to gym machan. Goodnight.
4888  spam             Todays Vodafone numbers ending with 4882 are selected to a receive a £350 award. If your number matches call 09064019014 to receive your £350 award.
5276   ham                                                            Hi. Hope ur day * good! Back from walk, table booked for half eight. Let me know when ur coming over.

===== Naive Bayes =====
              precision    recall  f1-score   support

         ham      0.987     0.999     0.993       966
        spam      0.993     0.913     0.951       149

    accuracy                          0.987      1115
   macro avg      0.990     0.956     0.972      1115
weighted avg      0.988     0.987     0.987      1115

Matrice de confusion (lignes = réalité, colonnes = prédiction) [ham, spam] :
[[965   1]
 [ 13 136]]

===== Régression logistique =====
              precision    recall  f1-score   support

         ham      0.990     0.991     0.990       966
        spam      0.939     0.933     0.936       149

    accuracy                          0.983      1115
   macro avg      0.964     0.962     0.963      1115
weighted avg      0.983     0.983     0.983      1115

Matrice de confusion (lignes = réalité, colonnes = prédiction) [ham, spam] :
[[957   9]
 [ 10 139]]

>>> Modèle retenu : Naive Bayes
{
  "algorithme": "Naive Bayes",
  "exactitude": 0.9874,
  "precision_spam": 0.9927,
  "rappel_spam": 0.9128,
  "f1_spam": 0.951,
  "nb_entrainement": 4459,
  "nb_test": 1115,
  "date_entrainement": "2026-12-02 14:44"
}

P(spam) Message
100.0% WINNER!! You have won a 1000 cash prize. Call 09061701461 now to claim.
  0.0% Hey, are we still meeting at the library at 5pm?
 79.0% URGENT: your account is blocked. Send your PIN to unlock it.
  0.1% Can you buy some bread on your way home please