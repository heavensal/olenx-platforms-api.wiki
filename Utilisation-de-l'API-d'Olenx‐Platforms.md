# Bienvenue sur l'API de Olenx-Platforms !

L'objectif est de t'expliquer comment consommer l'api pour l'afficher en frontend.

## Les routes et leurs endpoints
Il y a 2 types de routes dans l'api pour l'instant:
1. celles qui concernent l'authentification
2. celles qui concernent toutes les ressources de la database, portfolios - projects - ideas - reactions...

Tous les fetch concernant les RESSOURCES sont une URL qui finit par **.json** ! C'est à  dire que si tu veux fetch le portfolio id=8, l'url doit être _/api/v1/portfolios/8.json_

Alors que les fetch concernant l'authentification n'ont pas de .json
Exemple: POST sur /users/sign_in avec email et mdp pour se connecter.


## L'authentification


