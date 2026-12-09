***DJOUKOUO KENGNE ANGE RAYANNE ITT3-IR***


# Livrable - Partie Finale : Intégration de l'API hébergée

## Partie A - Exploration de l'API

### 3. Résultats des tests sur Swagger (`/docs`)

| Méthode | URL | Corps envoyé (JSON) | Code HTTP reçu | Réponse (JSON) |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/sante` | *Aucun* | `200` | `{"statut": "ok"}` |
| `GET` | `/api/modele` | *Aucun* | `200` | `{"algorithme": "Régression logistique", "exactitude": 0.9803, "precision_spam": 0.9776, "rappel_spam": 0.8725, "f1_spam": 0.922, "nb_entrainement": 4459, "nb_test": 1115, "date_entrainement": "2026-11-12 10:30"}` |
| `POST` | `/api/analyser` | `{"texte": "WINNER!! You have won a 1000 cash prize."}` | `200` | `{"spam": true, "label": "spam", "probabilite_spam": 0.9854}` |
| `POST` | `/api/analyser` (texte vide) | `{"texte": "   "}` | `422` | `{"status": 422, "message": "Le texte doit contenir entre 1 et 1000 caractères."}` |

### 4. Correspondance dans le projet Android
* **Interface Java qui décrit les appels HTTP :** `ApiService.java` (dans le package `network`).
* **Classe Java correspondant à la réponse de `/api/analyser` :** `ReponseAnalyse.java` (dans le package `model`).

---

## Partie B - Remarque sur l'URL de base

Si on oublie le `/` à la fin de `BASE_URL` dans `RetrofitClient.java`, l'application plante au lancement de la requête avec une `IllegalArgumentException` : `baseUrl must end in /`. Retrofit impose ce slash final pour pouvoir assembler proprement l'URL de base avec les chemins relatifs définis dans `ApiService`.

---

## Partie D - Tests des erreurs réseau

### 2. Tableau des situations provoquées

| # | Situation provoquée | Méthode appelée | Message ou exception obtenue | Explication |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Téléphone en mode avion | `onFailure` | `UnknownHostException : Unable to resolve host "spamguard.sikapal.org": No address associated with hostname` | Sans connexion réseau, le téléphone ne peut pas interroger de serveur DNS pour trouver l'adresse IP du domaine. |
| **2** | Faute de frappe dans le nom de domaine | `onFailure` | `UnknownHostException : Unable to resolve host "spamguard.sikapall.org": No address associated with hostname` | Le nom de domaine n'existe pas, la résolution DNS échoue donc immédiatement. |
| **3** | URL en `http://` au lieu de `https://` | `onFailure` | `UnknownServiceException : CLEARTEXT communication to spamguard.sikapal.org not permitted by network security policy` | Android bloque par défaut les requêtes HTTP non chiffrées depuis Android 9 (API 28) si aucune exception n'est configurée. |
| **4** | Chemin erroné dans `ApiService` (`api/sant`) | `onResponse` | `Erreur 404` | Le serveur a bien reçu la requête et répond, mais indique que cette route n'existe pas (Not Found). |
| **5** | Analyse d'un texte composé uniquement d'espaces (sans contrôle côté app) | `onResponse` | `Le texte doit contenir entre 1 et 1000 caractères.` (code `422`) | Le serveur reçoit le JSON mais rejette la donnée car elle ne respecte pas la validation côté FastAPI (`min_length=1` après suppression des espaces). |

---

## Questions de compréhension 

**1. Pourquoi le reste du code (modèles, ViewModel, écrans) n'a-t-il pas eu besoin d'être modifié en changeant l'URL ?**
Parce que l'application suit l'architecture MVVM : toute la configuration réseau est isolée dans `RetrofitClient`. Comme le contrat d'API (les routes et la structure des JSON échangés) est strictement le même en local et sur le serveur, les modèles, le `Repository`, le `ViewModel` et l'interface restent inchangés.

**2. Pourquoi l'adresse `10.0.2.2` fonctionnait-elle dans l'émulateur, mais pas sur un vrai téléphone ?**
`10.0.2.2` est une passerelle virtuelle propre à l'émulateur Android qui redirige le trafic vers le `localhost` (`127.0.0.1`) de l'ordinateur qui l'héberge. Sur un téléphone physique, cette adresse ne correspond pas à notre PC.

**3. Quelle est la différence entre un appel qui arrive dans `onFailure` et une réponse `404` ou `422` qui arrive dans `onResponse` ?**
`onFailure` se déclenche quand la requête n'a pas pu aboutir jusqu'au serveur ou qu'aucune réponse HTTP n'a été reçue (pas d'Internet, erreur DNS, timeout, HTTP bloqué). À l'inverse, `onResponse` signifie que le serveur a bien été joint et a renvoyé une réponse HTTP, même s'il s'agit d'un code d'erreur (`404` ou `422`).

**4. Pourquoi n'avez-vous plus besoin du fichier `network_security_config.xml` ?**
Ce fichier servait uniquement à autoriser le trafic en clair (`cleartextTrafficPermitted="true"`, donc `http://`) pour communiquer avec notre serveur local. L'API hébergée utilise `https://` (connexion chiffrée), qui est autorisée nativement par Android.


## Captures d'écran (téléphone réel)

| Serveur en ligne (pastille verte) | Serveur hors ligne — Mode avion (pastille rouge) |
| :---: | :---: |
| ![Pastille verte](captures/serveur_en_ligne.png) | ![Pastille rouge](captures/serveur_hors_ligne.png) |