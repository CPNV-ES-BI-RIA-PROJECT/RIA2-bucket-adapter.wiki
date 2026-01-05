# Bucket Adapter
## Description du projet

Ce projet est réalisé dans le cadre du module BI1 du deuxième trimestre de la deuxième année de l’École supérieure de Sainte-Croix.
Il s’agit d’un micro-service dont le but est de pouvoir choisir avec quel provider communiquer afin d’effectuer un « extract ». Le micro-service doit être scalable et abstrait, afin de permettre l’ajout facile d’autres providers sans modifier le code existant.

## Choix technologique

Voici mon tableau de critères de choix (5 = Max, 1 = Min):

| **Critère**                              | **SpringBoot Maven** | **FastAPI** **Python** | **Ruby on Rails (API mode)** |
| ---------------------------------------- | -------------------- | ---------------------- | ---------------------------- |
| **Injection de dépendance**              | 5                    | 4                      | 2                            |
| **Connaissance du language / Framework** | 4                    | 3                      | 0                            |
| **Facilité d'utilisation**               | 4                    | 5                      | 4                            |
| **Écosystème**                           | 5                    | 4                      | 4                            |
| **Résultat**                             | ***18***             | ***16***               | ***10***                     |

- **Injection de dépendance** :
    - **Spring Boot** : tout est prévu pour l’injection de dépendances, c’est “natif” et très complet.
    - **FastAPI** : On peu injecter des dépendances facilement, mais c’est plus simple et moins “complet” qu’un vrai système dédié comme Spring.
    - **Rails** : il n’y a pas vraiment d’injection de dépendances intégrée de base, on le fait plutôt avec des bibliothèques externes ou des astuces d’architecture.
        
- **Facilité d’utilisation** :
    - **FastAPI** : très rapide pour créer une API, peu de configuration.
    - **Spring Boot** : très efficace grâce aux modules prêts à l’emploi, mais plus de code/config.
    - **Rails API** : simple si on suit les règles du framework, mais il embarque beaucoup de choses et peut sembler “gros” pour une petite API.
        
- **Écosystème** :
    - **Spring Boot** : énorme choix d’outils et d’extensions (sécurité, logs, metrics, cloud, etc.).
    - **FastAPI** : très bon choix de bibliothèques côté Python, surtout pour API et traitement de données.
    - **Rails** : beaucoup de bibliothèques pour faire des API web, mais moins orienté “micro-services modernes” que Spring.
