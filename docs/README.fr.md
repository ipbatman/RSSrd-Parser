# RSSrd Parser Studio

[English](../README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [فارسی](README.fa.md) · **Français** · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [Italiano](README.it.md) · [日本語](README.ja.md)  
[한국어](README.ko.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

![Icône de RSSrd Parser Studio](../icons/icon-128.png)

**Éditeur visuel de modèles d’extraction d’articles pour [RSSrd](https://github.com/ipbatman/RSSrd).**

Parser Studio aide à configurer le traitement des pages web de ressources particulières sans examiner manuellement le HTML. L’utilisateur sélectionne le conteneur de l’article, marque les blocs indésirables, vérifie le résultat et exporte les règles en JSON. RSSrd utilise ce modèle lors du chargement du texte intégral des articles du site correspondant.

L’extension fonctionne dans Google Chrome et Microsoft Edge sur la base de Manifest V3. Aucun serveur séparé n’est nécessaire.

## Fonctionnalités

- Sélection visuelle du corps de l’article et des éléments à exclure.
- Navigation entre les éléments HTML parents et enfants.
- Génération automatique de sélecteurs CSS en tenant compte du contexte des éléments parents.
- Modification manuelle des sélecteurs.
- Diagnostic du nombre de correspondances et aperçu du contenu des conteneurs trouvés.
- Affinement des sélecteurs trop larges.
- Détection des conflits entre les conteneurs sélectionnés et les éléments ancêtres exclus.
- Aperçu du texte à partir du DOM actuel et séparément du HTML source.
- Enregistrement local des brouillons pour chaque domaine.
- Importation et exportation des modèles au format JSON v1.

## Installation

**Version actuelle : 0.2.0.**

1. Décompressez l’archive `RSSrd-Parser-Studio-v0.2.0.zip` dans un dossier séparé. L’archive contient uniquement l’extension de navigateur, sans l’application Android RSSrd.
2. Ouvrez la page de gestion des extensions :
   - Chrome: `chrome://extensions`;
   - Edge: `edge://extensions`.
3. Activez le **Mode développeur**.
4. Cliquez sur **Charger l’extension non empaquetée**.
5. Sélectionnez le dossier `parser-studio` contenant le fichier `manifest.json`.
6. Si nécessaire, épinglez l’icône de RSSrd Parser Studio dans la barre du navigateur.

Pour mettre à jour, remplacez les fichiers de l’extension installée par la nouvelle version, cliquez sur le bouton de rechargement de l’extension et actualisez la page web ouverte.

Aucune publication dans la boutique officielle d’extensions n’est encore disponible.

## Création d’un modèle

### 1. Ouvrez un article

Accédez à la page de publication de la ressource souhaitée et cliquez sur l’icône de Parser Studio. L’éditeur apparaît par-dessus la page ouverte. Un nouveau clic sur l’icône ou sur le bouton de fermeture désactive l’éditeur.

### 2. Configurez le champ d’application

Indiquez le nom du modèle, les domaines et le motif du chemin URL.

| Champ | Exemple | Utilité |
| --- | --- | --- |
| Nom | Smart-Lab | Nom du modèle |
| Domaines | `smart-lab.ru` | Noms d’hôtes exacts |
| Motif d’adresse | `/blog/news/*` | Section du site à laquelle la règle s’applique |

Le motif `/*` couvre tous les chemins du site. Si la ressource utilise des mises en page différentes pour les actualités et les critiques, créez des fichiers de modèles distincts pour ces sections.

### 3. Sélectionnez le corps de l’article

1. Cliquez sur **+ Corps de l’article**.
2. Survolez le texte principal et cliquez sur l’élément souhaité.
3. Si nécessaire, utilisez les boutons **↑ Parent** et **↓ Enfant** pour préciser les limites du bloc.
4. Cliquez sur **Ajouter**.

L’extension génère un sélecteur CSS et l’insère dans le champ « Corps de l’article ». Vous pouvez sélectionner plusieurs conteneurs ; les correspondances imbriquées ne doivent pas dupliquer le texte.

### 4. Excluez les blocs indésirables

Cliquez sur **− Exclusion**, sélectionnez un bloc publicitaire, des recommandations, un formulaire de connexion ou un autre élément indésirable, puis cliquez sur **Ajouter**.

Répétez l’action pour les autres blocs. Vous pouvez également saisir manuellement des sélecteurs CSS, un par ligne.

| Sélecteur | Ce qu’il sélectionne |
| --- | --- |
| `.advertisement` | Éléments de classe advertisement |
| `#login-form` | Élément d’identifiant login-form |
| `form[action="/login/"]` | Formulaires avec l’attribut action indiqué |
| `div.topic > div.content` | Conteneur content directement dans topic |

Les exclusions s’appliquent au contenu sélectionné. Si l’élément exclu est un ancêtre du conteneur sélectionné, l’éditeur propose d’affiner la sélection pour assurer la compatibilité avec RSSrd.

### 5. Vérifiez les sélecteurs

Dans la section **Vérification des sélecteurs**, l’éditeur affiche :

- le nombre de correspondances de chaque sélecteur ;
- les conteneurs trouvés et des extraits de leur texte ;
- les conteneurs inclus et exclus ;
- les exclusions qui recoupent le corps de l’article ;
- les conflits de compatibilité.

Si un sélecteur trouve plusieurs blocs, utilisez le bouton **Conserver uniquement ce bloc** à côté du conteneur souhaité. L’éditeur tente de trouver un sélecteur plus précis.

En cas de conflit d’exclusion d’un ancêtre, affinez le sélecteur du corps de l’article ou cliquez sur **Exclure directement le conteneur**. L’exportation est bloquée tant que le conflit n’est pas résolu.

### 6. Vérifiez le résultat

Cliquez sur **Aperçu** pour voir le texte extrait du DOM actuel de la page.

Cliquez ensuite sur **HTML source**. L’extension tente de recharger la page sans transmettre d’identifiants et de vérifier les sélecteurs sur le HTML obtenu sans exécuter JavaScript.

Cela est particulièrement important pour les sites à mise en page dynamique : certains éléments existent dans le navigateur, mais sont absents du HTML reçu par RSSrd.

Vérifiez le modèle sur plusieurs publications de la ressource. Le brouillon est enregistré localement pour le domaine actuel.

### 7. Exportez le JSON

Cliquez sur **Exporter le JSON**. Le navigateur télécharge un fichier tel que `smart-lab.ru.rssrd.json`.

L’éditeur bloque l’exportation s’il détecte un conflit d’exclusion d’un ancêtre, un résultat vide sur la page actuelle ou une absence de texte dans le HTML source déjà vérifié. En présence de plusieurs conteneurs résultants, l’extension demande de confirmer l’exportation.

Pour modifier un modèle créé précédemment, cliquez sur **Importer le JSON** et sélectionnez un fichier contenant une règle au format v1.

## Application du modèle dans RSSrd

Dans une version de RSSrd prenant en charge les modèles personnalisés :

1. Transférez le fichier JSON sur l’appareil Android.
2. Ouvrez **Paramètres → Modèles d’analyse**.
3. Sélectionnez **Importer le JSON**.
4. Indiquez le fichier et rechargez le texte intégral de l’article si cette fonctionnalité est disponible dans votre version de l’application.

RSSrd compare le domaine et le chemin de l’article aux règles des modèles, extrait les conteneurs sélectionnés et supprime les éléments exclus. En l’absence de règle appropriée ou de résultat exploitable, l’application peut utiliser l’analyseur automatique intégré.

> Parser Studio ne remplace pas RSSrd et ne modifie pas les flux RSS eux-mêmes. L’utilisation du JSON nécessite une version de RSSrd prenant en charge le format de modèles v1. La disponibilité des fonctions de nouvelle analyse, de sauvegarde et de gestion des modèles dépend de la version de l’application Android.

## Format JSON v1

Exemple de modèle pour Smart-Lab :

```json
{
  "version": 1,
  "name": "smart-lab.ru",
  "hosts": ["smart-lab.ru"],
  "rules": [
    {
      "path": "/*",
      "body": ["div.topic > div.content"],
      "exclude": [
        "div.lock-card",
        "div.login-popup",
        "#login-form"
      ]
    }
  ]
}
```

| Champ | Type | Utilité |
| --- | --- | --- |
| `version` | Nombre | Version du format, actuellement 1 |
| `name` | Chaîne | Nom du modèle |
| `hosts` | Tableau de chaînes | Noms d’hôtes autorisés |
| `rules` | Tableau d’objets | Règles pour les sections du site |
| `rules[].path` | Chaîne | Motif du chemin URL |
| `rules[].body` | Tableau de chaînes | Sélecteurs CSS du contenu |
| `rules[].exclude` | Tableau de chaînes | Sélecteurs CSS d’exclusion, peut être vide |

Les domaines doivent correspondre exactement. Le caractère `*` dans le motif du chemin correspond à toute séquence de caractères. Les paramètres de requête et le fragment URL ne font pas partie du motif.

Dans l’éditeur actuel, il est possible d’importer et d’exporter une règle à la fois. JSON v1 autorise plusieurs règles, mais l’éditeur n’écrase pas un fichier contenant plusieurs règles : il refuse cette importation sans perte de données.

Exemples :

- [Exemple général](example.rssrd.json)
- [Modèle Smart-Lab](smart-lab.example.rssrd.json)

## Résolution des problèmes courants

### Un formulaire de connexion apparaît dans l’article

Sur Smart-Lab, le sélecteur général `div.content` correspond à la fois au corps de l’article et au bloc de connexion.

Utilisez un sélecteur plus précis :

```css
div.topic > div.content
```

Dans la section de diagnostic, vous pouvez voir les deux correspondances et conserver le conteneur souhaité. L’exclusion supplémentaire `#login-form` n’est utile que lorsque le bloc correspondant recoupe réellement le corps de l’article sélectionné.

### Le texte est présent dans le navigateur, mais RSSrd ne le reçoit pas

Vérifiez le HTML source. Si la publication se charge via JavaScript ou nécessite une authentification, la structure du HTML accessible à RSSrd peut différer du DOM du navigateur. Le modèle n’exécute pas JavaScript et ne donne pas accès au contenu restreint.

## Vérification sur VirusTotal

Au 31 décembre 2026, aucun des 65 moteurs d’analyse n’a signalé le fichier comme malveillant (0/65).

- [VirusTotal – 0/65](https://www.virustotal.com/gui/file/066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a?nocache=1)
- ZIP: `RSSrd-Parser-v0.3.0.zip` · 60 407 octets
- SHA-256: `066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a`