## Curl
Curl : ce qu'utilise le terminal pour aller chercher une page web.
>     test : curl + page web

On peut aussi faire la même chose pour un script, par ex. pour installer une application. Exemple :

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

1. il met le script ds variable (langage bash)
2. ensuite on dit à ruby : va executer `-e` ce qu'il y a dedans
3. exécution du script

## Homebrew 
Homebrew est un "package manager".
