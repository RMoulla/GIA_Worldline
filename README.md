# GIA — Worldline

**7 et 8 décembre 2026 · À distance · Redha Moulla**

[Ouvrir le support de cours (PDF)](Support_GIA_Worldline.pdf)

## Travaux pratiques

| TP | Accès |
| --- | --- |
| Prompting | [Notebook](TP_Prompting.ipynb) · [Ouvrir dans Colab](https://colab.research.google.com/github/RMoulla/GIA_Worldline/blob/main/TP_Prompting.ipynb) |
| RAG — correction | [Notebook](TP_RAG_Correction.ipynb) · [Ouvrir dans Colab](https://colab.research.google.com/github/RMoulla/GIA_Worldline/blob/main/TP_RAG_Correction.ipynb) |
| Agent LLM — assistant e-commerce avec MCP | [Notebook](Copie_de_TP_Agent_LLM.ipynb) · [Ouvrir dans Colab](https://colab.research.google.com/github/RMoulla/GIA_Worldline/blob/main/Copie_de_TP_Agent_LLM.ipynb) |
| Gemma 4 — fine-tuning QLoRA sur MASSIVE | [Notebook](Gemma4_E2B_MASSIVE_FR_1000_QLoRA_T4.ipynb) · [Ouvrir dans Colab](https://colab.research.google.com/github/RMoulla/GIA_Worldline/blob/main/Gemma4_E2B_MASSIVE_FR_1000_QLoRA_T4.ipynb) |
| Gemma 4 — fusion de l’adaptateur et export GGUF | [Notebook](Fusion_Gemma4_MASSIVE_Colab.ipynb) · [Ouvrir dans Colab](https://colab.research.google.com/github/RMoulla/GIA_Worldline/blob/main/Fusion_Gemma4_MASSIVE_Colab.ipynb) |

## Démarrer

Pour les exercices de la session, utilisez **M’GPT**, l’outil autorisé chez Worldline. Les notebooks RAG, agent et Gemma ainsi que le workflow n8n sont des compléments pédagogiques : leur exécution nécessite un environnement autorisé pour les outils et services concernés.

Dans Colab, choisissez **Fichier → Enregistrer une copie dans Drive** pour travailler sur votre propre copie. Exécutez les cellules de haut en bas. Pour télécharger un PDF ou un CSV sur GitHub, ouvrez le fichier puis cliquez sur **Download raw file**.

- **Prompting** : copiez les consignes dans M’GPT. Le TP comprend notamment l’exercice de few-shot prompting à partir de trois textes. Le notebook ne contient pas de code à exécuter. Pour l’exercice 4, joignez [selogerdata.csv](selogerdata.csv).
- **RAG** : téléchargez le [PDF de la session](Support_GIA_Worldline.pdf) et importez-le dans les fichiers de la session Colab **sans le renommer**. Lancez l’extraction, la recherche de passages puis la génération.
- **Agent MCP** : téléchargez [products.csv](products.csv) et importez-le quand Colab le demande. Une fois l’agent prêt, essayez de chercher un produit, de l’ajouter au panier, puis d’afficher le panier. Il s’agit d’une simulation, sans achat.
- **Gemma 4** : utilisez un **GPU T4**. Exécutez d’abord le fine-tuning et téléchargez l’archive de résultats. Importez-la dans le second notebook pour fusionner l’adaptateur et produire un GGUF pour Ollama. Le [script de prédiction](predict_gemma4_massive.py) permet de réutiliser l’adaptateur.

Pour le **RAG** et l’**agent** : ouvrez **deux sessions Colab distinctes** (les versions des bibliothèques diffèrent). Un CPU suffit. Ajoutez votre clé `OPENAI_API_KEY` dans les **Secrets** de Colab et autorisez le notebook à y accéder. N’inscrivez jamais votre clé dans une cellule. Les appels API peuvent être facturés.

## Autres ressources

- [Skill : du besoin aux spécifications](.github/skills/besoin-vers-specification/SKILL.md)
- [Skill : conception d’interfaces](.github/skills/frontend-design/SKILL.md)
- [Workflow n8n : audit de user stories](Audit_User_Story.json) : importez le fichier dans n8n, puis configurez vos identifiants OpenAI dans le nœud **Appel API LLM**.
- [Données de désabonnement client](customer_churn.csv)
