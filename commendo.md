# Commendo - felsokning och vanliga kommandon

Denna fil samlar kommandon som anvants for att losa problem i projektet, plus extra kommandon for vanliga fel.

## 1) Starta lokalt (backend + databas)

```bash
docker compose up -d
set -a
source .env
set +a
./mvnw spring-boot:run
```

Kontrollera att appen svarar:

```bash
curl -i http://localhost:8080/
curl -i http://localhost:8080/players
```

## 2) Port 8080 redan upptagen

Hitta processen:

```bash
lsof -nP -iTCP:8080 -sTCP:LISTEN
```

Stoppa processen:

```bash
kill -9 <PID>
```

Alternativt stoppa gammal Spring-process:

```bash
pkill -f spring-boot:run
```

## 3) Frontend visar "Failed to fetch"

Vanlig orsak: sidan oppnas via IntelliJ preview pa `localhost:63342` i stallet for Spring Boot.

Anvand alltid:

```bash
open http://localhost:8080
```

## 4) Docker / MySQL kontroller

Se containers:

```bash
docker ps -a
```

Se loggar for MySQL:

```bash
docker logs number-guess-mysql --tail 100
```

Starta om stack:

```bash
docker compose down
docker compose up -d
```

Hard reset av lokal DB-volym (OBS: raderar data):

```bash
docker compose down -v
docker compose up -d
```

## 5) Kontrollera DB inuti container

Logga in i MySQL:

```bash
docker exec -it number-guess-mysql mysql -uroot -p
```

Inne i MySQL:

```sql
show databases;
use localdb;
show tables;
describe player;
describe game;
describe guess;
```

## 6) Om tabeller saknas

Kontrollera JPA-installback i `application.yaml` / `application-prod.yaml`.

Vanliga vardet lokalt:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: update
```

## 7) Bygg och testa snabbt

```bash
./mvnw clean package -DskipTests
java -jar target/number-guess-0.0.1-SNAPSHOT.jar
```

## 8) Loggar och snabb diagnos

Kolla senaste fel i app-konsol (om du kor i terminal):

```bash
# om appen kor i foreground, las direkt i samma terminal
```

Om du kor i bakgrund med redirect:

```bash
tail -n 200 app.log
tail -f app.log
```

## 9) Snabba API-test (for att skilja frontend-fel vs backend-fel)

Skapa player:

```bash
curl -X POST http://localhost:8080/players \
  -H "Content-Type: application/json" \
  -d '{"username":"Anna"}'
```

Hamta player:

```bash
curl http://localhost:8080/players/1
```

## 10) Vanliga AWS/EC2 kommandon (for senare redeploy)

SSH:

```bash
ssh -i ~/.ssh/AWS_BACKEND_SSH_KEY.pem ubuntu@<EC2-IP>
```

Kopiera jar:

```bash
scp -i ~/.ssh/AWS_BACKEND_SSH_KEY.pem \
  target/number-guess-0.0.1-SNAPSHOT.jar \
  ubuntu@<EC2-IP>:~/app/
```

Starta deploy-script lokalt:

```bash
EC2_HOST=<EC2-IP> KEY_FILE=~/.ssh/AWS_BACKEND_SSH_KEY.pem ./deploy.sh
```

## 11) Nar inget fungerar - checklista

```bash
# 1. Ar Docker igang?
docker ps

# 2. Ar MySQL up?
docker ps -a

# 3. Ar port 8080 ledig/aktiv?
lsof -nP -iTCP:8080 -sTCP:LISTEN

# 4. Svarar backend?
curl -i http://localhost:8080/players

# 5. Oppnar du ratt URL i webblasaren?
# http://localhost:8080 (inte 63342)
```

---



