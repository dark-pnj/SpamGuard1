# SpamGuard

Détection de SMS frauduleux : modèle Machine Learning (`scikit-learn`), API REST (`FastAPI`) et application mobile Android en Java (`MVVM` + `Retrofit`) — TP Sup'Ptic, Licence 3.

---

## 1. Entraîner le modèle (Machine Learning)

```bash
python -m venv .venv
source .venv/bin/activate        # Sous Windows : .venv\Scripts\activate
pip install -r requirements.txt
python ml/train.py
```

Le script compare deux classifieurs (**Naive Bayes** et **Régression logistique**) après vectorisation **TF-IDF**, conserve le meilleur selon le score **F1** sur la classe `spam`, et génère `ml/modele/spam_model.joblib` ainsi que `ml/modele/metrics.json`.

### Résultats obtenus (jeu de test - 20 %)

| Modèle | Exactitude | Précision spam | Rappel spam | F1 spam |
| :--- | :---: | :---: | :---: | :---: |
| Naive Bayes | *0.98xx* | *0.98xx* | *0.89xx* | *0.93xx* |
| Régression logistique | *0.97xx* | *0.92xx* | *0.93xx* | *0.92xx* |

*(Remplacer par vos valeurs exactes affichées dans le terminal lors de l'exécution de `train.py`)*

---

## 2. Lancer l'API en local (FastAPI)

```bash
cd api
uvicorn main:app --reload --host 0.0.0.0 --port 8000
# Documentation interactive Swagger : http://localhost:8000/docs
```

L'API est également déployée et accessible en ligne à l'adresse : **`https://spamguard.sikapal.org`**

---

## 3. Lancer l'application Android

1. Ouvrir le dossier `android/` dans **Android Studio**.
2. Vérifier que `RetrofitClient.java` pointe vers `https://spamguard.sikapal.org/` (pour un téléphone physique en Wi-Fi ou 4G) ou `http://10.0.2.2:8000/` (pour un émulateur avec le serveur local).
3. Lancer l'application sur un téléphone réel ou un émulateur (**Run**).

---

## 4. Captures d'écran

### Application globale (Release v1.0)

| Analyse (Arnaque) | Analyse (Fiable) | Historique | À propos du modèle |
| :---: | :---: | :---: | :---: |
| ![Analyse arnaque](captures/spam.png) | ![Analyse fiable](captures/fiable.png) | ![Historique](captures/historique.png) | ![Modèle](captures/modele.png) |

### Partie Finale : État du serveur sur téléphone réel

| Serveur en ligne (Wi-Fi / 4G) | Serveur hors ligne (Mode avion) |
| :---: | :---: |
| ![Serveur en ligne](captures/serveur_en_ligne.png) | ![Serveur hors ligne](captures/serveur_hors_ligne.png) |

---

## 5. Questions de compréhension (Partie Finale)

### 1. Pour passer de l'API locale à l'API hébergée, une seule ligne Java a changé. Pourquoi le reste du code (modèles, ViewModel, écrans) n'a-t-il pas eu besoin d'être modifié ?
Grâce à l'architecture **MVVM** et à la séparation claire des responsabilités dans le projet : la configuration de l'adresse du serveur est isolée dans une seule constante (`BASE_URL` dans `RetrofitClient.java`). Comme le contrat d'API (les routes `/api/analyser`, `/api/modele`, `/api/sante` et le format des objets JSON échangés) est strictement identique entre le serveur local et le serveur hébergé, les classes modèles, le `Repository`, le `ViewModel` et les écrans fonctionnent sans aucune modification.

### 2. Pourquoi l'adresse `10.0.2.2` fonctionnait-elle dans l'émulateur, mais pas sur un vrai téléphone ?
L'adresse `10.0.2.2` est une adresse IP virtuelle spéciale créée par l'émulateur Android pour rediriger le trafic réseau vers l'interface locale (`127.0.0.1` / `localhost`) de l'ordinateur hôte sur lequel il tourne. Sur un téléphone physique indépendant, cette adresse ne correspond pas au PC et n'est pas routable vers le serveur local.

### 3. Quelle est la différence entre un appel qui arrive dans `onFailure` et une réponse `404` ou `422` qui arrive dans `onResponse` ?
* **`onFailure`** est déclenché lorsqu'aucune communication HTTP valide n'a pu aboutir avec le serveur (absence de connexion Internet, nom de domaine introuvable, délai d'attente dépassé ou blocage de sécurité réseau).
* **`onResponse`** signifie que le téléphone a bien réussi à joindre le serveur et à recevoir une réponse HTTP complète, même si le serveur indique une erreur applicative via son code de statut (comme `404` pour une route inexistante ou `422` pour des données invalides).

### 4. Pourquoi n'avez-vous plus besoin du fichier `network_security_config.xml` ?
Ce fichier servait uniquement à autoriser le trafic réseau en clair (`cleartextTrafficPermitted="true"`, protocole `http://`) vers l'adresse locale `10.0.2.2`, ce qu'Android bloque par défaut par mesure de sécurité. L'API hébergée utilisant le protocole sécurisé et chiffré **HTTPS** (`https://spamguard.sikapal.org`), cette exception de sécurité n'est plus nécessaire.

---

## 6. Données et licence

* **Dataset :** Almeida, T. & Hidalgo, J. (2011). *SMS Spam Collection* [Dataset]. UCI Machine Learning Repository. [https://doi.org/10.24432/C5CC84](https://doi.org/10.24432/C5CC84) — Licence **CC BY 4.0**.

---

## 7. Auteurs

* **SIME NTENCHOU DAVID ROSTAND  ITT3-IR** (Étudiant A) 
* **DJOUKOUO KENGNE ANGE RAYANNE  ITT3-IR** (Étudiant B)