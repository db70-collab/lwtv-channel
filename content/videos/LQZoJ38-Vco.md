---
sezione: tech-lab
tag: [linux, rocky-linux, apache, php, mysql, server, garage-logbook]
---
**Piattaforma di riferimento:** Rocky Linux 9.8 – 64 bit  
**Web server:** Apache HTTP Server 2.4  
**PHP:** 8.4 con PHP-FPM  
**Database:** MySQL Community Server 8.4 LTS

Questa guida descrive la preparazione di un server Rocky Linux 9.8 appena installato, fino alla creazione del database e dell'utente dedicato a Garage Logbook.

La procedura presuppone di avere accesso al server con un account amministratore dotato di privilegi `sudo` e una connessione Internet.

---

## 1. Aggiornamento iniziale del sistema

Accedere al server tramite terminale e aggiornare i pacchetti:

```bash
sudo dnf update -y
```

Verificare la versione del sistema operativo:

```bash
cat /etc/rocky-release
```

Il risultato deve identificare Rocky Linux 9.x.

Verificare anche l'architettura:

```bash
uname -m
```

Il risultato atteso è:

```text
x86_64
```

Installare alcuni strumenti utili:

```bash
sudo dnf install -y wget curl unzip nano
```

## 2. Installazione di Apache HTTP Server

Apache è il componente che riceve le richieste HTTP dal browser e distribuisce le pagine dell'applicazione.

Installare Apache:

```bash
sudo dnf install -y httpd
```

Abilitare il servizio all'avvio e avviarlo immediatamente:

```bash
sudo systemctl enable --now httpd
```

Verificare lo stato:

```bash
sudo systemctl status httpd --no-pager
```

Il servizio deve risultare:

```text
Active: active (running)
```

Verificare la versione:

```bash
httpd -v
```

### Apertura del firewall

Se Firewalld è attivo, consentire il traffico HTTP e HTTPS:

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

Verificare le regole:

```bash
sudo firewall-cmd --list-services
```

Dovrebbero comparire `http` e `https`.

### Verifica dal browser

Individuare l'indirizzo IP del server:

```bash
hostname -I
```

Da un altro computer della rete, aprire:

```text
http://INDIRIZZO_IP_DEL_SERVER
```

Deve comparire la pagina iniziale di Apache.

## 3. Installazione di PHP 8.4

Rocky Linux 9 non fornisce PHP 8.4 attraverso il proprio stream standard. Per utilizzare questa versione installeremo il repository Remi.

### 3.1 Abilitazione dei repository necessari

Installare gli strumenti di gestione dei repository:

```bash
sudo dnf install -y dnf-plugins-core
```

Abilitare il repository CRB:

```bash
sudo dnf config-manager --set-enabled crb
```

Installare EPEL:

```bash
sudo dnf install -y epel-release
```

Installare il repository Remi:

```bash
sudo dnf install -y https://rpms.remirepo.net/enterprise/remi-release-9.rpm
```

Aggiornare l'elenco dei pacchetti:

```bash
sudo dnf makecache
```

### 3.2 Selezione di PHP 8.4

Visualizzare gli stream PHP disponibili:

```bash
sudo dnf module list php
```

Ripristinare la selezione precedente e abilitare lo stream Remi 8.4:

```bash
sudo dnf module reset php -y
sudo dnf module enable php:remi-8.4 -y
```

### 3.3 Installazione di PHP e dei moduli

Installare PHP, PHP-FPM e le estensioni richieste da Garage Logbook:

```bash
sudo dnf install -y php php-cli php-common php-fpm php-mysqlnd php-gd php-mbstring php-zip
```

I moduli hanno le seguenti funzioni:

- **PDO:** accesso ai database.
- **PDO MySQL / mysqlnd:** collegamento a MySQL.
- **GD:** elaborazione delle immagini.
- **mbstring:** gestione delle stringhe multibyte.
- **ZIP:** gestione degli archivi ZIP utilizzati dal sistema di backup e ripristino.

### 3.4 Avvio di PHP-FPM

Abilitare e avviare PHP-FPM:

```bash
sudo systemctl enable --now php-fpm
```

Verificare il servizio:

```bash
sudo systemctl status php-fpm --no-pager
```

Verificare la versione PHP:

```bash
php -v
```

Deve risultare PHP 8.4.x.

Verificare la presenza dei moduli:

```bash
php -m
```

Controllare in particolare che compaiano:

```text
PDO
gd
mbstring
mysqlnd
pdo_mysql
zip
```

A questo punto PHP è installato e PHP-FPM è attivo.

## 4. Installazione di MySQL 8.4 LTS

