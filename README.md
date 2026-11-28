# TP Kubernetes – Déploiement et exploitation d'une application

## Présentation

Ce TP a pour objectif de découvrir et de mettre en pratique les principales fonctionnalités de Kubernetes à travers le déploiement et l'administration d'une application web.

L'environnement est basé sur **k3d (K3s)**, permettant de créer un cluster Kubernetes local composé d'un nœud principal et de deux nœuds agents.

## Contenu du TP

### 0. Mise en place de l'environnement
- Création d'un cluster Kubernetes avec k3d.
- Configuration de kubectl.
- Création d'un namespace dédié au TP.

### 1. ConfigMap et Secret
- Gestion de la configuration de l'application.
- Séparation des données classiques et des informations sensibles.
- Injection des configurations dans Kubernetes.

### 2. Deployment
- Déploiement d'une application web avec Nginx.
- Gestion de plusieurs réplicas.
- Utilisation des labels et selectors.
- Configuration des ressources CPU et mémoire.
- Mise en place des probes pour vérifier l'état de l'application.

### 3. Services
- Exposition de l'application avec ClusterIP et NodePort.
- Communication entre les Pods.
- Accès à l'application depuis un navigateur.

### 4. Rolling Update et Rollback
- Mise à jour progressive de l'application sans interruption.
- Gestion des versions.
- Retour à une version précédente en cas de problème.

### 5. Probes
- Vérification de la disponibilité de l'application.
- Utilisation de ReadinessProbe et LivenessProbe.
- Observation du comportement de Kubernetes en cas d'échec.

### 6. HPA (Horizontal Pod Autoscaler)
- Mise en place de l'autoscaling.
- Adaptation automatique du nombre de Pods selon la charge CPU.
- Simulation d'un pic de trafic.

### 7. PDB (Pod Disruption Budget)
- Protection de la disponibilité de l'application.
- Gestion de la maintenance des nœuds.
- Contrôle du nombre minimum de Pods disponibles.

### 8. Volumes persistants
- Création d'un PersistentVolumeClaim (PVC).
- Stockage des données en dehors du cycle de vie des Pods.
- Vérification de la persistance des données après suppression d'un Pod.

### 9. Jobs et CronJobs
- Exécution de tâches ponctuelles avec les Jobs.
- Planification de tâches automatiques avec les CronJobs.

### 10. Gestion des pannes
- Simulation de problèmes liés aux ressources mémoire.
- Identification des erreurs de commandes.
- Analyse des codes de sortie et de l'état CrashLoopBackOff.

## Technologies utilisées

- **Kubernetes** : orchestration des conteneurs.
- **k3d / K3s** : création du cluster local.
- **Docker** : environnement d'exécution des conteneurs.
- **kubectl** : administration du cluster.
- **YAML** : définition des ressources Kubernetes.
- **Nginx** : serveur web utilisé pour l'application de démonstration.

## Objectifs atteints

Ce TP permet de mettre en pratique les fondamentaux de l'administration Kubernetes : déploiement d'applications, gestion des ressources, exposition réseau, automatisation, stockage persistant, supervision et gestion des incidents.
