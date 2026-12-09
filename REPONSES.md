# Réponses — Partie Finale : Intégration de l'API hébergée

* **SIME NTENCHOU DAVID ROSTAND ITT3-IR**


---

## Partie A — Exploration de l'API

| Méthode | URL | Corps envoyé (JSON) | Code HTTP reçu | Réponse (JSON) |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/sante` | `-` | `200` | `{"statut": "ok"}` |
| `GET` | `/api/modele` | `-` | `200` | `{"algorithme": "Régression logistique", "exactitude": 0.98, "precision_spam": 0.97, "rappel_spam": 0.90, "f1_spam": 0.93, "nb_entrainement": 4459, "nb_test": 1115, "date_entrainement": "..."}` |
| `POST` | `/api/analyser` | `{"texte": "Urgent! Call now to claim your free cash reward."}` | `200` | `{"spam": true, "label": "spam", "probabilite_spam": 0.9512}` |
| `POST` | `/api/analyser` (texte vide) | `{"texte": ""}` | `422` | `{"status": 422, "message": "Le texte doit contenir entre 1 et 1000 caractères."}` |

* **Interface Java qui décrit les appels :** `ApiService.java` (`network/ApiService.java`).
* **Classe Java qui correspond à la réponse de `/api/analyser` :** `ReponseAnalyse.java` (`model/ReponseAnalyse.java`).

---

## Partie B — Oubli du `/` final dans `BASE_URL`

* **Ce qui se passe :** L'application plante dès la création du client Retrofit.
* **Message d'erreur obtenu :** `java.lang.IllegalArgumentException: baseUrl must end in /: https://sikapal.org`

---

## Partie D — Comprendre les erreurs réseau

| # | Situation provoquée | Méthode appelée | Message ou exception obtenue | Explication en une phrase |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Téléphone en mode avion | `onFailure` | `UnknownHostException` : Unable to resolve host "spamguard.sikapal.org": No address associated with hostname | Sans connexion réseau, le téléphone ne peut pas contacter de serveur DNS pour traduire le nom de domaine. |
| 2 | Faute de frappe dans le nom de domaine | `onFailure` | `UnknownHostException` : Unable to resolve host "..." | Le nom de domaine erroné n'existe pas sur Internet, donc la résolution DNS échoue. |
| 3 | URL en `http://` au lieu de `https://` | `onFailure` | `UnknownServiceException` : CLEARTEXT communication to spamguard.sikapal.org not permitted by network security policy | Android bloque par défaut le trafic HTTP non sécurisé depuis la suppression de `network_security_config.xml`. |
| 4 | Chemin erroné dans `ApiService` (`api/sant`) | `onResponse` | `Erreur 404` | Le serveur a bien reçu la requête, mais la route demandée n'existe pas dans l'API. |
| 5 | Analyse d'un texte composé uniquement d'espaces | `onResponse` | `Le texte doit contenir entre 1 et 1000 caractères.` (Code `422`) | Le serveur a reçu la requête mais Pydantic l'a rejetée car les espaces sont supprimés et le texte devient vide. |

---

## Questions de compréhension

1. **Pourquoi le reste du code n'a pas changé ?**
   Parce que seule l'adresse du serveur a changé. Les routes et le format des données (JSON) sont restés les mêmes.

2. **Pourquoi `10.0.2.2` marchait dans l'émulateur mais pas sur un vrai téléphone ?**
   `10.0.2.2` est une adresse spéciale créée uniquement pour l'émulateur afin de joindre le PC. Sur un vrai téléphone, cette adresse n'existe pas.

3. **Quelle est la différence entre `onFailure` et un code 404 ou 422 dans `onResponse` ?**
   Dans `onFailure`, le téléphone n'a pas réussi à joindre le serveur (pas d'Internet, mauvaise adresse). Dans `onResponse` (404 ou 422), le serveur a bien répondu, mais pour signaler une erreur (route introuvable ou texte invalide).

4. **Pourquoi `network_security_config.xml` n'est plus nécessaire ?**
   Parce que le serveur en ligne utilise **HTTPS** (sécurisé), qui est accepté par défaut par Android, contrairement au **HTTP** local.

---

## Captures d'écran (téléphone réel)

| Serveur en ligne (pastille verte) | Serveur hors ligne — Mode avion (pastille rouge) |
| :---: | :---: |
| ![Pastille verte](captures/Pastille verte.png) | ![Pastille rouge](captures/Pastille rouge.png) |