Garage Logbook utilizza MySQL 8.4 LTS.

Per installare la versione Community utilizzeremo il repository ufficiale MySQL.

### 4.1 Aggiunta del repository MySQL

Installare il pacchetto di configurazione del repository MySQL 8.4 per Enterprise Linux 9:

```bash
sudo dnf install -y https://dev.mysql.com/get/mysql84-community-release-el9-1.noarch.rpm
```

Aggiornare la cache dei repository:

```bash
sudo dnf makecache
```

Verificare che il repository MySQL 8.4 sia abilitato:

```bash
sudo dnf repolist enabled | grep mysql
```

Deve comparire il repository:

```text
mysql-8.4-lts-community
```

### 4.2 Installazione del server MySQL

Installare MySQL Community Server:

```bash
sudo dnf install -y mysql-community-server
```

Abilitare e avviare il servizio:

```bash
sudo systemctl enable --now mysqld
```

Verificare lo stato:

```bash
sudo systemctl status mysqld --no-pager
```

Il servizio deve risultare `active (running)`.

Verificare la versione installata:

```bash
mysql --version
```

Deve risultare MySQL 8.4.x.

### 4.3 Configurazione iniziale dell'account root

Al primo avvio MySQL genera una password temporanea per l'utente root.

Recuperarla con:

```bash
sudo grep 'temporary password' /var/log/mysqld.log
```

Annotare temporaneamente la password e accedere a MySQL:

```bash
mysql -u root -p
```

Inserire la password temporanea.

Una volta entrati nella console MySQL, impostare una nuova password amministrativa:

```sql
ALTER USER 'root'@'localhost'
IDENTIFIED BY 'INSERIRE_UNA_PASSWORD_FORTE';
```

Sostituire il valore di esempio con una password personale, robusta e non riutilizzata.

Uscire dalla console:

```sql
EXIT;
```

Verificare il nuovo accesso:

```bash
mysql -u root -p
```

Se l'accesso riesce, MySQL è pronto.

## 5. Creazione del database Garage Logbook

Garage Logbook utilizza un database dedicato chiamato:

```text
garage_logbook
```

L'applicazione utilizza inoltre un utente MySQL dedicato, chiamato:

```text
garage_app
```

Questo utente non deve essere amministratore di MySQL: deve avere privilegi limitati al database dell'applicazione.

Accedere alla console MySQL come root:

```bash
mysql -u root -p
```

### 5.1 Creazione del database

Eseguire:

```sql
CREATE DATABASE garage_logbook
CHARACTER SET utf8mb4
COLLATE utf8mb4_0900_ai_ci;
```

Il database utilizza UTF-8 completo per supportare correttamente i caratteri internazionali.

### 5.2 Creazione dell'utente applicativo

Creare l'utente dedicato:

```sql
CREATE USER 'garage_app'@'localhost'
IDENTIFIED BY 'INSERIRE_UNA_PASSWORD_FORTE';
```

Sostituire la password di esempio con una password robusta.

**Importante:** conservare questa password, perché verrà richiesta successivamente durante l'installazione guidata di Garage Logbook.

### 5.3 Assegnazione dei privilegi

Assegnare all'utente i privilegi necessari esclusivamente sul database Garage Logbook:

```sql
GRANT ALL PRIVILEGES ON garage_logbook.*
TO 'garage_app'@'localhost';
```

Non è necessario assegnare privilegi globali sull'intero server MySQL.

Uscire dalla console:

```sql
EXIT;
```

## 6. Verifica del database e dei privilegi

Verificare che il database sia stato creato:

```bash
mysql -u root -p -e "SHOW DATABASES LIKE 'garage_logbook';"
```

Verificare i privilegi dell'utente applicativo:

```bash
mysql -u root -p -e "SHOW GRANTS FOR 'garage_app'@'localhost';"
```

Tra i risultati deve comparire:

```text
GRANT ALL PRIVILEGES ON `garage_logbook`.* TO `garage_app`@`localhost`
```

### 6.1 Verifica del collegamento dell'utente applicativo

Provare ad accedere direttamente con l'utente Garage Logbook:

```bash
mysql -u garage_app -p garage_logbook
```

Inserire la password scelta in precedenza.

Se l'accesso riesce, il database è pronto per l'applicazione.

Uscire:

```sql
EXIT;
```

---

## 7. Controllo finale dei servizi

Prima di procedere con Garage Logbook, verificare che tutti i servizi siano attivi:

```bash
systemctl is-active httpd
systemctl is-active php-fpm
systemctl is-active mysqld
```

Tutti e tre devono restituire:

```text
active
```

