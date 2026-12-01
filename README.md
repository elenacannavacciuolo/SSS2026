# SSS2026

## Laboratorio 1 – Git e GitHub
- Utilizzo dei comandi Git (`add`, `commit`, `push`, `pull`)
- Creazione e gestione dei branch
- Esecuzione di merge fast-forward (riga 5)
- Esecuzione di merge tra branch
- Lavori condivisi tra collaboratori
- Creazione e gestione dei conflitti di merge
- Risoluzione manuale dei conflitti

## Laboratorio 2 – Dockerfile
- Creazione di un Dockerfile basato su `nginx:alpine`
- Build dell'immagine associata al Dockerfile
- Creazione e avvio di un container
- Test dei principali comandi della Docker CLI

## Laboratorio 3 – Dockerfile per backend e frontend
- Creazione del Dockerfile per il backend
- Creazione del Dockerfile per il frontend
- Build manuale delle immagini Docker
- Avvio separato dei due container tramite `docker run`

## Laboratorio 4 – Docker Compose e Reverse Proxy
- Creazione di un Dockerfile per il backend Python/FastAPI
- Creazione di un Dockerfile per il frontend Angular
- Modifica dei dockerfile di FE e BE affinchè clonino il repository in fase di build
- Build delle immagini Docker per frontend e backend
- Creazione del Dockerfile per il reverse proxy
- Configurazione del reverse proxy tramite `nginx.conf`, definendo le regole di instradamento delle richieste
- Creazione del file `docker-compose.yml` per definire e gestire i servizi (frontend, backend e reverse proxy)
- Avvio coordinato dei container tramite Docker Compose

## Labtoratorio 5 - Jenkins
- Inizializzazione dell'istanza Jenkins tramite accesso come amministratore
- Creazione del file jenkins/jenkinsfile all'interno del repository GitHub
- Configurazione di una pipeline Jenkins per clonare il repository personale:
    - URL del repository: https://github.com/elenacannavacciuolo/SSS2026.git
- Recupero dei Dockerfile del frontend e del backend realizzati nel Laboratorio 4 tramite accesso al repository.
    - Nota: per questa esercitazione sono stati utilizzati i Dockerfile del Laboratorio 4, senza includere il reverse proxy, in quanto non richiesto dalla consegna. Sono stati scelti questi Dockerfile perché più completi e aggiornati rispetto alle versioni precedenti.
- Esecuzione della build delle due immagini Docker tramite Jenkins.

## Labtoratorio 6 - Keycloak
- Clonazione dell'ultima versione di SomeBankingApp aggiornata con Keycloak.
- Configurazione dei Dockerfile di frontend e backend per puntare al branch develop.
- Creazione di .env a partire da  /keycloak/.env.example modificando la password con una a scelta
    - NOTA: il file .env non è stato incluso nel push su GitHub perché contiene la password dell'amministratore di Keycloak.
    Per configurare l'ambiente:
    1. Copiare il file .env.example presente nella cartella SomeBankingApp/keycloak
    2. Posizionarlo nella cartella del Laboratorio 6
    3. Modificare la password dell'amministratore inserendo una propria password
- Modifica del compose.yaml del Laboratorio 4:
    - Rimozione del servizio reverse proxy (non richiesto).
    - Aggiunta del servizio Keycloak.
    - Configurazione delle reti e dei volumi necessari.
- Avvio dei servizi tramite Docker Compose 
    - fondamentale la presenza di:
        1. compose.yaml per gestire i container
        2. .env per definire le variabili d'ambiente e le credenziali
        3. banking-realm.json per configurare e importare il realm Banking in Keycloak
        4. Dockerfile del frontend e del backend per costruire le rispettive immagini.
- Login a keycloak all’admin realm come administrator
- Accesso al realm banking e creazione di un nuovo utente.
- Login con il nuovo utente e accesso alla sezione Servizi di SomeBankingApp.