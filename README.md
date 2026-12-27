
# XamMeteo Backend

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688.svg)](https://fastapi.tiangolo.com/)
[![Tests](https://img.shields.io/badge/Tests-419%20passed-success.svg)](#tests-automatisés)

Backend de **XamMeteo**, un assistant conversationnel intelligent destiné à faciliter l'accès et la compréhension des informations météorologiques diffusées par l'Agence Nationale de l'Aviation Civile et de la Météorologie (ANACIM).

Le système combine un modèle de langage (LLM), une architecture de génération augmentée par récupération (RAG), un moteur de recherche hybride et un agent d'orchestration afin de fournir des réponses contextualisées aux utilisateurs.

---

## Sommaire

- [1. Présentation du projet](#1-présentation-du-projet)
- [2. Contexte et problématique](#2-contexte-et-problématique)
- [3. Objectifs](#3-objectifs)
- [4. Architecture générale](#4-architecture-générale)
- [5. Organisation du projet](#5-organisation-du-projet)
- [6. Pipeline documentaire](#6-pipeline-documentaire)
- [7. Traitement multimodal](#7-traitement-multimodal)
- [8. Système de recherche documentaire](#8-système-de-recherche-documentaire)
- [9. Agent conversationnel](#9-agent-conversationnel)
- [10. Génération des réponses](#10-génération-des-réponses)
- [11. Traitement vocal](#11-traitement-vocal)
- [12. Pipeline d'orchestration](#12-pipeline-dorchestration)
- [13. API et intégration WhatsApp](#13-api-et-intégration-whatsapp)
- [14. Personnalisation](#14-personnalisation)
- [15. Installation](#15-installation)
- [16. Configuration](#16-configuration)
- [17. Démarrage du serveur](#17-démarrage-du-serveur)
- [18. Tests automatisés](#18-tests-automatisés)
- [19. Évaluation expérimentale](#19-évaluation-expérimentale)
- [20. Limites du système](#20-limites-du-système)
- [21. Sécurité et bonnes pratiques](#21-sécurité-et-bonnes-pratiques)
- [22. Perspectives d'amélioration](#22-perspectives-damélioration)
- [23. Contexte académique](#23-contexte-académique)

---

## 1. Présentation du projet

XamMeteo est un assistant conversationnel intelligent développé dans le cadre d'un Projet de Fin d'Études en informatique, en collaboration avec l'ANACIM.

Son objectif est de rendre les informations météorologiques plus accessibles, compréhensibles et exploitables par différents profils d'utilisateurs.

Contrairement à un système reposant uniquement sur les connaissances internes d'un modèle de langage, XamMeteo s'appuie sur les documents météorologiques disponibles afin de rechercher des informations pertinentes avant de générer une réponse.

Le backend constitue le cœur du système. Il assure :

- La réception et la normalisation des requêtes.
- L'analyse des intentions des utilisateurs.
- La décision du mode de traitement.
- La recherche dans le corpus documentaire.
- La récupération des informations pertinentes.
- La génération de réponses contextualisées.
- Le traitement des interactions vocales.
- L'exposition des fonctionnalités à travers une API.
- La communication avec l'interface WhatsApp.

### 1.1. Principe général

L'utilisateur formule une question en langage naturel.

L'agent analyse cette question et détermine si elle nécessite une recherche documentaire, une génération directe, une réponse statique ou une clarification.

Lorsque la recherche documentaire est nécessaire, le Retriever recherche les informations pertinentes dans le corpus. Les résultats sont ensuite transmis au module de génération qui construit une réponse adaptée à la demande.

---

## 2. Contexte et problématique

Les informations météorologiques sont diffusées sous différentes formes et à travers plusieurs catégories de bulletins.

Cependant, leur consultation peut nécessiter de connaître les documents à consulter, de comprendre leur organisation et de maîtriser certains termes techniques.

Les utilisateurs n'ont pas tous les mêmes besoins. Un agriculteur, un pêcheur, un navigateur ou un membre du grand public ne recherchent pas nécessairement les mêmes informations.

Le projet vise donc à proposer une interface conversationnelle capable de :

- Comprendre des demandes formulées naturellement.
- Identifier les informations recherchées.
- Retrouver les documents pertinents.
- Tenir compte de la période concernée.
- Adapter le niveau de langage.
- Présenter les informations de manière compréhensible.

L'architecture RAG permet de relier les capacités de génération d'un LLM aux informations contenues dans un corpus documentaire.

---

## 3. Objectifs

### 3.1. Objectif général

Concevoir et développer un assistant conversationnel intelligent capable de vulgariser les informations météorologiques de l'ANACIM à partir d'une architecture combinant un LLM et un système RAG.

### 3.2. Objectifs spécifiques

- Automatiser le traitement des documents météorologiques.
- Structurer les informations extraites des bulletins.
- Indexer les contenus pour faciliter leur recherche.
- Combiner recherche lexicale et recherche sémantique.
- Prendre en compte les contraintes temporelles et géographiques.
- Développer un agent capable d'orienter les requêtes.
- Générer des réponses contextualisées.
- Adapter les réponses aux profils des utilisateurs.
- Prendre en charge les interactions textuelles et vocales.
- Exposer les services à travers une API.
- Intégrer le système à WhatsApp.

---

## 4. Architecture générale

L'architecture repose sur plusieurs composants spécialisés qui collaborent pour traiter les demandes des utilisateurs.

### 4.1. Vue globale

```text
                         UTILISATEUR
                              |
                +-------------+-------------+
                |                           |
          Message texte                Message audio
                |                           |
                |                       Module Speech
                |                           |
                |                          STT
                |                           |
                +-------------+-------------+
                              |
                       AGENT CONVERSATIONNEL
                              |
                  Analyse et classification
                              |
                     Décision de routage
                              |
          +-------------------+-------------------+
          |                   |                   |
         RAG              DIRECT LLM             STATIC
          |                   |                   |
       RETRIEVER           GEMINI             Réponse
          |
    Recherche hybride
      BM25 + E5
          |
    Filtres documentaires
    et temporels
          |
    Résultats pertinents
          |
       GENERATION
          |
    Réponse contextualisée
          |
          +-----------------------+
          |                       |
        Texte                  Module Speech
                                  |
                                 TTS
          |                       |
          +-----------+-----------+
                      |
                   RÉPONSE
```

### 4.2. Séparation des responsabilités

| Composant | Responsabilité |
|---|---|
| Agent | Compréhension de la demande et décision de routage |
| Retriever | Recherche des informations documentaires |
| Generation | Production des réponses |
| Speech | Traitement des entrées et sorties vocales |
| RAG Pipeline | Coordination des composants |
| FastAPI | Exposition des services HTTP |
| WhatsApp | Interface de communication avec l'utilisateur |

### 4.3. Architecture RAG

Le fonctionnement RAG repose sur deux étapes principales :

**Retrieval :**

Le système recherche les informations les plus pertinentes dans le corpus documentaire.

**Generation :**

Le modèle de langage utilise les informations récupérées pour produire une réponse contextualisée.

Cette séparation permet de distinguer la recherche des connaissances documentaires de la formulation de la réponse.

---

## 5. Organisation du projet

Le backend est organisé en plusieurs modules correspondant aux différentes responsabilités du système.

### 5.1. Modules principaux

| Fichier | Description |
|---|---|
| `agent.py` | Analyse, classification et orchestration des requêtes |
| `retriever.py` | Recherche lexicale, sémantique et hybride |
| `generation.py` | Construction du contexte et génération des réponses |
| `speech.py` | Transcription et synthèse vocale |
| `rag_pipeline.py` | Coordination du traitement des requêtes |

### 5.2. Organisation fonctionnelle

Le projet distingue plusieurs niveaux :

1. La gestion des interfaces et des requêtes HTTP.
2. La logique conversationnelle.
3. La recherche documentaire.
4. La génération des réponses.
5. Le traitement audio.
6. La gestion et l'actualisation du corpus.

Cette organisation facilite la maintenance, les tests et l'évolution indépendante des composants.

---

## 6. Pipeline documentaire

Le système exploite un corpus de documents météorologiques provenant des publications de l'ANACIM.

### 6.1. Catégories documentaires

Les principales catégories exploitées sont :

- Météo matin.
- Météo soir.
- Météo 72 h.
- Marine nationale.
- Navigation côtière.
- Pêche artisanale.

### 6.2. Étapes du traitement

Le traitement documentaire comprend plusieurs opérations :

1. Récupération des documents.
2. Identification du type de document.
3. Extraction du contenu.
4. Traitement des informations textuelles.
5. Analyse des éléments visuels.
6. Structuration des informations.
7. Création des unités documentaires.
8. Enrichissement des métadonnées.
9. Indexation dans les systèmes de recherche.

### 6.3. Structuration des données

Les informations documentaires doivent conserver les éléments nécessaires à leur exploitation :

- Catégorie du bulletin.
- Date de publication.
- Période de validité.
- Localité concernée.
- Type de contenu.
- Identifiant documentaire.
- Informations textuelles ou visuelles.

Les métadonnées permettent notamment d'appliquer des contraintes lors de la recherche.

### 6.4. Actualisation du corpus

Les données météorologiques évoluent régulièrement. Le système doit donc permettre l'intégration de nouveaux documents et l'actualisation des index.

Après une actualisation des données, les index de recherche doivent être cohérents avec le corpus disponible.

La fonction `refresh_bm25_index()` permet notamment de reconstruire l'index lexical à partir des données documentaires actualisées.

---

## 7. Traitement multimodal

Les bulletins météorologiques peuvent contenir des informations textuelles et des éléments visuels.

Le système prend en compte cette diversité afin de ne pas limiter la recherche aux seuls textes extraits.

### 7.1. Contenus textuels

Les informations textuelles peuvent être exploitées directement pour la recherche lexicale et sémantique.

### 7.2. Contenus visuels

Certains éléments météorologiques sont présentés sous forme de cartes, de panneaux ou de représentations graphiques.

Ces éléments peuvent contenir des informations qui ne sont pas intégralement représentées dans le texte extrait.

Le système conserve donc des unités documentaires associées aux contenus visuels afin de pouvoir les transmettre au modèle lorsqu'ils sont nécessaires.

### 7.3. Traitement multimodal à la génération

Lorsque la requête nécessite une interprétation visuelle, le système peut préparer les contenus correspondants et les intégrer à l'entrée multimodale du modèle de génération.

La décision de recourir aux contenus visuels dépend du traitement de la requête et des informations disponibles.

---

## 8. Système de recherche documentaire

Le Retriever est implémenté dans `retriever.py`.

Il constitue le composant chargé de retrouver les informations documentaires utiles à la réponse.

Le système utilise une approche hybride combinant :

- BM25 pour la recherche lexicale.
- E5 pour la recherche sémantique.
- Reciprocal Rank Fusion pour la fusion des résultats.
- Des filtres de métadonnées et de temporalité.

### 8.1. Recherche lexicale avec BM25

BM25 est une méthode de classement documentaire fondée sur les termes présents dans la requête et dans les documents.

Elle permet de privilégier les documents qui partagent des termes importants avec la question.

Son intérêt est notamment de retrouver efficacement des termes spécifiques, des noms de localités et des expressions présentes dans les documents.

### 8.2. Recherche sémantique avec E5

Le modèle utilisé est :

```python
intfloat/multilingual-e5-base
```

Il permet de représenter les requêtes et les contenus documentaires sous forme de vecteurs numériques.

La proximité entre les vecteurs sert à identifier des contenus sémantiquement proches, même lorsque les termes employés ne sont pas strictement identiques.

Le système utilise le préfixe de requête :

```python
QUERY_PREFIX = "query: "
```

Les embeddings sont obtenus à partir des représentations du modèle Transformer.

Le mécanisme de pooling prend en compte les masques d'attention afin d'ignorer les positions de padding. Une normalisation L2 est ensuite appliquée aux vecteurs.

### 8.3. Recherche hybride

La recherche hybride combine les résultats BM25 et E5.

Cette combinaison permet de profiter :

- De la précision lexicale de BM25.
- De la proximité sémantique apportée par E5.

### 8.4. Reciprocal Rank Fusion

La fusion des résultats est réalisée avec Reciprocal Rank Fusion (RRF).

Le principe consiste à combiner les positions des documents dans plusieurs listes de classement.

La formule générale est :

\[
RRF(d)=\sum_{r \in R}\frac{1}{k+rank_r(d)}
\]

Avec :

- \(d\) : document considéré.
- \(R\) : ensembles de résultats à fusionner.
- \(rank_r(d)\) : rang du document dans une liste.
- \(k\) : constante de fusion.

Dans la configuration utilisée :

```python
RRF_K = 60
```

### 8.5. Filtres documentaires

Les résultats peuvent être soumis à des contraintes portant sur :

- Les catégories documentaires.
- Les localités.
- Les dates.
- Les périodes de validité.
- Les types de contenus.

Ces filtres permettent de limiter les résultats aux documents admissibles pour la demande.

### 8.6. Gestion temporelle

La dimension temporelle est importante pour les informations météorologiques.

Le système doit distinguer notamment :

- La date de publication d'un document.
- La date de validité.
- La période demandée par l'utilisateur.
- La référence temporelle utilisée pour interpréter la requête.

La gestion temporelle permet d'éviter de traiter un ancien bulletin comme s'il décrivait nécessairement la situation actuelle.

### 8.7. Paramètres principaux

| Paramètre | Valeur |
|---|---|
| Modèle d'embeddings | `intfloat/multilingual-e5-base` |
| Nombre de résultats par défaut | `10` |
| Candidats hybrides | `20` |
| Constante RRF | `60` |
| Collection Qdrant | `meteogpt_api_chunks` |
| Base vectorielle | Qdrant |

### 8.8. Fonctions principales

| Fonction | Rôle |
|---|---|
| `initialize_retriever()` | Initialisation des ressources de recherche |
| `retrieve()` | Recherche documentaire |
| `refresh_bm25_index()` | Actualisation de l'index lexical |

### 8.9. Initialisation du Retriever

L'initialisation comprend notamment :

1. Le chargement de l'index BM25.
2. Le chargement du tokenizer E5.
3. Le chargement du modèle d'embeddings.
4. La connexion à Qdrant.
5. La récupération des statistiques nécessaires.

Qdrant est utilisé pour stocker et rechercher les représentations vectorielles des contenus documentaires.

---

## 9. Agent conversationnel

L'agent est implémenté dans `agent.py`.

Il représente la couche décisionnelle du système.

Son rôle n'est pas simplement de transmettre une question à un LLM. Il analyse la demande et détermine le traitement approprié.

### 9.1. Responsabilités

- Normalisation des requêtes.
- Détection des interactions évidentes.
- Classification déterministe des intentions.
- Classification sémantique de secours.
- Gestion du contexte conversationnel.
- Personnalisation.
- Clarification des demandes ambiguës.
- Décision de routage.
- Orchestration du traitement.

### 9.2. Classification des intentions

Les intentions identifiées comprennent notamment :

| Intention | Description |
|---|---|
| `meteo_generale` | Demande météorologique générale |
| `meteo_locale` | Demande concernant une localité |
| `meteo_72h` | Prévision sur 72 heures |
| `navigation_cotiere` | Information destinée à la navigation côtière |
| `peche_artisanale` | Information relative à la pêche artisanale |
| `marine_nationale` | Information concernant la marine nationale |
| `historique` | Recherche d'informations historiques |
| `meteo_knowledge` | Connaissance météorologique générale |
| `greeting` | Salutation |
| `capabilities` | Question sur les capacités de l'assistant |
| `personalization` | Gestion de la personnalisation |
| `conversation` | Interaction conversationnelle |
| `out_of_scope` | Demande hors périmètre |
| `unknown` | Intention non déterminée |

### 9.3. Stratégie de classification

La classification s'appuie d'abord sur des mécanismes déterministes.

Lorsque les règles ne suffisent pas, un mécanisme sémantique local utilisant E5 peut intervenir.

Cette organisation permet de traiter rapidement les cas simples tout en disposant d'une solution de secours pour certaines formulations moins explicites.

### 9.4. Routage des requêtes

L'agent peut orienter les requêtes vers différents traitements :

| Route | Fonctionnement |
|---|---|
| `rag` | Recherche documentaire suivie d'une génération |
| `direct_llm` | Génération directe |
| `static` | Réponse prédéfinie |
| `clarify` | Demande de clarification |
| `out_of_scope` | Traitement d'une demande hors périmètre |

Les demandes opérationnelles nécessitant des bulletins doivent être orientées vers le RAG.

Les questions de connaissance météorologique générale peuvent être orientées vers la génération directe.

### 9.5. Orchestration avec LangGraph

L'agent utilise LangGraph pour organiser les étapes de traitement.

Les nœuds principaux sont :

- `contextualiser`
- `cas_speciaux`
- `classifier`
- `finaliser`

Le graphe permet de faire évoluer l'état de la requête et de décider de l'étape suivante selon le résultat de l'analyse.

### 9.6. Mémoire conversationnelle

L'agent utilise un mécanisme de sauvegarde d'état conversationnel avec `InMemorySaver`.

Ce mécanisme permet de conserver un contexte de conversation pendant l'exécution du système.

Cette mémoire est en mémoire du processus et ne doit pas être confondue avec une base de données persistante.

### 9.7. Point d'entrée

La fonction principale d'analyse est :

```python
analyze_query(
    query,
    thread_id="default",
    user_preferences=None
)
```

Elle reçoit la demande et les informations de contexte disponibles afin de déterminer le traitement adapté.

---

## 10. Génération des réponses

La génération est implémentée dans `generation.py`.

Ce module intervient après la décision de routage de l'agent et, dans le cas du RAG, après la recherche documentaire.

### 10.1. Responsabilités

- Préparation du contexte.
- Construction des prompts.
- Gestion des informations documentaires.
- Préparation des entrées multimodales.
- Personnalisation des réponses.
- Gestion du niveau de détail.
- Appel du modèle Gemini.
- Gestion des erreurs.

### 10.2. Modèle utilisé

Le modèle par défaut est :

```text
gemini-3.5-flash-lite
```

Le modèle peut être configuré à travers :

```text
GEMINI_MODEL
```

### 10.3. Modes de génération

Les modes de traitement comprennent :

| Mode | Description |
|---|---|
| `static` | Réponse prédéfinie |
| `direct_llm` | Génération sans récupération documentaire |
| `rag_text` | Génération à partir d'un contexte textuel |
| `rag_multimodal` | Génération à partir d'un contexte multimodal |
| `clarify` | Clarification de la demande |
| `out_of_scope` | Demande hors périmètre |

### 10.4. Profils utilisateurs

Le module prend en compte plusieurs profils :

- `grand_public`
- `agriculteur`
- `pecheur`
- `navigation`
- `aviation`
- `autorite`

La personnalisation vise à adapter la formulation et les informations mises en avant aux besoins du destinataire.

### 10.5. Niveaux de détail

Trois niveaux de détail sont prévus :

- `court`
- `normal`
- `detaille`

### 10.6. Fidélité au contexte documentaire

Les instructions de génération cherchent notamment à :

- Respecter les informations disponibles.
- Ne pas inventer de valeurs météorologiques.
- Respecter les dates et périodes de validité.
- Ne pas inventer de recommandations officielles.
- Signaler les informations manquantes.
- Adapter le vocabulaire au profil de l'utilisateur.

Le recours au RAG ne garantit toutefois pas l'absence totale d'erreurs de génération.

---

## 11. Traitement vocal

Le traitement vocal est implémenté dans `speech.py`.

Il permet de prendre en charge les messages audio et de produire des réponses vocales.

### 11.1. Speech-to-Text

Le Speech-to-Text transforme un message audio en texte.

Le texte obtenu peut ensuite être traité par le pipeline conversationnel habituel.

Modèle utilisé :

```text
gemini-3.5-transcribe
```

### 11.2. Text-to-Speech

Le Text-to-Speech transforme le texte de la réponse en audio.

Modèle utilisé :

```text
gemini-3.1-flash-tts-preview
```

### 11.3. Paramètres audio

| Paramètre | Valeur |
|---|---|
| Voix TTS | `Kore` |
| Fréquence d'échantillonnage | 24 kHz |
| Canaux | Mono |
| Encodage | PCM 16 bits |
| Conteneur de sortie | WAV |

### 11.4. Validation des fichiers audio

Le module vérifie notamment :

- Le type MIME.
- Le format du fichier.
- La taille.
- La validité des données reçues.

Il gère également les erreurs liées aux services externes, notamment les erreurs d'authentification, de disponibilité, de délai d'attente et de limitation d'utilisation.

### 11.5. Formats audio

Le module prend en charge plusieurs formats audio, notamment WAV, MP3, AAC, OGG, FLAC, M4A, OPUS et WEBM, selon les types MIME et alias configurés.

---

## 12. Pipeline d'orchestration

Le fichier `rag_pipeline.py` coordonne les différents composants du système.

Il constitue le point de passage entre l'analyse de la requête, la recherche documentaire, la génération et le traitement vocal.

### 12.1. Traitement d'une requête textuelle

La fonction `process_text_request()` suit les principales étapes suivantes :

1. Validation de la requête.
2. Analyse par l'agent.
3. Identification de la route.
4. Appel du Retriever si nécessaire.
5. Préparation des résultats documentaires.
6. Appel du module de génération.
7. Construction de la réponse.
8. Retour des informations de traitement.

### 12.2. Traitement d'une requête audio

La fonction `process_audio_request()` ajoute les opérations vocales :

1. Réception du fichier audio.
2. Validation du fichier.
3. Transcription STT.
4. Vérification du résultat de transcription.
5. Transmission du texte au pipeline conversationnel.
6. Génération de la réponse.
7. Synthèse vocale éventuelle.
8. Retour de la réponse.

### 12.3. Mesure des temps d'exécution

Le pipeline utilise `time.perf_counter()` pour mesurer les durées d'exécution.

Les temps peuvent être relevés pour les étapes suivantes :

- Agent.
- Retrieval.
- Generation.
- STT.
- TTS.
- Total.

Ces mesures permettent d'analyser les performances de chaque composant et celles du traitement global.

### 12.4. Fonctions principales

| Fonction | Description |
|---|---|
| `process_text_request()` | Traitement d'une demande textuelle |
| `process_audio_request()` | Traitement d'une demande vocale |
| `process_request()` | Point d'entrée global du pipeline |

---

## 13. API et intégration WhatsApp

Le backend expose ses services à travers FastAPI.

L'intégration WhatsApp permet aux utilisateurs d'interagir avec l'assistant à partir d'une interface de messagerie.

### 13.1. API FastAPI

L'API constitue la couche d'accès aux fonctionnalités du backend.

Elle permet notamment de gérer :

- Les requêtes conversationnelles.
- Les entrées audio.
- Les préférences utilisateurs.
- Les opérations de mise à jour documentaire.
- Les échanges avec les interfaces externes.

### 13.2. Documentation interactive

Après le démarrage du serveur, la documentation de l'API est accessible à :

```text
http://127.0.0.1:8000/docs
```

Le schéma OpenAPI est accessible à :

```text
http://127.0.0.1:8000/openapi.json
```

### 13.3. WhatsApp

L'intégration WhatsApp repose sur WhatsApp Cloud API.

Le mécanisme général comprend :

1. Réception d'un événement par webhook.
2. Identification du message.
3. Récupération du contenu textuel ou audio.
4. Transmission au backend.
5. Traitement par le pipeline.
6. Préparation de la réponse.
7. Envoi de la réponse via WhatsApp.

Les messages audio nécessitent un traitement supplémentaire de récupération et de transcription avant leur exploitation par l'agent.

---

## 14. Personnalisation

La personnalisation permet d'adapter les réponses aux besoins des utilisateurs.

Les profils pris en charge comprennent :

| Profil | Orientation |
|---|---|
| Grand public | Vulgarisation et compréhension générale |
| Agriculteur | Informations utiles aux activités agricoles |
| Pêcheur | Informations relatives à la pêche |
| Navigation | Informations liées à la navigation |
| Aviation | Informations adaptées au domaine aéronautique |
| Autorité | Présentation adaptée aux besoins institutionnels |

La personnalisation intervient dans la préparation du contexte et dans la formulation des réponses.

Elle ne doit pas modifier arbitrairement les données météorologiques provenant des documents.

---

## 15. Installation

### 15.1. Prérequis

- Python 3.11.
- Git.
- pip.
- Un environnement virtuel Python.
- Les accès nécessaires aux services externes.

### 15.2. Clonage du dépôt

```bash
git clone https://github.com/diaaicha/MeteoGPT_Backend.git
cd MeteoGPT_Backend
```

### 15.3. Création de l'environnement virtuel

Sous Windows :

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Sous Linux ou macOS :

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 15.4. Installation des dépendances

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Pour installer les dépendances de développement :

```bash
pip install -r requirements-dev.txt
```

---

## 16. Configuration

### 16.1. Variables d'environnement

La configuration des services externes doit être effectuée à travers les variables d'environnement.

Créer un fichier `.env` à partir du modèle `.env.example` lorsqu'il est disponible.

Les informations de configuration concernent notamment :

- Les identifiants d'accès à Gemini.
- Le modèle de génération.
- Les paramètres WhatsApp.
- Les informations nécessaires aux webhooks.
- Les paramètres propres à l'environnement d'exécution.

### 16.2. Protection des secrets

Le fichier `.env` contient des informations confidentielles.

Il ne doit jamais être ajouté au dépôt Git.

Ne jamais publier :

- Les clés API.
- Les jetons d'accès.
- Les secrets d'application.
- Les identifiants privés.
- Les informations d'authentification.

Le fichier `.env.example` doit contenir uniquement des valeurs fictives ou des emplacements à renseigner.

---

## 17. Démarrage du serveur

Depuis la racine du projet, exécuter :

```bash
python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

Le serveur est alors accessible localement à :

```text
http://127.0.0.1:8000
```

### 17.1. Vérification du service

Les ressources suivantes permettent de vérifier le fonctionnement de l'API :

| Ressource | URL |
|---|---|
| API | `http://127.0.0.1:8000` |
| Documentation | `http://127.0.0.1:8000/docs` |
| OpenAPI | `http://127.0.0.1:8000/openapi.json` |
| Health | `http://127.0.0.1:8000/health` |

---

## 18. Tests automatisés

Les tests automatisés sont exécutés avec Pytest.

### 18.1. Exécution

Pour exécuter les tests du backend :

```bash
python -m pytest backend/tests -v
```

### 18.2. Résultat de la campagne de tests

La campagne de tests exécutée a donné le résultat suivant :

```text
419 passed, 1 warning
```

Durée d'exécution observée :

```text
56.52 seconds
```

### 18.3. Couverture fonctionnelle

Les tests concernent notamment :

- L'agent conversationnel.
- La classification des intentions.
- Le routage.
- Le Retriever.
- La génération.
- Le pipeline RAG.
- Le traitement vocal.
- Les services de l'API.
- Les mécanismes de validation.
- La gestion des erreurs.

### 18.4. Avertissement observé

Un avertissement de dépréciation provenant d'une dépendance tierce a été observé lors de cette exécution.

Il ne remet pas en cause le résultat des tests réussis, mais reste à surveiller lors des futures mises à jour des dépendances.

---

## 19. Évaluation expérimentale

L'évaluation du système porte sur plusieurs composants.

### 19.1. Évaluation du Retriever

Le Retriever a été évalué à partir d'un jeu de 50 requêtes.

Le corpus utilisé comprenait :

| Élément | Quantité |
|---|---:|
| Chunks | 370 |
| Bulletins | 43 |
| Chunks textuels | 64 |
| Images de pages | 77 |
| Unités visuelles | 186 |
| Unités documentaires | 43 |

### 19.2. Métriques de recherche

#### Precision@K

La précision à K mesure la proportion de résultats pertinents parmi les K premiers résultats récupérés.

$$
Precision@K = \frac{\text{Nombre de résultats pertinents parmi les K premiers}}{K}
$$

#### Recall@K

Le rappel à K mesure la proportion des documents pertinents retrouvés parmi l'ensemble des documents pertinents attendus.

$$
Recall@K = \frac{\text{Nombre de documents pertinents retrouvés}}{\text{Nombre total de documents pertinents}}
$$

#### Mean Reciprocal Rank (MRR)

Le MRR mesure la position du premier résultat pertinent dans la liste des résultats récupérés.

$$
MRR = \frac{1}{N}\sum_{i=1}^{N}\frac{1}{rank_i}
$$

#### Hit Rate@K

Le Hit Rate@K mesure la proportion de requêtes pour lesquelles au moins un résultat pertinent figure parmi les K premiers résultats.

$$
HitRate@K = \frac{\text{Nombre de requêtes ayant au moins un résultat pertinent dans les K premiers}}{N}
$$
#### Effective Precision

Cette métrique est utilisée dans le protocole d'évaluation pour mesurer la pertinence effective des résultats récupérés selon les annotations retenues.

### 19.3. Résultats obtenus

| Métrique | Résultat |
|---|---:|
| Precision@10 | 0,2640 |
| Effective Precision | 0,4589 |
| Recall@10 | 0,7810 |
| MRR@10 | 0,6477 |
| Hit Rate@10 | 0,9600 |

Ces résultats montrent que le système retrouve au moins un résultat pertinent pour une grande majorité des requêtes du jeu d'évaluation.

Le rappel obtenu indique également qu'une proportion importante des éléments pertinents attendus est retrouvée dans les dix premiers résultats.

### 19.4. Évaluation de la latence du Retriever

La mesure de la latence a été effectuée indépendamment de la génération des réponses.

Le protocole comprend :

1. Une phase de préchauffage de 50 requêtes.
2. Trois répétitions de 50 requêtes.
3. Un total de 150 exécutions chronométrées.

Les statistiques étudiées comprennent :

- Moyenne.
- Médiane.
- Écart-type.
- Minimum.
- Maximum.
- P95.

La moyenne permet d'observer le temps moyen d'exécution.

La médiane limite l'influence des valeurs extrêmes.

L'écart-type mesure la dispersion des temps observés.

Le P95 indique le seuil en dessous duquel se situent 95 % des temps mesurés.

Ces mesures concernent le Retriever seul et ne doivent pas être confondues avec la latence totale de l'assistant.

### 19.5. Évaluation de l'agent

L'agent est évalué sur plusieurs aspects :

- Exactitude de la classification des intentions.
- Exactitude du choix des routes.
- Pertinence de la décision de recherche documentaire.
- Cohérence du traitement choisi.

Les résultats détaillés sont présentés dans le rapport de PFE.

### 19.6. Évaluation de la génération

La génération est examinée selon plusieurs critères :

- Cohérence avec les informations récupérées.
- Respect du contexte documentaire.
- Compréhensibilité des réponses.
- Adaptation au profil utilisateur.
- Respect des informations temporelles.
- Absence d'informations météorologiques inventées.

---

## 20. Limites du système

### 20.1. Dépendance à la qualité du corpus

La qualité des réponses dépend de la qualité et de la disponibilité des documents intégrés.

Un document incomplet, mal extrait ou contenant des métadonnées incorrectes peut affecter la pertinence de la recherche.

### 20.2. Limites de BM25

BM25 repose principalement sur les correspondances lexicales.

Il peut avoir des difficultés lorsque l'utilisateur emploie une formulation très différente de celle présente dans les documents.

### 20.3. Limites de la recherche sémantique

La proximité vectorielle ne garantit pas que deux contenus soient réellement équivalents du point de vue météorologique.

Une similarité sémantique élevée ne signifie pas nécessairement que le document répond correctement à la question.

### 20.4. Limites de la fusion RRF

La fusion des résultats améliore la complémentarité des méthodes de recherche, mais ne garantit pas une amélioration pour chaque requête.

Les résultats dépendent de la qualité des listes initiales et des paramètres de fusion.

### 20.5. Limites temporelles

La pertinence d'une réponse météorologique dépend fortement de la période de validité des documents.

Une mauvaise interprétation de la temporalité peut entraîner la récupération d'informations qui ne correspondent pas à la période demandée.

### 20.6. Limites du LLM

Un modèle de langage peut produire des formulations incorrectes ou des informations non justifiées.

L'architecture RAG réduit ce risque en fournissant un contexte documentaire, mais ne l'élimine pas totalement.

### 20.7. Dépendance aux services externes

Les services Gemini et WhatsApp dépendent de plateformes externes.

Leur disponibilité, leurs limites d'utilisation et leurs temps de réponse peuvent influencer les performances globales.

### 20.8. Mémoire conversationnelle

Le mécanisme `InMemorySaver` conserve les états conversationnels en mémoire du processus.

Il ne constitue pas à lui seul une solution de persistance durable entre différentes instances du backend.
---


## 21. Feuille de route et évolutions prévues

Le développement de XamMeteo ne se limite pas aux fonctionnalités actuellement implémentées. Plusieurs évolutions sont envisagées afin de transformer progressivement l'assistant en une solution météorologique personnalisée, géolocalisée et proactive.

Ces évolutions concernent principalement l'automatisation de l'actualisation des données, la personnalisation des parcours utilisateurs, le passage à une architecture agentique et l'amélioration de la reconnaissance géographique.

### 21.1. Automatisation complète de l'actualisation des données météorologiques

L'actualisation des données constitue un élément essentiel du fonctionnement de XamMeteo. Les informations météorologiques évoluent régulièrement et doivent être intégrées au système dès leur publication par l'ANACIM.

L'objectif est de mettre en place un mécanisme d'actualisation entièrement automatisé, synchronisé avec les horaires réels de publication des bulletins de l'ANACIM.

#### Fonctionnement envisagé

Le système devra :

1. Identifier les horaires habituels de publication des différentes catégories de bulletins.
2. Programmer automatiquement les vérifications en fonction de ces horaires.
3. Interroger la source de données de l'ANACIM à chaque échéance.
4. Détecter la disponibilité de nouvelles publications.
5. Identifier les documents déjà intégrés afin d'éviter les doublons.
6. Récupérer les nouveaux documents.
7. Lancer automatiquement leur traitement et leur extraction.
8. Actualiser les données documentaires et les index de recherche.
9. Rendre les nouvelles informations disponibles pour les requêtes des utilisateurs.
10. Enregistrer le résultat de chaque opération et signaler les éventuels échecs.

#### Principe d'architecture

```text
        HORAIRES DE PUBLICATION ANACIM
                    |
                    v
          PLANIFICATEUR AUTOMATIQUE
                    |
                    v
          VÉRIFICATION DE LA SOURCE
                    |
             +------+------+
             |             |
       Nouveau bulletin   Aucun nouveau
             |             |
             v             v
       Récupération       Attente de
       du document        la prochaine
             |            vérification
             v
       TRAITEMENT DOCUMENTAIRE
             |
             v
       EXTRACTION ET STRUCTURATION
             |
             v
       MISE À JOUR DU CORPUS
             |
             v
       ACTUALISATION DES INDEX
             |
             v
       DONNÉES DISPONIBLES
             |
             v
       XAMMETEO À JOUR
```

#### Points techniques à développer

- Mise en place d'un planificateur de tâches.
- Configuration des horaires de vérification selon les publications de l'ANACIM.
- Gestion du fuseau horaire `Africa/Dakar`.
- Détection des nouvelles versions de documents.
- Gestion des échecs et des tentatives de reprise.
- Journalisation des actualisations.
- Contrôle de la cohérence entre le corpus documentaire, BM25 et Qdrant.
- Mise à disposition d'un état de fraîcheur des données.

L'objectif final est que l'utilisateur n'ait plus besoin d'attendre une intervention manuelle pour que les nouvelles publications soient intégrées au système.

**Point important :** les horaires exacts devront être déterminés à partir des horaires de publication effectivement observés ou communiqués par l'ANACIM. Ils ne doivent pas être supposés à l'avance. Le système devra également prévoir une vérification complémentaire lorsque la publication n'est pas disponible à l'heure attendue.

### 21.2. Création de parcours personnalisés selon le profil utilisateur

La personnalisation actuelle constitue une première base. L'évolution envisagée consiste à dépasser la simple adaptation du texte pour construire un véritable parcours conversationnel adapté à chaque profil.

L'objectif est que chaque utilisateur accède directement aux informations qui correspondent à ses activités, à sa localisation et à ses besoins.

#### Profils concernés

| Profil | Informations et besoins prioritaires |
|---|---|
| Grand public | Conditions météorologiques, pluie, chaleur, vent et alertes |
| Agriculteur | Pluviométrie, périodes favorables aux activités agricoles et conditions météorologiques |
| Pêcheur | État de la mer, vent, houle et conditions de pêche |
| Navigation | Conditions maritimes et informations utiles à la navigation |
| Aviation | Informations météorologiques aéronautiques |
| Autorité | Synthèses météorologiques et informations utiles à la prise de décision |

#### Fonctionnement envisagé

Lors de son inscription ou de sa première interaction, l'utilisateur pourra renseigner certaines préférences :

- Son profil d'activité.
- Sa région.
- Son département.
- Sa commune.
- Son quartier, lorsque cette information est disponible.
- Les catégories d'informations qu'il souhaite recevoir.
- Ses préférences de notification.

Le système utilisera ces informations pour adapter :

1. Les informations présentées.
2. Les catégories documentaires recherchées.
3. Le niveau de détail des réponses.
4. Les recommandations de consultation.
5. Les alertes susceptibles de l'intéresser.
6. Le parcours conversationnel proposé.

La personnalisation devra être évolutive afin de permettre à l'utilisateur de modifier ses préférences à tout moment.

### 21.3. Évolution vers une architecture agentique et proactive

Une évolution importante consiste à faire passer XamMeteo d'un assistant principalement réactif à un assistant capable d'effectuer certaines actions de manière proactive.

Dans son fonctionnement actuel, l'utilisateur initie généralement l'échange en envoyant une question.

L'objectif futur est de permettre au système d'identifier certains événements météorologiques pertinents et d'initier lui-même une communication avec les utilisateurs concernés, sans attendre une nouvelle question de leur part.

#### Exemple d'utilisation

Lorsqu'un nouveau bulletin ou une alerte est publié par l'ANACIM, le système pourrait :

1. Détecter automatiquement la nouvelle publication.
2. Analyser son contenu.
3. Identifier les zones géographiques concernées.
4. Déterminer les profils d'utilisateurs susceptibles d'être concernés.
5. Vérifier les préférences et abonnements de ces utilisateurs.
6. Préparer un message adapté à chaque profil.
7. Envoyer une notification aux utilisateurs concernés.
8. Permettre à l'utilisateur de demander davantage d'informations.

#### Architecture proactive envisagée

```text
          NOUVELLE PUBLICATION ANACIM
                      |
                      v
             DÉTECTION AUTOMATIQUE
                      |
                      v
             ANALYSE DU CONTENU
                      |
                      v
          IDENTIFICATION DES ZONES
                      |
                      v
          ANALYSE DES UTILISATEURS
                      |
                      v
           FILTRAGE DES ABONNÉS
                      |
                      v
           AGENT DE NOTIFICATION
                      |
             +--------+--------+
             |                 |
       Personnalisation    Vérification
         du message        des préférences
             |                 |
             +--------+--------+
                      |
                      v
              ENVOI WHATSAPP
                      |
                      v
              UTILISATEUR
```

#### Capacités à développer

- Détection des nouvelles publications.
- Analyse automatique des bulletins et des alertes.
- Identification des événements nécessitant une notification.
- Association des alertes aux zones géographiques concernées.
- Sélection des utilisateurs concernés.
- Personnalisation des messages selon les profils.
- Gestion des abonnements et désabonnements.
- Gestion des préférences de notification.
- Historique des notifications envoyées.
- Gestion des erreurs d'envoi et des nouvelles tentatives.

#### Gestion des notifications

Le caractère proactif du système devra respecter les préférences des utilisateurs.

Les notifications devront être envoyées uniquement aux personnes ayant accepté de recevoir ce type de communication.

L'utilisateur devra pouvoir :

- Activer ou désactiver les notifications.
- Choisir les catégories d'alertes souhaitées.
- Définir ses zones d'intérêt.
- Modifier ses préférences.
- Se désabonner à tout moment.

Les messages devront également respecter les règles de la WhatsApp Business Platform, notamment les conditions applicables aux messages initiés par l'entreprise.

### 21.4. Reconnaissance géographique à plusieurs niveaux

Une autre évolution importante concerne l'amélioration de la compréhension géographique des requêtes.

Actuellement, les bulletins météorologiques peuvent présenter des informations à l'échelle régionale alors que les utilisateurs formulent souvent leurs demandes à une échelle beaucoup plus précise.

Par exemple, un utilisateur peut demander :

- Quel temps fera-t-il à Saint-Louis ?
- Quelles sont les prévisions pour la commune de Gandon ?
- Est-ce qu'il va pleuvoir à Pikine ?
- Quelles sont les conditions météorologiques dans mon quartier ?

Le système doit donc être capable de faire le lien entre les différentes échelles géographiques.

#### Niveaux géographiques à prendre en charge

```text
                 SÉNÉGAL
                    |
                  RÉGION
                    |
                DÉPARTEMENT
                    |
                  COMMUNE
                    |
                 QUARTIER
```

#### Problématique

Les bulletins de l'ANACIM ne fournissent pas nécessairement des prévisions à tous ces niveaux géographiques.

Ils peuvent notamment présenter des informations à l'échelle régionale.

Il serait donc incorrect de présenter automatiquement une information régionale comme une prévision spécifiquement établie pour un quartier.

#### Solution envisagée

Mettre en place un référentiel géographique permettant d'associer chaque localité à ses niveaux administratifs supérieurs.

Ce référentiel devra contenir notamment :

- Les régions.
- Les départements.
- Les communes.
- Les quartiers lorsque les données sont disponibles.
- Les relations entre les différentes localités.
- Les coordonnées géographiques lorsque celles-ci sont disponibles.

#### Fonctionnement envisagé

Lorsqu'un utilisateur mentionne un quartier, le système devra :

1. Reconnaître le nom de la localité.
2. Identifier son type géographique.
3. Retrouver la commune correspondante.
4. Identifier le département.
5. Déterminer la région de rattachement.
6. Rechercher les informations météorologiques disponibles pour cette zone.
7. Adapter la réponse au niveau de précision réellement disponible.

#### Exemple

```text
Requête utilisateur :
"Quel temps fera-t-il à Pikine ?"

Reconnaissance géographique :
Pikine
    |
    v
Identification de la commune
    |
    v
Identification du département
    |
    v
Identification de la région
    |
    v
Recherche du bulletin régional correspondant
    |
    v
Présentation de l'information disponible
```

Si les informations météorologiques sont uniquement disponibles à l'échelle régionale, l'assistant devra l'indiquer explicitement.

Il pourra ainsi expliquer que les informations consultées concernent la région de rattachement de la localité, sans prétendre disposer d'une prévision spécifique au quartier.

#### Composants à développer

- Référentiel géographique national.
- Base de correspondance entre localités et divisions administratives.
- Reconnaissance des noms de localités dans les requêtes.
- Gestion des variantes orthographiques et des noms alternatifs.
- Désambiguïsation des localités portant des noms similaires.
- Association entre les localités et les zones couvertes par les bulletins.
- Intégration des coordonnées géographiques.
- Gestion du niveau de précision des informations disponibles.

### 21.5. Articulation des évolutions

Ces évolutions sont complémentaires et pourront progressivement être intégrées dans une architecture commune.

| Évolution | Objectif principal | Résultat attendu |
|---|---|---|
| Actualisation automatique | Synchroniser le corpus avec les publications de l'ANACIM | Informations plus rapidement disponibles |
| Parcours personnalisés | Adapter l'expérience au profil de l'utilisateur | Réponses et contenus mieux ciblés |
| Architecture agentique | Détecter les événements et initier des actions | Notifications météorologiques proactives |
| Reconnaissance géographique | Comprendre les demandes à plusieurs échelles | Informations géographiques mieux contextualisées |

### 21.6. Priorisation indicative

Le développement pourra être organisé progressivement :

1. **Automatisation de l'actualisation :** fiabiliser la détection et l'intégration des nouvelles publications.
2. **Référentiel géographique :** construire les correspondances entre quartiers, communes, départements et régions.
3. **Parcours personnalisés :** enrichir les profils et les préférences des utilisateurs.
4. **Architecture agentique :** intégrer la détection d'événements et les notifications proactives.
5. **Évaluation :** mesurer la fiabilité, la pertinence géographique, la fraîcheur des informations et l'efficacité des notifications.

Cette feuille de route constitue une orientation pour les prochaines phases de développement. Les fonctionnalités décrites dans cette section ne sont pas toutes disponibles dans la version actuelle du backend.


---

## 22. Sécurité et bonnes pratiques

Les règles suivantes doivent être respectées :

- Ne jamais versionner le fichier `.env`.
- Ne jamais publier les clés API.
- Ne jamais publier les jetons WhatsApp.
- Utiliser les variables d'environnement.
- Contrôler les fichiers entrants.
- Vérifier les formats audio.
- Gérer les erreurs des services externes.
- Limiter l'exposition des informations sensibles dans les journaux.
- Ne pas intégrer de fichiers temporaires ou d'archives inutiles dans le dépôt.

### 22.1. Versionnement Git

Les fichiers sources et documentaires destinés au dépôt doivent être sélectionnés explicitement.

Éviter les commandes globales de staging lorsque le répertoire contient des fichiers temporaires, des archives ou des éléments confidentiels.

Exemple :

```bash
git status --short
git diff -- README.md
git add README.md
```

---

## 23. Perspectives d'amélioration

Plusieurs pistes peuvent être envisagées pour faire évoluer le système :

- Améliorer l'actualisation automatique du corpus.
- Renforcer la gestion des versions documentaires.
- Améliorer la qualité de l'extraction des informations visuelles.
- Enrichir les métadonnées.
- Améliorer le traitement des requêtes temporelles.
- Étendre les jeux de tests et d'évaluation.
- Renforcer l'évaluation de la fidélité des réponses.
- Améliorer la persistance du contexte conversationnel.
- Optimiser les temps de réponse.
- Étendre les capacités linguistiques et vocales.

Ces pistes constituent des possibilités d'évolution et ne doivent pas être interprétées comme des fonctionnalités déjà implémentées.

---

## 24. Contexte académique

Ce projet a été réalisé dans le cadre du Projet de Fin d'Études pour l'obtention du diplôme d'ingénieur en informatique à l'Institut Polytechnique de Saint-Louis (IPSL), Université Gaston Berger.

**Thème du projet :**

> Conception et développement d'un assistant conversationnel intelligent basé sur un LLM et une architecture RAG pour la vulgarisation des informations météorologiques de l'ANACIM.

**Organisme d'accueil :** Agence Nationale de l'Aviation Civile et de la Météorologie (ANACIM).

**Nom de la solution :** XamMeteo.

---

*Documentation technique du backend XamMeteo.*
