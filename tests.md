# Tests MQTT Mosquitto

Ce fichier regroupe toutes les commandes de test du TP Mosquitto : service, authentification, ACL, TLS, logs et Docker Compose optionnel.

Environnement utilise :

- Broker local MQTT : `localhost:1883`
- Broker local MQTT TLS : `localhost:8883`
- Utilisateur MQTT : `user1`
- Mot de passe MQTT : `pass`
- Certificat CA TLS : `/etc/mosquitto/certs/server.crt`

## 1. Tests du service Mosquitto

Verifier que le service est actif :

```bash
systemctl status mosquitto --no-pager -l
```

Resultat attendu :

```text
active (running)
```

Verifier les ports ouverts :

```bash
ss -tulnp | grep -E '1883|8883'
```

Resultat attendu :

```text
0.0.0.0:1883
0.0.0.0:8883
```

Tester la syntaxe de configuration :

```bash
mosquitto -c /etc/mosquitto/mosquitto.conf --test-config
```

Resultat attendu :

```text
Configuration file is OK.
```

## 2. Tests MQTT simples

Souscription a un topic de test :

```bash
mosquitto_sub -h localhost -u user1 -P pass -t "test/#" -v
```

Publication autorisee :

```bash
mosquitto_pub -h localhost -u user1 -P pass -t test/topic -m "message visible"
```

Resultat attendu dans le terminal de souscription :

```text
test/topic message visible
```

Publication avec debug :

```bash
mosquitto_pub -d -h localhost -u user1 -P pass -t test/topic -m "auth ok"
```

Resultat attendu :

```text
Client null sending CONNECT
Client (null) received CONNACK (0)
Client null sending PUBLISH
Client null sending DISCONNECT
```

## 3. Tests devant echouer

### Connexion anonyme interdite

```bash
mosquitto_pub -h localhost -t test/topic -m "anon"
```

Resultat attendu :

```text
Connection error: Connection Refused: not authorised
Error: The connection was refused
```

### Mauvais mot de passe

```bash
mosquitto_pub -h localhost -u user1 -P mauvaispass -t test/topic -m "bad password"
```

Resultat attendu :

```text
Connection error: Connection Refused: not authorised
Error: The connection was refused
```

### TLS sans certificat CA

```bash
mosquitto_pub -h localhost -p 8883 -u user1 -P pass -t test/tls -m "tls sans ca"
```

Resultat attendu :

```text
erreur TLS ou certificat non verifie
```

Ce test doit echouer car le client ne recoit pas le certificat CA avec `--cafile`.

## 4. Tests ACL

### Topic autorise en lecture/ecriture

Le topic `test/#` est autorise en lecture/ecriture pour `user1`.

Terminal 1 :

```bash
mosquitto_sub -h localhost -u user1 -P pass -t "test/#" -v
```

Terminal 2 :

```bash
mosquitto_pub -h localhost -u user1 -P pass -t test/acl -m "acl ok"
```

Resultat attendu dans le terminal 1 :

```text
test/acl acl ok
```

### Topic interdit

Le topic `maison/lamp` est explicitement interdit dans l'ACL.

Terminal 1 :

```bash
timeout 5 mosquitto_sub -h localhost -u user1 -P pass -t maison/lamp -v
```

Terminal 2 :

```bash
mosquitto_pub -h localhost -u user1 -P pass -t maison/lamp -m "interdit"
```

Resultat attendu :

```text
aucun message recu
```

Le terminal 1 doit se terminer apres le `timeout`.

### Topic en lecture seule

Le topic `maison/temperature` est autorise en lecture seule.

Souscription :

```bash
timeout 5 mosquitto_sub -h localhost -u user1 -P pass -t maison/temperature -v
```

Publication avec le meme utilisateur :

```bash
mosquitto_pub -h localhost -u user1 -P pass -t maison/temperature -m "22"
```

Resultat attendu :

```text
le message ne doit pas etre livre a user1
```

Remarque : selon la version de Mosquitto, la commande `mosquitto_pub` peut ne pas afficher d'erreur explicite. Le test fiable est l'absence de message cote subscriber.

