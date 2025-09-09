# Next-Quest
## Installation rapide avec Docker

1. Clonez ce dépôt :
   git clone https://github.com/<votre-utilisateur>/next-quest.git
   cd next-quest

2. Copiez le fichier .env.example en .env et adaptez les variables (mot de passe Postgres, JWT secret).

3. Lancez tous les services :
   docker compose up -d --build

- Le site est accessible sur http://localhost
- L’API est disponible via http://localhost/api
- L’interface Adminer pour la base de données est sur http://localhost:8080
- 
