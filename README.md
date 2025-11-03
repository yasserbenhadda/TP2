# TP2 - Injection de Dépendances avec Spring

Ce projet est une démonstration de l'injection de dépendances utilisant le framework Spring. Il implémente un modèle d'architecture en couches avec une séparation claire des responsabilités.

## Structure du Projet

Le projet est organisé en plusieurs packages :
- `com.example.dao` : Couche d'accès aux données
- `com.example.metier` : Couche métier
- `com.example.presentation` : Couche présentation

## Prérequis

- Java JDK 21
- Maven
- Spring Framework 6.1.2

## Technologies Utilisées

- Spring Framework (Core)
- Maven
- JUnit pour les tests

## Configuration

Le projet utilise les annotations Spring pour la configuration :
- `@Configuration`
- `@ComponentScan`
- Injection de dépendances basée sur les annotations

## Installation

1. Clonez le repository
2. Naviguez vers le dossier du projet
3. Exécutez la commande Maven :
```bash
mvn clean install
```

## Exécution

Pour exécuter l'application, lancez la classe `com.example.presentation.Presentation2` qui contient la méthode `main`.

## Architecture

Le projet suit le principe d'injection de dépendances avec :
- Une interface `IDao` pour l'accès aux données
- Une interface `IMetier` pour la logique métier
- Une configuration Spring basée sur les annotations dans `Presentation2`

## Tests

Des tests unitaires sont inclus et peuvent être exécutés via Maven :
```bash
mvn test
```


## Dépendances

- spring-context : 6.1.2
- junit : 4.13.2 (pour les tests)

<img width="1919" height="1079" alt="tp2" src="https://github.com/user-attachments/assets/f0ddde18-34aa-489e-855c-65a0f352ef55" />
