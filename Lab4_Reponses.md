# Lab 4 : Mise en place d’un pipeline CI/CD complet pour un projet Machine Learning

## Étape 1 : Créer le dépôt GitHub et configurer les branches GitFlow

### 1. Quelle est la différence entre un dépôt local et un dépôt distant ?
Un dépôt local est stocké sur notre machine, tandis qu’un dépôt distant est hébergé sur un serveur comme GitHub et permet de partager le code.

### 2. Pourquoi créer `develop` plutôt que développer directement sur `main` ?
La branche `develop` permet d’intégrer et de tester les fonctionnalités sans affecter la version stable conservée dans `main`.

### 3. Quel est le rôle de `git push -u origin develop` ?
Cette commande publie la branche `develop` sur GitHub et configure le suivi de la branche distante pour les prochains `push` et `pull`.

## Étape 2 : Configurer les variables, les secrets et l’environnement

### 1. Pourquoi `F1_GATE_THRESHOLD` est-il une variable ordinaire ?
Parce que le seuil F1 est un paramètre de configuration non confidentiel, qui peut être modifié sans changer le code.

### 2. Pourquoi une clé d’accès SSH ou un token réel doit-il être stocké comme secret ?
Parce qu’il s’agit d’une information sensible. Le stockage comme secret protège sa valeur et limite son exposition dans les workflows et les logs.

### 3. Quelle différence existe-t-il entre une branche Git et un environnement de déploiement ?
Une branche Git représente une version du code. Un environnement de déploiement représente une cible de livraison, comme `staging` ou `production`.

## Étape 3 : Créer un workflow CI/CD adapté à GitFlow

Cette étape ne contient pas de questions explicites.

## Étape 4 : Déclencher et analyser les pipelines

### 1. Pourquoi faut-il se positionner sur `develop` avant de commiter le workflow ?
Pour intégrer et tester le workflow sur la branche de développement avant de le fusionner dans la branche stable `main`.

### 2. Pourquoi le job `cd` n’est-il pas exécuté sur une branche `feature/*` ?
Parce que sa condition autorise uniquement les événements `push` sur `main`. Les branches `feature/*` servent au développement des fonctionnalités.

### 3. Quel est le rôle de `needs: ci` ?
Il impose que le job `ci` se termine avec succès avant de lancer le job `ml_validation`.

### 4. Quelle différence existe-t-il entre le cache pip et les artefacts ML ?
Le cache pip conserve les fichiers téléchargés des dépendances pour accélérer les prochaines installations. Les artefacts ML sont les résultats du pipeline, comme les modèles et les rapports, qui peuvent être téléchargés ou transmis à un autre job.

### 5. Que se passe-t-il si le F1-score est inférieur au seuil de validation ?
Le Quality Gate échoue, le job `ml_validation` échoue et le job `cd` ne s’exécute pas. Le modèle n’est donc pas livré.

### 6. Pourquoi le workflow applique-t-il davantage de contrôles sur `release/*` que sur `feature/*` ?
Une branche `release/*` prépare une version stable. Elle nécessite donc une validation du code et de la qualité du modèle, tandis qu’une branche `feature/*` reçoit uniquement la validation rapide du code dans ce workflow.

### 7. Pourquoi faut-il réintégrer les éventuelles corrections de release dans `develop` ?
Pour conserver les corrections dans les futures versions et éviter que les mêmes problèmes réapparaissent.

### 8. Comment ajouter une approbation manuelle avant une livraison en production ?
Créer un environnement `production` dans GitHub via **Settings → Environments**, configurer des approbateurs dans **Required reviewers** (si cette option est disponible), puis associer le job de livraison à `environment: production`. Le job attendra une approbation avant de poursuivre.