Verificare anche le versioni installate:

```bash
cat /etc/rocky-release
httpd -v
php -v
mysql --version
```

A questo punto il server dispone dei componenti necessari per ospitare Garage Logbook.

---

## Installazione di Garage Logbook

Questo capitolo descrive l'installazione di Garage Logbook sul server Rocky Linux 9.8 precedentemente preparato.

Al termine della procedura sarà possibile accedere all'applicazione tramite browser e utilizzare il proprio account amministratore.

## 8. Preparazione del pacchetto

Scaricare il pacchetto ZIP di Garage Logbook dal sito ufficiale.

Per questa guida utilizziamo il nome:

`garage-logbook-installer.zip`

Trasferire il file sul server, ad esempio nella directory `/root`.

Verificare che il file sia presente:

```bash
ls -lh /root/garage-logbook-installer.zip
```

## 9. Installazione di unzip

Se il comando `unzip` non è già presente, installarlo:

```bash
sudo dnf install -y unzip
```

Verificare che sia disponibile:

```bash
unzip -v | head -n 2
```

## 10. Creazione della directory applicativa

Garage Logbook verrà installato nella directory:

`/var/www/html/garage`

Creare la directory:

```bash
sudo mkdir -p /var/www/html/garage
```

Verificarne la presenza:

```bash
ls -ld /var/www/html/garage
```

## 11. Estrazione dei file

Estrarre il pacchetto ZIP nella directory applicativa:

```bash
sudo unzip /root/garage-logbook-installer.zip -d /var/www/html/garage
```

Al termine verificare la struttura:

```bash
ls -la /var/www/html/garage
```

Devono essere presenti:

- `index.php`
- `install.php`
- `install/`
- `lib/`

## 12. Impostazione dei permessi

Per motivi di sicurezza i file applicativi devono appartenere a root ed essere leggibili dal gruppo Apache.

Impostare proprietario e gruppo:

```bash
sudo chown -R root:apache /var/www/html/garage
```

Impostare i permessi delle directory:

```bash
sudo find /var/www/html/garage -type d -exec chmod 750 {} \;
```

Impostare i permessi dei file:

```bash
sudo find /var/www/html/garage -type f -exec chmod 640 {} \;
```

Rendere eseguibili gli script di installazione:

```bash
sudo chmod 700 /var/www/html/garage/install/prepare.sh
sudo chmod 700 /var/www/html/garage/install/finalize.sh
```

## 13. Preparazione dell'ambiente

Garage Logbook utilizza directory separate per configurazione, dati, immagini, backup e ripristino.

Per predisporle automaticamente eseguire:

```bash
sudo bash /var/www/html/garage/install/prepare.sh
```

Lo script:

- Crea le directory necessarie.
- Imposta proprietari e permessi.
- Predispone la directory per le credenziali temporanee.
- Non modifica né riavvia Apache, PHP-FPM o MySQL.

Al termine vengono visualizzati i percorsi creati e i relativi permessi.

Verificare che lo script termini con:

`Preparazione completata.`

> **Se il server ha SELinux in modalità Enforcing** (lo verifichi con `getenforce`), prima di passare alla sezione successiva segui l'**Appendice: SELinux**, in fondo a questa guida. Va fatto *dopo* `prepare.sh` e *prima* dell'installazione dal browser, altrimenti l'installer non riesce a scrivere nelle sue directory. Se `getenforce` restituisce `Disabled` o il comando non esiste (come in molti container LXC), puoi saltare l'appendice.

## 14. Avvio dell'installazione dal browser

Aprire un browser da un computer collegato alla rete del server.

Digitare l'indirizzo:

`http://INDIRIZZO_IP_DEL_SERVER/garage/install.php`

Esempio:

`http://192.168.1.100/garage/install.php`

Verrà visualizzata la procedura guidata di installazione.

### 14.1 Controllo dei requisiti

L'installer esegue automaticamente una serie di verifiche:

- Versione del sistema operativo.
- Versione PHP.
- Presenza delle estensioni richieste.
- Disponibilità delle directory.
- Permessi di scrittura necessari.
- Assenza di una configurazione Garage Logbook già installata.

Prima di procedere, tutti i controlli devono risultare superati.

### 14.2 Configurazione del database

Compilare i campi relativi alla connessione MySQL:

| Campo | Valore |
|---|---|
| Host database | `localhost` |
| Nome database | `garage_logbook` |
| Utente database | `garage_app` |
| Password database | Password scelta durante la preparazione MySQL |

L'installer utilizzerà queste credenziali per collegarsi al database e creare automaticamente le tabelle necessarie.

