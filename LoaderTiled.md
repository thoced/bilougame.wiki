Class de chargement des fichiers (JSON) du logiciel de level design 2d Tiled.

Cette class permet d'ouvrir et lire un fichier Json exporté par l'application Tiled.

La class gère actuellement le chargement de plusieurs layers (tiles et objects)

# LoaderTiled

## Comment l'utiliser ?

`LoaderTiled lTiled = new LoaderTiled();

// inputStream étant le fichier JSON chargé

lTiled.Load(inputStream);`


