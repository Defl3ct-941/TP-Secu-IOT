# TP IoT - Installation, configuration et securisation MQTT

Ce projet documente la mise en place d'un broker MQTT Mosquitto sur Kali Linux, avec authentification, chiffrement TLS, ACL par topic, tests de securite et variante Docker Compose.

Le TP original est prevu pour Ubuntu. Sur Kali, il ne faut pas utiliser le PPA Ubuntu `ppa:mosquitto-dev/mosquitto-ppa`. Mosquitto est disponible directement dans les depots Kali.

## Objectifs

- Installer un broker MQTT fonctionnel.
- Tester une publication et une souscription MQTT simples.
- Desactiver l'acces anonyme.
- Creer un utilisateur MQTT avec mot de passe.
- Activer TLS sur le port `8883`.
- Configurer des ACL pour limiter les topics accessibles.
- Tester les cas autorises et les cas devant echouer.
- Preparer une configuration Docker Compose optionnelle.

## Environnement

- Systeme : Kali Linux
- Broker MQTT : Mosquitto `2.1.2`
- Client MQTT : `mosquitto_pub`, `mosquitto_sub`
- Ports locaux :
  - `1883` : MQTT sans TLS
  - `8883` : MQTT avec TLS
- Utilisateur MQTT de test :
  - login : `user1`
  - mot de passe : `pass`

## Installation sur Kali

Mettre a jour les depots :

```bash
apt update
```

Installer les paquets necessaires :

```bash
apt install -y mosquitto mosquitto-clients openssl net-tools ufw docker.io docker-compose
```

Activer et demarrer Mosquitto :

```bash
systemctl enable --now mosquitto
```

Verifier que le service tourne :

```bash
systemctl status mosquitto --no-pager -l
```

Verifier que le port MQTT est ouvert :

```bash
ss -tulnp | grep 1883
```

## Test initial non securise

Avant d'activer la securite, tester le fonctionnement MQTT de base.

Terminal 1 :

```bash
mosquitto_sub -h localhost -t "test/topic" -v
```

Terminal 2 :

```bash
mosquitto_pub -h localhost -t "test/topic" -m "Hello MQTT"
```

Resultat attendu dans le terminal 1 :

```text
test/topic Hello MQTT
```

## Emplacement des fichiers

Fichier principal Mosquitto :

```text
/etc/mosquitto/mosquitto.conf
```

Configuration du TP :

```text
/etc/mosquitto/conf.d/tp.conf
```

Fichier des utilisateurs MQTT :

```text
/etc/mosquitto/passwd
```

Fichier ACL :

```text
/etc/mosquitto/acl
```

Certificat TLS :

```text
/etc/mosquitto/certs/server.crt
```

Cle privee TLS :

```text
/etc/mosquitto/certs/server.key
```

Plugin ACL Mosquitto utilise sur Kali :

```text
/usr/lib/x86_64-linux-gnu/mosquitto/mosquitto_acl_file.so
```

Logs Mosquitto :

```text
/var/log/mosquitto/mosquitto.log
journalctl -u mosquitto
```

## Configuration principale

Le fichier `/etc/mosquitto/mosquitto.conf` doit rester simple et inclure le dossier `conf.d`.

Exemple :

```conf
# Place your local configuration in /etc/mosquitto/conf.d/

persistence true
persistence_location /var/lib/mosquitto/

log_dest file /var/log/mosquitto/mosquitto.log

include_dir /etc/mosquitto/conf.d
```

## Creation de l'utilisateur MQTT

Creer le fichier de mots de passe et l'utilisateur `user1` :

```bash
mosquitto_passwd -c /etc/mosquitto/passwd user1
```

Pour le TP, le mot de passe utilise est :

```text
pass
```

Corriger les droits pour que le service Mosquitto puisse lire le fichier :

```bash
chown mosquitto:mosquitto /etc/mosquitto/passwd
chmod 640 /etc/mosquitto/passwd
```

## Generation du certificat TLS

Creer le dossier des certificats :

```bash
mkdir -p /etc/mosquitto/certs
```

Generer un certificat autosigne avec une cle RSA 4096 bits :

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:4096 \
  -keyout /etc/mosquitto/certs/server.key \
  -out /etc/mosquitto/certs/server.crt \
  -subj "/CN=localhost"
```

Corriger les permissions :

```bash
chown mosquitto:mosquitto /etc/mosquitto/certs/server.key /etc/mosquitto/certs/server.crt
chmod 640 /etc/mosquitto/certs/server.key
chmod 644 /etc/mosquitto/certs/server.crt
```

## Configuration ACL

Creer le fichier `/etc/mosquitto/acl` :

```conf
user user1
topic deny $SYS/#
topic deny maison/lamp
topic readwrite test/#
topic read maison/temperature
```

Explication :

- `user1` peut lire et ecrire dans `test/#`.
- `user1` peut lire `maison/temperature`.
- `user1` ne doit pas acceder a `$SYS/#`.
- `user1` ne doit pas utiliser `maison/lamp`.

Corriger les droits :