**Attenzione:** il database e l'utente MySQL devono essere stati creati precedentemente seguendo il capitolo di preparazione del server.

### 14.3 Creazione dell'amministratore

Nella stessa procedura guidata inserire:

- Nome utente amministratore.
- Nome visualizzato.
- Password.
- Conferma della password.

La password deve rispettare i requisiti indicati nella schermata.

L'account creato avrà il ruolo di amministratore e potrà gestire l'applicazione.

Avviare l'installazione e attendere il completamento.

Al termine verrà mostrato il messaggio che richiede la finalizzazione da terminale.

## 15. Finalizzazione dell'installazione

Tornare al terminale del server e, con privilegi root o sudo, eseguire:

```bash
sudo bash /var/www/html/garage/install/finalize.sh
```

Lo script effettua le seguenti operazioni:

1. Verifica la connessione al database.
2. Controlla la presenza delle quattro tabelle previste.
3. Verifica l'esistenza dell'account amministratore.
4. Genera il file di configurazione definitivo.
5. Salva la configurazione in `/etc/garage-logbook/config.php`.
6. Elimina le credenziali temporanee.
7. Rimuove l'installer pubblico e i relativi file.

Al termine deve comparire:

`Garage Logbook finalizzato correttamente.`

## 16. Primo accesso

Aprire il browser e visitare:

`http://INDIRIZZO_IP_DEL_SERVER/garage/`

Inserire il nome utente e la password dell'amministratore creati durante l'installazione.

Garage Logbook è ora pronto per essere utilizzato.

---

## Installazione completata

Il server ospita ora Garage Logbook, con:

- Database MySQL dedicato.
- Account amministratore personale.
- Configurazione separata dal codice applicativo.
- Directory dati persistenti.
- Sistema di backup e ripristino.

Conservare il pacchetto ZIP originale e la password dell'utente MySQL in un luogo sicuro.

Per gli aggiornamenti futuri fare riferimento alle istruzioni specifiche pubblicate sul sito ufficiale.

---

## Appendice: SELinux, configurazione e compatibilità

Rocky Linux utilizza SELinux (Security-Enhanced Linux) come ulteriore livello di protezione del sistema operativo. SELinux può impedire ad Apache e PHP di leggere o scrivere in alcune directory **anche quando i normali permessi Linux sono corretti**.

Garage Logbook **non modifica** le impostazioni né le policy di SELinux, né durante l'installazione né dopo: la configurazione è responsabilità dell'amministratore del server.

> **Nota sulla verifica**
>
> Garage Logbook è stato testato su Rocky Linux 9.8 installato in un container LXC, ambiente nel quale SELinux non è disponibile.
>
> Le indicazioni riportate in questa appendice seguono le procedure standard di configurazione di Apache e PHP-FPM su Rocky Linux 9, ma **non sono state collaudate con Garage Logbook su un sistema con SELinux in modalità Enforcing**.
>
> Chi utilizza SELinux attivo dovrà quindi verificare e configurare autonomamente i contesti di sicurezza necessari, secondo le proprie esigenze.
>
> La scelta di mantenere SELinux attivo, in modalità Permissive o disabilitarlo rimane responsabilità dell'amministratore del server.

### A.1 Verificare lo stato di SELinux

```bash
getenforce
```

Il comando può restituire:

- `Enforcing`: SELinux è attivo e blocca le operazioni non consentite.
- `Permissive`: SELinux registra le violazioni ma non blocca nulla.
- `Disabled`: SELinux è disabilitato.

Su alcuni container (per esempio LXC) SELinux non è disponibile: il comando può restituire `Disabled` oppure non esistere. In questo caso non c'è nulla da configurare.

### A.2 Mantenere SELinux attivo (consigliato)

Con SELinux in modalità `Enforcing` Apache e PHP-FPM, che girano nel dominio `httpd_t`, possono scrivere solo nelle directory che hanno un contesto adatto. Le directory usate da Garage Logbook sono:

| Percorso | Funzione | Contesto SELinux |
|---|---|---|
| `/var/www/html/garage` | Codice applicativo, sola lettura | `httpd_sys_content_t` (predefinito, di norma non serve intervenire) |
| `/etc/garage-logbook` | Configurazione applicativa, sola lettura | `etc_t` (predefinito, di norma leggibile da Apache) |
| `/var/lib/garage-logbook/vehicles` | Dati e fotografie dei mezzi | `httpd_sys_rw_content_t` (scrittura) |
| `/var/lib/garage-logbook/avatars` | Immagini degli utenti | `httpd_sys_rw_content_t` (scrittura) |
| `/var/lib/garage-logbook/backups` | Archivi di backup | `httpd_sys_rw_content_t` (scrittura) |
| `/var/lib/garage-logbook/restore-state` | Stato delle operazioni di ripristino | `httpd_sys_rw_content_t` (scrittura) |
| `/var/lib/garage-logbook/install` | Credenziali temporanee durante l'installazione | `httpd_sys_rw_content_t` (scrittura) |

