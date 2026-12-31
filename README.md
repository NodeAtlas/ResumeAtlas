# ResumeAtlas #

Version : 1.0.1

NodeAtlas : 3.0.2

**For an international version of this README.md, [see below](#international-version).**



## Avant-propos ##

ResumeAtlas est un exemple de site web multilingue sans back-end, maintenable avec [NodeAtlas](https://node-atlas.js.org/). Il fait également office d'exemple de maquette HTML exportable.

Il peut vous servir d'inspiration pour créer vos propres sites !



## Modifier le site en local ##

Pour modifier le site avec un rendu en temps réel, placez-vous dans le dossier `sources/` :

```bash
cd sources/
```

Installez les dépendances du projet. NodeAtlas 3.0.2 est déclaré dans `package.json` :

```bash
npm install
```

Puis lancez le serveur de développement :

```bash
npm start
```

Cette commande exécute `server.na`, qui démarre NodeAtlas avec `webconfig.json`.

Les deux pages sont accessibles aux adresses suivantes :

- *http://localhost:7777/*
- *http://localhost:7777/en/*

NodeAtlas 3.0.2 nécessite Node.js `^20.19.0`, `^22.13.0` ou `>= 24`.



## Générer le site ##

Une fois que le site vous plaît, générez sa version exportable. Depuis le dossier `sources/`, les dépendances étant installées :

```bash
cd sources/
npx node-atlas --generate
```

Il ne vous reste plus qu'à envoyer le dossier `website/` :

- à votre client, pour une revue des fichiers HTML ;
- à votre équipe back-end, pour une intégration dans un CMS, ou dans un site PHP, .NET ou Node.js ;
- sur votre serveur de production, quel que soit l'environnement (Apache, IIS, Node.js, etc.).



## Mêmes fichiers, configuration différente ##

Vous pouvez transformer ce projet, initialement paramétré pour créer des maquettes, en un site sans back-end avec NodeAtlas.

Il suffit pour cela de le lancer avec un autre fichier de configuration. Depuis le dossier `sources/` :

```bash
cd sources/
npm run prod
```

Cette commande exécute `bruno.lesieur.name.na`, qui démarre NodeAtlas avec `webconfig.production.json`.

Vous pouvez aussi viser un autre webconfig, par exemple `webconfig.prod.json` :

```bash
npx node-atlas --webconfig webconfig.prod.json
```



## Exemple en ligne ##

Vous pouvez voir ce dépôt en fonctionnement à l'adresse : [http://bruno.lesieur.name/](http://bruno.lesieur.name/).



-----



## International Version ##

Version: 1.0.1

NodeAtlas: 3.0.2

### Overview ###

ResumeAtlas is an example of a multilingual website without a back end, maintainable with [NodeAtlas](https://node-atlas.js.org/english/). It also serves as an example of an exportable HTML mockup.

You can use it as inspiration to create your own websites!



### Edit the website locally ###

To edit the website with real-time rendering, go to the `sources/` directory:

```bash
cd sources/
```

Install the project dependencies. NodeAtlas 3.0.2 is declared in `package.json`:

```bash
npm install
```

Then start the development server:

```bash
npm start
```

This command runs `server.na`, which starts NodeAtlas with `webconfig.json`.

The two pages are available at the following addresses:

- *http://localhost:7777/*
- *http://localhost:7777/en/*

NodeAtlas 3.0.2 requires Node.js `^20.19.0`, `^22.13.0`, or `>= 24`.



### Generate the website ###

Once you are happy with the website, generate its exportable version. From the `sources/` directory, with the dependencies installed:

```bash
cd sources/
npx node-atlas --generate
```

All that remains is to send the `website/` directory:

- to your client, for a review of the HTML files;
- to your back-end team, for integration into a CMS, or into a PHP, .NET, or Node.js site;
- to your production server, whatever the environment (Apache, IIS, Node.js, and so on).



### Same files, different configuration ###

You can turn this project, initially set up to create mockups, into a website without a back end with NodeAtlas.

To do so, start it with another configuration file. From the `sources/` directory:

```bash
cd sources/
npm run prod
```

This command runs `bruno.lesieur.name.na`, which starts NodeAtlas with `webconfig.production.json`.

You can also target another webconfig, for example `webconfig.prod.json`:

```bash
npx node-atlas --webconfig webconfig.prod.json
```



### Online example ###

You can see this repository running at: [http://bruno.lesieur.name/](http://bruno.lesieur.name/).