```bash
chown mosquitto:mosquitto /etc/mosquitto/acl
chmod 640 /etc/mosquitto/acl
```

## Configuration Mosquitto du TP

Creer `/etc/mosquitto/conf.d/tp.conf` :

```conf
allow_anonymous false
password_file /etc/mosquitto/passwd
plugin /usr/lib/x86_64-linux-gnu/mosquitto/mosquitto_acl_file.so
plugin_opt_acl_file /etc/mosquitto/acl

listener 1883 0.0.0.0

listener 8883 0.0.0.0
cafile /etc/mosquitto/certs/server.crt
certfile /etc/mosquitto/certs/server.crt
keyfile /etc/mosquitto/certs/server.key
```

Note Kali/Mosquitto 2.1 : le plugin `mosquitto_acl_file.so` est utilise pour appliquer les ACL fichier proprement.

Tester la configuration avant redemarrage :

```bash
mosquitto -c /etc/mosquitto/mosquitto.conf --test-config
```

Si la configuration est correcte, redemarrer :

```bash
systemctl restart mosquitto
```

Verifier l'etat :

```bash
systemctl status mosquitto --no-pager -l
```

Verifier les ports :

```bash
ss -tulnp | grep -E '1883|8883'
```

## Tests de securite

### 1. Service actif

```bash
systemctl status mosquitto --no-pager -l
```

Resultat attendu :

```text
active (running)
```

### 2. Ports ouverts

```bash
ss -tulnp | grep -E '1883|8883'
```

Resultat attendu :

```text
0.0.0.0:1883
0.0.0.0:8883
```

### 3. Connexion anonyme interdite

Commande :

```bash
mosquitto_pub -h localhost -t test/topic -m "anon"
```

Resultat attendu :

```text
Connection error: Connection Refused: not authorised
Error: The connection was refused
```

Ce test doit echouer.

### 4. Mauvais mot de passe

Commande :

```bash
mosquitto_pub -h localhost -u user1 -P mauvaispass -t test/topic -m "bad password"
```

Resultat attendu :

```text
Connection error: Connection Refused: not authorised
Error: The connection was refused
```

Ce test doit echouer.

### 5. Authentification correcte

Commande :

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

Ce test doit reussir.

### 6. Reception sur un topic autorise

Terminal 1 :

```bash
mosquitto_sub -h localhost -u user1 -P pass -t "test/#" -v
```

Terminal 2 :

```bash
mosquitto_pub -h localhost -u user1 -P pass -t test/topic -m "message visible"
```

Resultat attendu dans le terminal 1 :

```text
test/topic message visible
```

Ce test doit reussir.

### 7. ACL : topic autorise

Commande :

```bash
mosquitto_pub -d -h localhost -u user1 -P pass -t test/acl -m "acl ok"
```

Resultat attendu :

```text
Client (null) received CONNACK (0)
Client null sending PUBLISH
```

Ce test doit reussir.

### 8. ACL : topic interdit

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

Le terminal 1 se termine apres le `timeout`. Le message ne doit pas etre livre.

### 9. ACL : topic en lecture seule

Terminal 1 :

```bash
timeout 5 mosquitto_sub -h localhost -u user1 -P pass -t maison/temperature -v
```

Resultat attendu :

```text
subscription autorisee
```

Publication avec `user1` :

```bash
mosquitto_pub -h localhost -u user1 -P pass -t maison/temperature -m "22"
```

Resultat attendu :

```text
le message ne doit pas etre livre a user1
```

Selon la version de Mosquitto et le niveau QoS, le client peut ne pas afficher d'erreur explicite. Le test fiable est l'absence de livraison cote subscriber.

### 10. TLS sans certificat CA

Commande :

```bash
mosquitto_pub -h localhost -p 8883 -u user1 -P pass -t test/tls -m "tls sans ca"
```

Resultat attendu :

```text
erreur TLS ou certificat non verifie
```

Ce test doit echouer.

### 11. TLS avec certificat CA

Commande :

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

Ce test doit reussir.

### 12. Reception en TLS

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

Ce test doit reussir.

## Consultation des logs

Suivre les logs en direct :

```bash
journalctl -u mosquitto -f
```

Afficher les derniers logs :

```bash
journalctl -u mosquitto --no-pager -n 50
```

Afficher le fichier de log Mosquitto :

```bash
tail -f /var/log/mosquitto/mosquitto.log
```

Les logs permettent de verifier :

- Les connexions anonymes refusees.
- Les connexions authentifiees avec `user1`.
- Les connexions TLS sur `8883`.
- Le chargement de la configuration.
- Le chargement du plugin ACL.

## Firewall

Autoriser MQTT TLS :

```bash
ufw allow 8883/tcp
```

Autoriser MQTT non TLS si necessaire :

```bash
ufw allow 1883/tcp
```

Verifier :

```bash
ufw status
```

## Docker Compose

Cette partie est optionnelle. Elle permet de lancer un second broker Mosquitto dans un conteneur Docker, sans remplacer la configuration locale deja mise en place dans `/etc/mosquitto`.

