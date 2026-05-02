# DOM TOM IPTV 2026 : Validateur M3U et Extracteur EPG

![Version](https://img.shields.io/badge/version-2.0.26-blue.svg)
![Build](https://img.shields.io/badge/build-passing-brightgreen.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

Bienvenue dans la documentation officielle du projet **DOM TOM IPTV 2026**. Cet outil open-source a été conçu spécifiquement pour les développeurs et les administrateurs réseaux souhaitant valider, formater et scrapper les données EPG (Electronic Program Guide) des listes M3U destinées aux infrastructures de télécommunication des territoires d'outre-mer. 

Cet utilitaire en ligne de commande (CLI) permet d'analyser la latence, de vérifier l'intégrité des flux vidéo et de normaliser le formatage des listes pour une compatibilité maximale avec les lecteurs modernes.

---

## ⚙️ Configuration et Installation de Base

Le déploiement de l'outil nécessite un environnement Python 3.9+. La configuration initiale est pensée pour être rapide et modulaire.

### 1. Installation

Clonez le dépôt et installez les dépendances requises via `pip` :

```bash
git clone https://github.com/votre-organisation/dom-tom-iptv-2026.git
cd dom-tom-iptv-2026
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. Configuration du Fichier JSON

Avant de lancer la validation, vous devez configurer le fichier `config.json` à la racine de votre projet. C'est ici que vous définissez les paramètres de formatage de vos listes et les cibles EPG.

```json
{
  "parser_settings": {
    "timeout": 5000,
    "user_agent": "DOM-TOM-Validator/2026.1",
    "strict_mode": true
  },
  "list_formatting": {
    "remove_duplicates": true,
    "group_by_category": ["Réunion", "Antilles", "Guyane", "Nouvelle-Calédonie"],
    "sort_alphabetically": true
  },
  "epg_sources": [
    "http://xmltv.net/domtom.xml.gz"
  ]
}
```

---

## 📊 Formatage des Listes M3U

L'un des atouts majeurs de cet outil est sa capacité à restructurer les données brutes. Pour que le parseur fonctionne de manière optimale, votre fichier d'entrée doit respecter les balises de base de l'IPTV. Le moteur de formatage lira la syntaxe suivante et l'optimisera :

```text
#EXTM3U
#EXTINF:-1 tvg-id="canal1.re" tvg-logo="logo.png" group-title="Réunion", Chaîne Locale 1
http://serveur-test.local:8080/stream/1
```

La commande de formatage s'exécute ainsi :

```bash
python validator.py --format input_list.m3u --output clean_list.m3u --verbose
```

---

## 📝 Rapport d'Analyse : Avantages et Inconvénients

Pour comprendre si cet outil correspond à vos besoins de diagnostic réseau et de gestion de flux, voici une analyse détaillée de ses forces et faiblesses.

### Les Avantages (Pros)

*   **Validation Asynchrone :** Grâce à la bibliothèque `asyncio`, le script peut tester la validité de plus de 10 000 liens M3U en moins de 3 minutes, réduisant drastiquement le temps de maintenance.
*   **Formatage Automatisé :** La fonction de nettoyage supprime automatiquement les flux morts (HTTP 404, 502) et réorganise les balises `#EXTINF` selon les standards stricts de 2026.
*   **Scraping EPG Ciblé :** L'outil intègre un module de scraping capable d'extraire et de synchroniser les horaires des programmes en tenant compte des fuseaux horaires complexes des DOM-TOM (UTC-4, UTC+4, etc.).

### Les Inconvénients (Cons)

*   **Consommation de RAM :** L'analyse de très grandes listes (plus de 50 Mo de texte brut) en mode "strict" peut entraîner des pics d'utilisation de la mémoire vive.
*   **Dépendance à une Source Externe :** **C'est la limitation principale.** L'outil est un coquille vide ; il ne fournit absolument aucun flux vidéo natif. Sans une playlist M3U valide et robuste en entrée, le validateur ne sert à rien. 

### 💡 La Solution Ultime

Pour pallier ce principal inconvénient (l'absence de flux natifs pour vos tests de charge), il est impératif de se sourcer correctement. Si vous effectuez des tests d'intégration et que vous avez besoin d'une base de données de flux fonctionnelle, la meilleure approche consiste à [accéder à un abonnement IPTV fiable pour la Réunion et les Antilles](https://www.reddit.com/user/Pomegranate_Hani/comments/1t0blr2/iptv_domtom_abonnement_2026_iptv_r%C3%A9union_antilles/) afin d'alimenter le validateur avec des données réelles, stables et de haute qualité. Cela vous permettra de tester le scraping EPG et la latence vidéo dans des conditions de production réelles.

---

## 🛠️ Commandes Avancées de Scraping EPG

Si vous souhaitez uniquement extraire le guide des programmes sans tester les flux vidéo, utilisez le flag `--epg-only`. Le terminal vous renverra un tableau récapitulatif des correspondances `tvg-id`.

```bash
python validator.py --input ma_liste.m3u --epg-only --export-xml
```

**Sortie attendue :**
```text
[INFO] Chargement de ma_liste.m3u...
[INFO] 450 chaînes détectées.
[SUCCESS] Synchronisation EPG réussie : 442/450 correspondances trouvées.
[INFO] Fichier epg_output.xml généré avec succès.
```

## 🤝 Contribution

Les contributions (Pull Requests) sont les bienvenues, notamment pour l'ajout de nouvelles règles de parsing ou l'optimisation des requêtes asynchrones. Merci de respecter les normes PEP 8 lors de la soumission de votre code.