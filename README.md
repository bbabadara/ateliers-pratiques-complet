# 🏛️ Cours de Programmation — Ensemble Complet

Ce dépôt regroupe **6 cours de programmation** complets, chacun avec son propre dépôt GitHub dédié. Chaque cours est autonome et peut être suivi indépendamment, mais ils sont tous connectés par un **fil rouge commun : la bibliothèque numérique**, et un **projet intercours** qui les assemble tous.

---

## 📚 Liste des cours

| # | Cours | Dépôt GitHub | Thème principal | Niveau | Ateliers | Projet final |
|---|-------|--------------|-----------------|--------|----------|--------------|
| 1 | **PHP POO → Laravel** | [ateliers-pratiques-php](https://github.com/bbabadara/ateliers-pratiques-php) | POO, architecture type Laravel, API REST | Débutant → Avancé | 24 | Bibliothèque numérique + API REST |
| 2 | **PHP Fondamentaux** | [ateliers-pratiques-php-fondamentaux](https://github.com/bbabadara/ateliers-pratiques-php-fondamentaux) | Syntaxe, console CLI, procédural, sessions, PDO, fichiers, sécurité, SPA, MVC maison | Débutant → Intermédiaire | 12 | Bibliothèque numérique (procédural + MVC) |
| 3 | **Java POO → Spring Boot** | [ateliers-pratiques-java](https://github.com/bbabadara/ateliers-pratiques-java) | POO, architecture en couches, Spring Boot, MVC, JPA, API REST, Security | Intermédiaire → Avancé | 20 | Bibliothèque numérique (Spring Boot) |
| 4 | **Python → Flask & Django** | [ateliers-pratiques-python](https://github.com/bbabadara/ateliers-pratiques-python) | POO, architecture en couches console, Flask, SQLAlchemy, API REST, Django | Intermédiaire → Avancé | 20 | Bibliothèque numérique (Flask) |
| 5 | **UML avec StarUML** | [ateliers-pratiques-uml](https://github.com/bbabadara/ateliers-pratiques-uml) | Cas d'utilisation, classes, séquences, activités, états, composants, déploiement | Conception | 7 | Conception UML complète |
| 6 | **MERISE** | [ateliers-pratiques-merise](https://github.com/bbabadara/ateliers-pratiques-merise) | MCD, MLD, MPD, MCT, MLT, MOT | Conception | 7 | Conception MERISE complète |
| 7 | **Portail maître** | [ateliers-pratiques-portail](https://github.com/bbabadara/ateliers-pratiques-portail) | Portail d'accueil centralisé | - | - | - |

---

## 🗺️ Parcours d'apprentissage suggérés

### Parcours A — Débutant complet (recommandé)
1. **PHP Fondamentaux** — Apprendre les bases de la programmation (syntaxe, console, procédural)
2. **PHP POO → Laravel** — Approfondir la POO et découvrir les frameworks modernes
3. **Java POO → Spring Boot** — Apprendre l'architecture en couches et les frameworks d'entreprise
4. **Python → Flask & Django** — Découvrir un autre écosystème moderne
5. **UML / MERISE** — Apprendre à modéliser avant de coder (conception)

### Parcours B — Conception d'abord
1. **MERISE** — Modéliser les données (MCD, MLD, MPD)
2. **UML** — Modéliser le comportement et l'architecture (classes, séquences, états)
3. **Java** — Implémenter avec Spring Boot
4. **Python** — Implémenter avec Flask ou Django
5. **PHP** — Implémenter en procédural ou POO

### Parcours C — Développement web full-stack
1. **PHP Fondamentaux** — Frontend et backend procédural
2. **PHP POO → Laravel** — Backend moderne avec Laravel
3. **Java** — API REST avec Spring Boot
4. **Python** — Automatisation et scripts

---

## 🏗️ Projet interconnecté — Médiathèque complète

Un **projet transversal** assemble tous les cours dans une seule application :

- **Backend API** : Java Spring Boot (REST, JPA, Security)
- **Frontend web** : PHP procédural (consomme l'API Java)
- **Scripts d'automatisation** : Python (seed de données, tests, rapports)
- **Conception** : UML et MERISE (diagrammes de classes, MCD, MLD)

Voir le dossier : [`projet-intercours/`](https://github.com/bbabadara/ateliers-pratiques-portail/tree/main/projet-intercours)

---

## 🚀 Cloner tous les dépôts d'un coup

```bash
# Créer un dossier pour tous les cours
mkdir cours-programmation
cd cours-programmation

# Cloner chaque dépôt
git clone https://github.com/bbabadara/ateliers-pratiques-php.git
git clone https://github.com/bbabadara/ateliers-pratiques-php-fondamentaux.git
git clone https://github.com/bbabadara/ateliers-pratiques-java.git
git clone https://github.com/bbabadara/ateliers-pratiques-python.git
git clone https://github.com/bbabadara/ateliers-pratiques-uml.git
git clone https://github.com/bbabadara/ateliers-pratiques-merise.git
git clone https://github.com/bbabadara/ateliers-pratiques-portail.git
```

---

## 📋 Prérequis généraux

| Outil | Version recommandée | Utilisé pour |
|-------|---------------------|--------------|
| Git | 2.x+ | Gestion de version |
| PHP | 8.1+ | Cours PHP |
| Java | JDK 21+ | Cours Java |
| Python | 3.10+ | Cours Python |
| Maven | 3.9+ | Build Java (Spring Boot) |
| pip | - | Gestion des paquets Python |
| Docker | 20.x+ | Environnements isolés (optionnel) |
| Navigateur web | - | Accès aux portails et applications |

---

## 📄 Licence

Tous les dépôts sont sous licence MIT — libre d'utilisation, de modification et de distribution.

---

## 🤝 Contribuer

Chaque dépôt est indépendant. Pour contribuer à un cours spécifique, clonez le dépôt correspondant et soumettez une Pull Request.

Pour proposer des améliorations transversales (portail, projet intercours), utilisez le dépôt [`ateliers-pratiques-portail`](https://github.com/bbabadara/ateliers-pratiques-portail).

---

*Dernière mise à jour : décembre 2026*