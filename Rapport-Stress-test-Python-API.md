# LOAD ET STRESS TEST DE PYTHON API

Pourquoi commencer par l'API de reconnaissance par IA ? 
C'est l'élément le plus sensible de l'application, car les fichiers envoyés sont lourds et le traitement prend du temps.

## Version testée de l'API Python : v1.0.3
### Utilitaire : k6

### Le test est composé de 4 paliers: 
* Montée en charge jusque 20 users (30 secondes)
* Test de charge constant de 70 users (1 minute)
* Stress test à 100 users (1 minute)
* Redescente à 0 users pour observer le comportement du serveur (30 secondes)

Les VU (Virtuals Users) suivent un parcours "humains" --> Arrivée sur l'appli, temps de réflexion, scan d'animal, temps de lecture d'informations... Le test n'a pas vocation à submerger le serveur sans raison.
Résultats (test de 3 minutes): 
* 914 requêtes envoyées
* 780 requêtes réussies
* 134 requêtes échouées
* environ 14% d'échecs
* 4,4 secondes par requêtes

Métrique            | Valeur (Global) | Valeur (Succès uniquement)
Moyenne (avg)       | 719.37 ms       | 585.1 ms
Médiane (med)       | 906.56 ms       | 45.95 ms
Percentile 90 (p90) | 1.57 s          |  1.5 s
Maximum (max)       | 2.16 s          | 2.1 s

En moyenne, un VU met 23 secondes a faire un cycle complet.

### Saturation de l'IA : 
Avec un pic à 2.1s par requête et près de 15% d'erreurs, le modèle de classification (ou le processeur du serveur) ne parvient pas à traiter les images de manière asynchrone ou parallèle de façon efficace.

### Seuil de rupture : 
Le système commence à montrer des signes de faiblesse avant d'atteindre les 100 VUs. Les 134 erreurs enregistrées suggèrent soit des timeouts, soit des crashs du worker Flask/FastAPI (ou autre) gérant l'IA.

Fonctionnement quasi optimal jusque 65 users 

Sur quoi peut-on travailler ? 
* Compresser l'image envoyée par le backend
* Optimiser le endpoint classification 