Le directory sotto `/var/lib` hanno di solito il contesto `var_lib_t`, che non consente ad Apache e PHP di scrivere. Per assegnare il contesto in modo permanente, **dopo aver eseguito `prepare.sh`**, installare gli strumenti di gestione:

```bash
sudo dnf install -y policycoreutils-python-utils
```

Registrare il contesto per l'intera directory dei dati e applicarlo:

```bash
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/lib/garage-logbook(/.*)?"
sudo restorecon -Rv /var/lib/garage-logbook
```

Verificare i contesti assegnati:

```bash
ls -Zd /var/www/html/garage
ls -Zd /etc/garage-logbook
ls -Zd /var/lib/garage-logbook/*
```

Le directory sotto `/var/lib/garage-logbook` devono mostrare `httpd_sys_rw_content_t`.

Se Apache non riesce a leggere `/etc/garage-logbook`, assegnare anche a quella directory il contesto `httpd_sys_content_t` con gli stessi due comandi `semanage` e `restorecon`.

**Collegamento a MySQL.** Con `Host database: localhost` il collegamento usa il socket locale e di solito non richiede altro. Solo se in futuro si usa un database raggiunto via rete (TCP), può servire:

```bash
sudo setsebool -P httpd_can_network_connect_db 1
```

**Individuare un blocco di SELinux.** Se l'installazione o l'applicazione danno errori di scrittura nonostante i permessi corretti, cercare i blocchi registrati:

```bash
sudo ausearch -m avc -ts recent
```

Per una spiegazione più leggibile si può installare `setroubleshoot-server` e usare `sealert -a /var/log/audit/audit.log`.

La configurazione definitiva dipende dalle directory effettivamente usate e dalle politiche di sicurezza del server: i comandi sopra sono un punto di partenza, e la decisione finale spetta all'amministratore.

### A.3 Disabilitare SELinux (scelta dell'amministratore)

Se l'amministratore decide autonomamente di non utilizzare SELinux, può cambiarne la modalità. **Prima di disabilitarlo del tutto**, conviene considerare la modalità `Permissive`, che registra le violazioni senza bloccare nulla e permette di capire cosa servirebbe.

**Modalità Permissive temporanea** (fino al riavvio):

```bash
sudo setenforce 0
```

Verificare:

```bash
getenforce
```

Il risultato sarà:

```text
Permissive
```

**Modifica permanente**

Aprire il file di configurazione:

```bash
sudo nano /etc/selinux/config
```

Individuare:

```text
SELINUX=enforcing
```

e sostituire con `SELINUX=permissive` (consigliato come passaggio intermedio) oppure con:

```text
SELINUX=disabled
```

Salvare il file e riavviare il server:

```bash
sudo reboot
```

Dopo il riavvio verificare con `getenforce`. Il risultato atteso è `Permissive` oppure `Disabled`, in base alla scelta fatta.

**Se in seguito si vuole riattivare SELinux** dopo averlo disabilitato, bisogna prima riportare i contesti dei file alla situazione corretta:

```bash
sudo touch /.autorelabel
```

poi impostare `SELINUX=enforcing` in `/etc/selinux/config` e riavviare. Il riavvio può richiedere più tempo del solito.

**Avvertenza:** disabilitare SELinux riduce il livello di protezione del sistema operativo. È una scelta dell'amministratore e non è necessaria per utilizzare Garage Logbook. Quando possibile è preferibile mantenere SELinux attivo e configurare correttamente i contesti di sicurezza.

---

## ⚠️ Attenzione: solo per la rete locale

> ## Garage Logbook è pensato per funzionare nella tua rete locale (LAN).
>
> **Non esporlo direttamente su Internet.** Non aprire porte sul router (port forwarding) verso questo server e non pubblicarlo con un indirizzo accessibile dall'esterno.
>
> Se hai bisogno di raggiungerlo da fuori casa, usa una **VPN** verso la tua rete invece di aprire il server al pubblico.
>
> Prima di cominciare, ricorda inoltre di:
>
> - usare **password diverse e robuste** per l'account root di MySQL e per l'utente `garage_app`;
> - tenere il sistema **aggiornato** (`sudo dnf update -y`);
> - fare **backup regolari** del database e dei file dell'applicazione.
