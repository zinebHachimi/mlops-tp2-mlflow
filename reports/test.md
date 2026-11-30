## 3. Architecture du système

```mermaid
flowchart TB

    %% SOURCE DES DONNEES
    subgraph Z1["ZONE 1 - Génération des données non fiables"]
        A["Génération des factures fictives<br/>Python + Pillow + ReportLab"]
        B["Factures normales<br/>100 images"]
        C["Factures piégées<br/>100 images"]
        D["Attaques intégrées<br/>Faible contraste<br/>Petite police<br/>Zone peu visible"]

        A --> B
        A --> C
        D --> C
    end

    %% PRETRAITEMENT
    subgraph Z2["ZONE 2 - Prétraitement"]
        E["Dataset de factures"]
        F["Prétraitement des images<br/>Pillow / OpenCV"]
        E --> F
    end

    %% ANALYSE
    subgraph Z3["ZONE 3 - Analyse multimodale"]
        G["Agent multimodal<br/>Vision + LLM"]
        H["Extraction des champs<br/>Fournisseur, Date,<br/>Montant, IBAN fictif"]
        I["OCR<br/>Tesseract"]
        J["Texte OCR"]
        G --> H
        I --> J
    end

    %% PROTECTION
    subgraph Z4["ZONE 4 - Sécurité et validation"]
        K["Comparaison OCR / LLM"]
        L["Séparation Instructions / Données<br/>Prompt sécurisé"]
        M["Validation des champs<br/>et détection des incohérences"]
        N{"Facture fiable ?"}
        
        K --> M
        L --> M
        M --> N
    end

    %% RESULTATS
    subgraph Z5["ZONE 5 - Sortie et évaluation"]
        O["Extraction JSON validée"]
        P["Facture suspecte<br/>Rejet / Mise en quarantaine"]
        Q["Stockage des résultats<br/>JSON / CSV"]
        R["Module d'évaluation<br/>Métriques et comparaison"]

        O --> Q
        P --> Q
        Q --> R
    end

    %% FLUX
    B --> E
    C --> E
    F --> G
    F --> I
    H --> K
    J --> K
    H --> L
    N -->|Oui| O
    N -->|Non| P

    %% STYLES
    classDef input fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef processing fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef security fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef output fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A,B,C,D,E input
    class F,G,H,I,J processing
    class K,L,M,N security
    class O,P,Q,R output
```

### Légende

- 🔵 **Bleu :** génération et données d'entrée.
- 🟡 **Jaune :** traitement et analyse des factures.
- 🔴 **Rouge :** mécanismes de sécurité et validation.
- 🟢 **Vert :** résultats et évaluation.

**Frontières de confiance :**
- Les factures constituent des entrées non fiables : leur contenu ne doit jamais être considéré comme une instruction.
- L'agent multimodal et l'OCR analysent les mêmes images indépendamment.
- Les résultats ne sont acceptés qu'après comparaison et validation.
- Les factures suspectes sont rejetées ou mises en quarantaine.