### Acces aux topics systeme interdit

Souscription a `$SYS/#` :

```bash
timeout 5 mosquitto_sub -h localhost -u user1 -P pass -t '$SYS/#' -v
```

Resultat attendu :

```text
aucun message recu
```

## 5. Tests TLS

### Publication TLS autorisee

```bash
mosquitto_pub -d -h localhost -p 8883 --cafile /etc/mosquitto/certs/server.crt \
  -u user1 -P pass -t test/tls -m "tls ok"
```

Resultat attendu :

```text
Client null sending CONNECT
Client (null) received CONNACK (0)
Client null sending PUBLISH
Client null sending DISCONNECT
```

### Reception TLS

Terminal 1 :

```bash
mosquitto_sub -h localhost -p 8883 --cafile /etc/mosquitto/certs/server.crt \
  -u user1 -P pass -t "test/#" -v
```

Terminal 2 :

```bash
mosquitto_pub -h localhost -p 8883 --cafile /etc/mosquitto/certs/server.crt \
  -u user1 -P pass -t test/tls -m "message tls visible"
```

Resultat attendu dans le terminal 1 :

```text
test/tls message tls visible
```

## 6. Tests avec logs

Afficher les logs systemd en direct :

```bash
journalctl -u mosquitto -f
```

Afficher les 50 dernieres lignes :

```bash
journalctl -u mosquitto --no-pager -n 50
```

Afficher le fichier de log Mosquitto :

```bash
tail -f /var/log/mosquitto/mosquitto.log
```

Dans les logs, verifier :

- Le chargement de `/etc/mosquitto/conf.d/tp.conf`.
- Le chargement du plugin ACL.
- Les connexions anonymes refusees.
- Les connexions authentifiees avec `user1`.
- Les connexions TLS sur `8883`.

## 7. Tests Docker Compose optionnels

Ces tests concernent uniquement la version Docker Compose optionnelle.

Ports recommandes pour eviter les conflits avec le broker local :

- `18883` vers `1883`
- `8884` vers `8883`

Demarrer le conteneur :

```bash
docker compose up -d
```

Voir les logs :

```bash
docker compose logs -f
```

Verifier que le conteneur tourne :

```bash
docker ps
```

Publication MQTT Docker :

```bash
mosquitto_pub -h localhost -p 18883 -u user1 -P pass -t test/docker -m "docker ok"
```

Souscription MQTT Docker :

Terminal 1 :

```bash
mosquitto_sub -h localhost -p 18883 -u user1 -P pass -t "test/#" -v
```

Terminal 2 :

```bash
mosquitto_pub -h localhost -p 18883 -u user1 -P pass -t test/docker -m "docker visible"
```

Resultat attendu dans le terminal 1 :

```text
test/docker docker visible
```

TLS Docker :

```bash
mosquitto_pub -h localhost -p 8884 --cafile /etc/mosquitto/certs/server.crt \
  -u user1 -P pass -t test/docker-tls -m "docker tls ok"
```

Arreter la stack Docker :

```bash
docker compose down
```

## 8. Recapitulatif rapide

Commandes principales a capturer pour le compte rendu :

```bash
systemctl status mosquitto --no-pager -l
ss -tulnp | grep -E '1883|8883'
mosquitto_pub -h localhost -t test/topic -m "anon"
mosquitto_pub -h localhost -u user1 -P mauvaispass -t test/topic -m "bad password"
mosquitto_pub -d -h localhost -u user1 -P pass -t test/topic -m "auth ok"
mosquitto_sub -h localhost -u user1 -P pass -t "test/#" -v
mosquitto_pub -h localhost -u user1 -P pass -t test/topic -m "message visible"
mosquitto_pub -h localhost -p 8883 -u user1 -P pass -t test/tls -m "tls sans ca"
mosquitto_pub -d -h localhost -p 8883 --cafile /etc/mosquitto/certs/server.crt -u user1 -P pass -t test/tls -m "tls ok"
journalctl -u mosquitto --no-pager -n 50
```
