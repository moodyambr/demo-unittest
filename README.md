# Number Guess Game API

**Number Guess** är ett REST API för ett gissningsspel där spelare försöker gissa ett hemligt nummer mellan 1-5. Lösningen innehåller både en välstrukturerad backend med Spring Boot och en interaktiv frontend.

---

## 📑 Innehållsförteckning
1. [Syfte med projektet](#syfte-med-projektet)
2. [Mappstruktur](#mappstruktur)
3. [Teknikstack](#teknikstack)
4. [Kom igång (Lokalt)](#kom-igång-lokalt)
5. [Spelflöde & Regler](#spelflöde--regler)
6. [API Endpoints](#api-endpoints)
7. [Deploy till AWS EC2](#deploy-till-aws-ec2)
8. [Databas & SQL](#databas--sql)

---

## 🎯 Syfte med projektet

**Number Guess** är ett REST API för ett gissningsspel där spelare försöker gissa ett hemligt nummer mellan 1-5. 

Applikationen hanterar:
- **Spelare** - Skapa och hantera användare (ingen admin)
- **Spel** - Starta nya spel med ett slumpmässigt hemligt nummer
- **Gissningar** - Registrera gissningar och få svar (för högt, för lågt, eller rätt)

---

## 📂 Mappstruktur

```
number-guess/
├── .env                          ← lokala credentials (pushas ej)
├── .env.example                  ← mall för credentials
├── .gitignore
├── docker-compose.yaml
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    └── main/
        ├── java/edu/mu25/number_guess/
        │   ├── Application.java
        │   ├── controller/
        │   │   ├── PlayerController.java
        │   │   ├── GameController.java
        │   │   ├── GuessController.java
        │   │   └── GlobalExceptionHandler.java
        │   ├── service/
        │   │   ├── PlayerService.java
        │   │   ├── GameService.java
        │   │   └── GuessService.java
        │   ├── repository/
        │   │   ├── PlayerRepository.java
        │   │   ├── GameRepository.java
        │   │   └── GuessRepository.java
        │   ├── entity/
        │   │   ├── Player.java
        │   │   ├── Game.java
        │   │   └── Guess.java
        │   ├── dto/
        │   │   ├── CreatePlayerRequestDto.java
        │   │   ├── PlayerResponseDto.java
        │   │   ├── CreateGameRequestDto.java
        │   │   ├── GameResponseDto.java
        │   │   ├── CreateGuessRequestDto.java
        │   │   └── GuessResponseDto.java
        │   ├── mapper/
        │   │   └── Mapper.java
        │   └── enums/
        │       ├── GameStatus.java
        │       └── GuessResult.java
        └── resources/
            ├── application.yaml
            └── static/              ← Frontend
                ├── index.html
                ├── style.css
                └── script.js
```

---

## 🛠️ Teknikstack
- **Backend:** Java 21, Spring Boot 3, Spring Data JPA, Maven
- **Databas:** MySQL, Docker (för lokal och EC2-hosting)
- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Deployment:** AWS EC2 (t2.micro), Bash-skript

---

## 🚀 Kom igång (Lokalt)

### Förutsättningar

1. Starta MySQL-databasen (kräver Docker):
   ```bash
   docker compose up -d
   ```

2. Starta applikationen:
   ```bash
   ./mvnw spring-boot:run
   ```

API:et och webbklienten körs nu på `http://localhost:8080`.

### (Valfritt) Kolla databasen manuellt via MySQL CLI

Logga in i MySQL-containern:
```bash
docker exec -it number-guess-mysql mysql -uroot -p
```

Kör sedan följande kommandon inne i MySQL-prompten (glöm inte `;` efter varje rad):
```sql
show databases;
use localdb;
show tables;
describe player;
describe game;
describe guess;
```


---

## 🎲 Spelflöde & Regler

**Kan en spelare gissa flera gånger?** Ja!

1. **Obegränsade gissningar** - Det finns ingen gräns för hur många gissningar en spelare kan göra i ett spel
2. **Feedback efter varje gissning** - Spelaren får ett av tre resultat:
   - `LOW` - Gissningen var för låg
   - `HIGH` - Gissningen var för hög  
   - `CORRECT` - Rätt svar!
3. **Spelet avslutas vid rätt svar** - När spelaren gissar rätt ändras spelets status från `ACTIVE` till `FINISHED`
4. **Kan inte gissa på avslutat spel** - Om man försöker gissa på ett spel som är `FINISHED` får man felmeddelandet: *"Game is already finished"*

### Exempel på spelflöde

```
Hemligt nummer: 3

Gissning 1: 5 → HIGH (för högt)
Gissning 2: 1 → LOW (för lågt)
Gissning 3: 3 → CORRECT (rätt!) → Spelet avslutas
Gissning 4: 2 → FEL: "Game is already finished"
```

---

## 🌐 API Endpoints

### Player Endpoints

| Metod    | URL              | Beskrivning                      |
|----------|------------------|----------------------------------|
| `POST`   | `/players`       | Skapa en ny spelare              |
| `GET`    | `/players/{id}`  | Hämta en spelare via ID          |
| `PUT`    | `/players/{id}`  | Uppdatera en spelares uppgifter  |
| `DELETE` | `/players/{id}`  | Ta bort en spelare               |

### Game Endpoints

| Metod    | URL            | Beskrivning                         |
|----------|----------------|-------------------------------------|
| `POST`   | `/games`       | Starta ett nytt spel för en spelare |
| `GET`    | `/games/{id}`  | Hämta ett spel via ID               |
| `DELETE` | `/games/{id}`  | Ta bort ett spel                    |

### Guess Endpoints

| Metod    | URL              | Beskrivning                       |
|----------|------------------|-----------------------------------|
| `POST`   | `/guesses`       | Gör en gissning i ett aktivt spel |
| `GET`    | `/guesses/{id}`  | Hämta en gissning via ID          |
| `DELETE` | `/guesses/{id}`  | Ta bort en gissning               |

---

## ☁️ Deploy till AWS EC2

> **Gratis verktyg:** EC2 t2.micro (free tier) + MySQL i Docker på samma instans.  
> Ingen RDS, ingen Elastic Beanstalk — allt på en server.

### 🚀 Deploy Snabbguide
```text
1. AWS Console: Starta EC2 t2.micro + Security Group (port 22 + 8080)
2. scp ec2-setup.sh → SSH → bash ec2-setup.sh
3. Skapa ~/app/.env på EC2 med lösenord
4. Lokalt: EC2_HOST=<IP> KEY_FILE=~/.ssh/key.pem ./deploy.sh
5. Engång: Kopiera number-guess.service → systemctl enable
```

### ✅ Filer som används vid deploy

| Fil | Syfte |
|---|---|
| `deploy.sh` | Kör lokalt på Mac — bygger JAR och skickar till EC2 |
| `ec2-setup.sh` | Kör EN GÅNG på EC2 — installerar Java 21 + Docker |
| `ec2-start.sh` | Kör på EC2 — startar MySQL + Spring Boot |
| `docker-compose.yaml` | Startar MySQL-container på EC2 |
| `application-prod.yaml` | Prod-inställningar (ingen show-sql, ddl-auto: validate) |
| `.env` (på EC2) | Produktionslösenord — skapas manuellt på servern, pushas EJ |

---

### 📋 Steg 1 — Starta en EC2-instans

1. Gå till **AWS Console → EC2 → Launch Instance**
2. Välj: **Amazon Linux 2023** (gratis tier-berättigad)
3. Välj instanstyp: **t2.micro** (gratis 750h/månad)
4. Skapa ett nytt nyckelpar → ladda ner `.pem`-filen
5. Under **Security Group** — öppna dessa portar:

| Port | Protokoll | Källa | Syfte |
|------|-----------|-------|-------|
| 22   | TCP | Din IP | SSH |
| 8080 | TCP | 0.0.0.0/0 | Spring Boot API + Frontend |

> ⚠️ Port 3306 (MySQL) ska **inte** öppnas publikt — MySQL nås bara internt av Spring Boot

---

### 📋 Steg 2 — Installera beroenden på EC2 (EN GÅNG)

```bash
# Kopiera setup-scriptet till EC2
scp -i ~/.ssh/din-nyckel.pem ec2-setup.sh ubuntu@<EC2-IP>:~/

# SSH in
ssh -i ~/.ssh/din-nyckel.pem ubuntu@<EC2-IP>

# Kör setup
bash ec2-setup.sh

# Logga ut och in igen (för Docker-rättigheter)
exit
```

---

### 📋 Steg 3 — Skapa `.env` på EC2 (EN GÅNG)

```bash
ssh -i ~/.ssh/din-nyckel.pem ubuntu@<EC2-IP>

mkdir -p ~/app
nano ~/app/.env
```

Fyll i med **riktiga lösenord** (ändra `<...>`):

```dotenv
# ── Spring Boot ──
DB_URL=jdbc:mysql://localhost:3306/numbergame?serverTimezone=UTC
DB_USERNAME=root
DB_PASSWORD=<starkt-lösenord>

# ── MySQL Docker-container ──
MYSQL_ROOT_PASSWORD=<starkt-lösenord>
MYSQL_DATABASE=numbergame
```

> ⚠️ `DB_PASSWORD` och `MYSQL_ROOT_PASSWORD` måste vara **samma värde**

---

### 📋 Steg 4 — Deploya från din Mac

```bash
# Gör scripts körbara (en gång)
chmod +x deploy.sh ec2-setup.sh ec2-start.sh

# Kör deploy
EC2_HOST=<EC2-IP> KEY_FILE=~/.ssh/din-nyckel.pem ./deploy.sh
```

Scriptet gör automatiskt:
1. Bygger JAR med Maven
2. Kopierar JAR + `docker-compose.yaml` + `ec2-start.sh` till EC2
3. Startar MySQL-container via Docker Compose
4. Startar Spring Boot med `SPRING_PROFILES_ACTIVE=prod`

---

### 📋 Steg 5 — Verifiera att det fungerar

```bash
# Öppna i webbläsaren
http://<EC2-IP>:8080

# Eller testa API:et
curl http://<EC2-IP>:8080/players
```

---

### 🔁 Uppdatera appen (framtida deploys)

```bash
# Inga ändringar i AWS — kör bara:
EC2_HOST=<EC2-IP> KEY_FILE=~/.ssh/din-nyckel.pem ./deploy.sh
```

---

### 🛠️ Användbara kommandon på EC2

```bash
# Visa loggar
tail -f ~/app/app.log

# Stoppa appen
kill $(cat ~/app/app.pid)

# Starta om appen manuellt
bash ~/app/ec2-start.sh

# Kontrollera MySQL-container
docker ps

# Stoppa MySQL
docker-compose -f ~/app/docker-compose.yaml down
```

---

### 🔨 Bygg JAR lokalt utan deploy

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
./mvnw clean package -DskipTests
```

JAR-filen skapas i: `target/number-guess-0.0.1-SNAPSHOT.jar`

---

## 💾 Databas & SQL

### Se vilken player som gjort vilken guess

```sql
SELECT 
    player.username,
    guess.guessed_number,
    guess.result,
    guess.created_at
FROM guess
JOIN game ON guess.game_id = game.id
JOIN player ON game.player_id = player.id;
```

**Resultat:**

| username | guessed_number | result | created_at          |
|----------|----------------|--------|---------------------|
| Gunnar   | 2              | LOW    | 2026-03-18 22:43:29 |

### Visar med game_id

```sql
SELECT 
    player.username,
    game.id AS game_id,
    guess.guessed_number,
    guess.result
FROM guess
JOIN game ON guess.game_id = game.id
JOIN player ON game.player_id = player.id;
```

### Visa ALLA players (även de utan guesses) - LEFT JOIN

```sql
SELECT 
    player.username,
    guess.guessed_number
FROM player
LEFT JOIN game ON player.id = game.player_id
LEFT JOIN guess ON game.id = guess.game_id;
```



### Spel historik för alla spelare

```sql
SELECT 
    player.id         AS player_id,
    player.username,
    game.id           AS game_id,
    game.status       AS game_status,
    guess.id          AS guess_id,
    guess.guessed_number,
    guess.result      AS guess_result
FROM player
LEFT JOIN game  ON player.id   = game.player_id
LEFT JOIN guess ON game.id     = guess.game_id
ORDER BY player.id, game.id, guess.id;
```
