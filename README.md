# 📝 Projet Traitement du Texte & Analyse de Sentiment (NLP)
Ce projet explore les concepts fondamentaux du traitement du langage naturel (**NLP - Natural Language Processing**). L'objectif est d'analyser le sentiment (positif ou négatif) de critiques de films issues de la base de données internationale **IMDb** en utilisant un modèle d'I.A. de type Transformer (**DistilBERT**), tout en découvrant les coulisses de la préparation du texte (*tokenisation*).

---

## 🛠️ Fonctionnement du Pipeline Textuel

Le projet se découpe en trois grandes étapes logiques :


```

[ Phrase en texte brut ]
│
▼

1. Le Tokenizer ───────> Découpe le texte en morceaux (Tokens) et les convertit en IDs numériques.
│
▼
[ Liste d'IDs de tokens ]
│
▼
2. Le Modèle (LLM) ────> Analyse les relations mathématiques entre les mots (DistilBERT).
│
▼
3. Classification ─────> Calcule le score de confiance et attribue le label (POSITIF / NÉGATIF).

```

### Outils et Modèles utilisés :
1. **Dataset IMDb (Stanford NLP) :** Un ensemble de données standard de l'industrie contenant des milliers de critiques de films annotées à la main par des humains (0 pour négatif, 1 pour positif).
2. **DistilBERT (`distilbert-base-uncased-finetuned-sst-2-english`) :** Une version allégée, plus rapide et optimisée de BERT, pré-entraînée spécifiquement pour la classification binaire de sentiments.
3. **Pipeline Hugging Face :** Utilisation de l'abstraction `pipeline("sentiment-analysis")` pour orchestrer le tokenizer et le modèle de manière transparente.

---

## 🔍 Focus Technique : La Tokenisation

L'exercice met en lumière comment une machine "lit" le langage humain. Avant de comprendre le sens d'une phrase, le script démontre le passage de la chaîne de caractères à la représentation matricielle :

* **Texte d'origine :** `"I loved this movie, it was exquisite!"`
* **Étape 1 (Tokens) :** `['i', 'loved', 'this', 'movie', ',', 'it', 'was', 'exquisite', '!']`
* **Étape 2 (IDs numériques) :** `[1045, 3866, 2023, 3185, 1010, 2009, 2001, 26174, 999]`

C'est cette liste d'IDs numériques qui est injectée dans les couches de neurones du Transformer.

---

## 📁 Structure du Dépôt

* `Text.ipynb` : Le notebook contenant le code source complet, l'exploration du dataset IMDb, les tests et l'affichage des coulisses de la tokenisation.
* `README.md` : Documentation du projet (ce fichier).
* `requirements.txt` : Liste des dépendances Python requises pour exécuter le projet.

---

## 🚀 Installation et Utilisation

### Prérequis
Le projet s'exécute sur n'importe quel environnement Python ou sur **Google Colab**. L'utilisation d'un GPU accélère l'analyse, mais DistilBERT étant très léger, le code s'exécute aussi très rapidement sur CPU.

### Dépendances requises
Ajoutez ces bibliothèques à votre environnement ou exécutez la première cellule du notebook :
```bash
pip install transformers datasets accelerate

```

### Mode d'emploi

1. Lancez les cellules du notebook `Text.ipynb`.
2. Le script télécharge automatiquement le dataset IMDb et le modèle DistilBERT.
3. Le programme sélectionne ensuite **3 critiques au hasard** dans le jeu de test pour comparer le verdict de l'I.A. avec le vrai sentiment humain.
4. La dernière section affiche visuellement la décomposition d'une phrase à travers le Tokenizer officiel.

---

## 💡 Concepts Clés Appris

* **Manipulation de Datasets Hugging Face :** Charger, inspecter et indexer un jeu de données textuel volumineux.
* **Tokenisation & Vocabulaire :** Comprendre la transformation du texte brut en jetons textuels puis en identifiants numériques (Input IDs).
* **Analyse de Sentiment (Classification Textuelle) :** Utiliser des modèles de Transformers spécialisés et interpréter les scores de confiance probabilistes renvoyés par l'I.A.