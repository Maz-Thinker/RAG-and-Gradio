RAG Document QA avec LLM, ChromaDB et Gradio
Description

Ce projet implémente un système RAG (Retrieval-Augmented Generation) qui permet de poser des questions sur un document et d'obtenir des réponses précises en utilisant un LLM (ex: Google Gemini) et une base vectorielle (ChromaDB). L’interface utilisateur est réalisée avec Gradio pour un accès facile via navigateur.

Fonctionnalités principales :

Chargement et traitement de documents (PDF, TXT, etc.).

Découpage des documents en chunks avec gestion du chunk_overlap.

Génération d’embeddings pour indexation dans ChromaDB.

Recherche vectorielle pour récupérer les parties pertinentes du document.

Réponse contextuelle avec un LLM basé sur le contenu trouvé.

Interface web interactive via Gradio.


