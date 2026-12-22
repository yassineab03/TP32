# TP32 — Pipeline CI/CD avec Jenkins

Microservices Spring Boot issus de [lachgar/jenkins2](https://github.com/lachgar/jenkins2), commit a26275d.

## Configuration locale

Copier .env.example vers .env et deploy/.env.example vers deploy/.env. Remplacer change_me par des mots de passe locaux. Utiliser la même valeur pour MYSQL_ROOT_PASSWORD et SPRING_DATASOURCE_PASSWORD si les services utilisent le compte root. Pour une base existante, conserver son mot de passe actuel.

Lancer SonarQube avec `docker compose -f sonarqube-compose.yml up -d` et ouvrir http://localhost:9999.

Les projets SonarQube portent les clés car et client. Conserver les tokens dans Jenkins Credentials.