Le broker Mosquitto local utilise deja les ports `1883` et `8883`. Pour eviter les conflits, la version Docker peut utiliser :

- `18883` cote machine hote vers `1883` cote conteneur
- `8884` cote machine hote vers `8883` cote conteneur

Il est aussi possible d'arreter le service local avec :

```bash
systemctl stop mosquitto
```

Dans ce cas, Docker peut reutiliser directement les ports `1883` et `8883`. Pour garder les deux environnements en parallele, il est preferable d'utiliser `18883` et `8884`.

Exemple de `docker-compose.yml` :

```yaml
services:
  mqtt-broker:
    image: eclipse-mosquitto:2.0
    container_name: mqtt-broker
    restart: unless-stopped
    ports:
      - "18883:1883"
      - "8884:8883"
    volumes:
      - ./mosquitto.conf:/mosquitto/config/mosquitto.conf:ro
      - ./passwd:/mosquitto/config/passwd:ro
      - ./acl:/mosquitto/config/acl:ro
      - ./certs:/mosquitto/config/certs:ro
      - mosquitto_data:/mosquitto/data
      - mosquitto_log:/mosquitto/log

volumes:
  mosquitto_data:
  mosquitto_log:
```

Exemple de configuration Mosquitto adaptee au conteneur :

```conf
allow_anonymous false
password_file /mosquitto/config/passwd
acl_file /mosquitto/config/acl

listener 1883 0.0.0.0

listener 8883 0.0.0.0
cafile /mosquitto/config/certs/server.crt
certfile /mosquitto/config/certs/server.crt
keyfile /mosquitto/config/certs/server.key
```

Demarrer :

```bash
docker compose up -d
```

Voir les logs :

```bash
docker compose logs -f
```

Tester MQTT Docker :

```bash
mosquitto_pub -h localhost -p 18883 -u user1 -P pass -t test/docker -m "docker ok"
```

Tester TLS Docker :

```bash
mosquitto_pub -h localhost -p 8884 --cafile /etc/mosquitto/certs/server.crt \
  -u user1 -P pass -t test/docker-tls -m "docker tls ok"
```

Arreter :

```bash
docker compose down
```

## Risques MQTT non securise

| Vulnérabilité | Risque | Mitigation |
| --- | --- | --- |
| Pas d'authentification | Acces anonyme au broker | `allow_anonymous false` |
| Mot de passe en clair sur le reseau | Vol d'identifiants | TLS sur `8883` |
| MQTT non chiffre | Ecoute reseau, MITM | Certificat TLS |
| Topics trop permissifs | Injection ou lecture non autorisee | ACL par utilisateur/topic |
| Acces a `$SYS/#` | Fuite d'informations internes | `topic deny $SYS/#` |
| Mauvaise gestion des cles | Compromission TLS | Permissions strictes et sauvegarde des certificats |

## Difference TLS et mTLS

TLS chiffre la communication et permet au client de verifier l'identite du serveur.

mTLS ajoute une authentification mutuelle : le serveur presente un certificat, et le client presente aussi son propre certificat. Cela permet d'authentifier fortement les objets IoT.

## Pourquoi utiliser des ACL

Les ACL limitent chaque utilisateur aux topics strictement necessaires.

Exemple : un capteur ne doit pouvoir publier que dans son propre topic, et un tableau de bord ne doit pouvoir lire que les topics dont il a besoin.

Sans ACL, un client compromis pourrait publier ou lire des messages sur des topics sensibles.

## Commandes de diagnostic utiles

Tester la configuration :

```bash
mosquitto -c /etc/mosquitto/mosquitto.conf --test-config
```

Redemarrer le service :

```bash
systemctl restart mosquitto
```

Voir l'etat :

```bash
systemctl status mosquitto --no-pager -l
```

Voir les ports :

```bash
ss -tulnp | grep -E '1883|8883'
```

Voir les logs :

```bash
journalctl -u mosquitto -f
```

Verifier les droits :

```bash
ls -l /etc/mosquitto/passwd /etc/mosquitto/acl /etc/mosquitto/certs/
```

## Probleme rencontre sur Kali

Le TP original indique une installation via PPA Ubuntu :

```bash
add-apt-repository ppa:mosquitto-dev/mosquitto-ppa -y
```

Cette commande n'est pas adaptee a Kali Linux. Elle peut provoquer une erreur Python avec `add-apt-repository`.

Solution :

```bash
apt install -y mosquitto mosquitto-clients
```

Un autre probleme rencontre a ete l'erreur systemd :

```text
status=13
```

Cause : le service `mosquitto`, lance avec l'utilisateur systeme `mosquitto`, ne pouvait pas lire certains fichiers de configuration ou de securite.

Solution :

```bash
chown mosquitto:mosquitto /etc/mosquitto/passwd /etc/mosquitto/acl
chmod 640 /etc/mosquitto/passwd /etc/mosquitto/acl
```

Pour la cle TLS :

```bash
chown mosquitto:mosquitto /etc/mosquitto/certs/server.key
chmod 640 /etc/mosquitto/certs/server.key
```
