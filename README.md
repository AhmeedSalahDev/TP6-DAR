# TP6 DAR — Application Bancaire Distribuée avec CORBA

**Réalisé par : Ahmed Salah** — Groupe **2.2** — LSI3
Matière : Développement d'applications réparties —

---

## 📌 Description du projet

Ce dépôt présente la solution du TP6 portant sur la mise en place d'une communication client-serveur à l'aide du middleware **CORBA** (Common Object Request Broker Architecture). À la différence du TP5 basé sur RMI, la communication s'effectue ici à travers un bus logiciel (**ORB**) dont le contrat est décrit dans un fichier **IDL** — un langage de description indépendant de tout langage de programmation.

Le serveur gère un ensemble de comptes bancaires, chacun caractérisé par un **code** et un **solde**. Le client distant peut invoquer les opérations suivantes :

- `creerCompte(Compte)` — ouverture d'un compte avec un solde initial ;
- `verser(mt, code)` — dépôt d'une somme sur un compte ;
- `retirer(mt, code)` — retrait d'une somme d'un compte ;
- `getCompte(code)` — consultation d'un compte donné ;
- `getComptes()` — récupération de la liste complète des comptes ;
- `conversion(mt)` — conversion d'un montant **Euro (€) → Dinar Tunisien (DT)** (taux : 3.35).

Le projet est structuré en **deux sous-projets Maven** :

| Projet | Rôle |
| --- | --- |
| `TP6_CorbaBanque_Server` | Serveur : servant POA + enregistrement dans l'annuaire JNDI |
| `TP6_CorbaBanque_Client` | Client : stub CORBA + appels distants |

---

## 🛠️ Prérequis

> ⚠️ **JDK 8 indispensable.** Les outils `idlj`, `tnameserv` et le package `org.omg.CORBA.*` ont été retirés à partir de JDK 11 — avec un JDK plus récent, rien ne fonctionne.

- **JDK 8** (Temurin 8, Corretto 8 ou Oracle JDK 8) ;
- **IntelliJ IDEA** (ou Eclipse / VS Code) ;
- **Maven** ;
- **Git**.

Vérification rapide :

```bash
java -version      # doit afficher 1.8.x
idlj               # doit exister
tnameserv          # doit exister (Ctrl+C pour arrêter)
```

Sous IntelliJ : `File → Project Structure → Project SDK = 1.8`.

---

## 📂 Structure du projet

```text
TP6-DAR/
├── TP6_CorbaBanque_Client/
│   ├── pom.xml
│   └── src/main/
│       ├── java/
│       │   ├── Banque.idl
│       │   ├── corbaBanque/            # généré par : idlj -fclient
│       │   └── corbaClient/
│       │       └── BanqueClient.java
│       └── resources/
│           └── jndi.properties
│
└── TP6_CorbaBanque_Server/
    ├── pom.xml
    └── src/main/
        ├── java/
        │   ├── Banque.idl
        │   ├── corbaBanque/            # généré par : idlj -fall (avec POA)
        │   ├── corbaServer/
        │   │   └── BanqueServer.java
        │   └── service/
        │       └── BanqueImpl.java
        └── resources/
            └── jndi.properties
```

---

## 🟢 Étape 1 — Définition du contrat IDL

Le fichier `Banque.idl`, **identique dans les deux projets**, décrit le module `corbaBanque` contenant la structure `Compte`, l'alias `tabComptes` et l'interface `IBanqueRemote` :

```idl
module corbaBanque {

    struct Compte {
        long  code;
        float solde;
    };

    typedef sequence<Compte> tabComptes;

    interface IBanqueRemote {
        void       creerCompte(in Compte cpte);
        void       verser(in float mt, in long code);
        void       retirer(in float mt, in long code);
        Compte     getCompte(in long code);
        tabComptes getComptes();
        double     conversion(in float mt);
    };
};
```

Points clés de la correspondance IDL → Java :

- `struct Compte` → classe Java `Compte`, transmise **par valeur** ;
- `typedef sequence<Compte>` → type `Compte[]` accompagné de ses helpers ;
- `interface IBanqueRemote` → `IBanqueRemotePOA` (côté serveur) et `_IBanqueRemoteStub` (côté client) ;
- le modificateur `in` signifie un paramètre transmis du client vers le serveur.

---

## 🔵 Étape 2 — Mise en place du Serveur

### Le servant : `BanqueImpl`

La classe `service.BanqueImpl` hérite de `IBanqueRemotePOA` et conserve les comptes dans une `List<Compte>`. Les cas d'erreur (compte inexistant, compte déjà existant, solde insuffisant) sont signalés par des exceptions CORBA (`BAD_PARAM`, `OBJECT_NOT_EXIST`).

### Le serveur : `BanqueServer`

La classe `corbaServer.BanqueServer` suit le cycle de vie CORBA classique :

1. Initialiser l'ORB : `ORB.init(args, null)` ;
2. Récupérer le `RootPOA` et activer son gestionnaire : `the_POAManager().activate()` ;
3. Instancier le servant : `new BanqueImpl()` ;
4. Obtenir sa référence CORBA : `rootPOA.servant_to_reference(banque)` ;
5. Publier cette référence dans l'annuaire JNDI : `ctx.rebind("banque", ref)` ;
6. Mettre l'ORB en attente des requêtes : `orb.run()`.

### Configuration JNDI

Le fichier `src/main/resources/jndi.properties`, présent **dans les deux projets**, désigne l'annuaire de noms CORBA :

```properties
java.naming.factory.initial = com.sun.jndi.cosnaming.CNCtxFactory
java.naming.provider.url    = iiop://localhost:900
```

- `CNCtxFactory` : fabrique JNDI adaptée au service de nommage CORBA (`tnameserv`) ;
- `iiop://localhost:900` : adresse du `tnameserv` (900 est le port par défaut).

---

## 🟣 Étape 3 — Développement du Client

La classe `corbaClient.BanqueClient` :

1. Construit un `InitialContext()` qui lit automatiquement `jndi.properties` ;
2. Récupère la référence de l'objet distant via `ctx.lookup("banque")` ;
3. Rétrécit cette référence avec `IBanqueRemoteHelper.narrow(ref)` afin d'obtenir le stub ;
4. Invoque à distance toutes les opérations du service (création, versement, retrait, consultation, liste, conversion) ;
5. Vérifie la gestion d'erreur en tentant un retrait supérieur au solde — l'exception CORBA émise par le serveur est bien reçue côté client.

---

## 🚀 Étape 4 — Exécution (3 terminaux, dans cet ordre)

### Étape 0 — Génération du code CORBA (une seule fois par projet)

> IntelliJ **ne déclenche pas** `idlj` automatiquement : il faut lancer la commande à la main.

**Côté serveur** (génère `corbaBanque/` **avec** le POA) :

```bash
cd TP6_CorbaBanque_Server/src/main/java
idlj -fall -v Banque.idl
```

**Côté client** (génère `corbaBanque/` **sans** le POA) :

```bash
cd TP6_CorbaBanque_Client/src/main/java
idlj -fclient -v Banque.idl
```

### Terminal 1 — Service de nommage (à garder ouvert)

```bash
tnameserv
```

Sortie attendue :

```javascript
TransientNameServer: setting port for initial object references to: 900
```

> Port 900 déjà occupé ? Lancez `tnameserv -ORBInitialPort 1050` et mettez à jour `jndi.properties` (des deux projets) avec `iiop://localhost:1050`.

### Terminal 2 — Serveur

```bash
cd TP6-DAR/TP6_CorbaBanque_Server
mvn clean compile
mvn exec:java -Dexec.mainClass=corbaServer.BanqueServer
```

Sortie attendue :

```javascript
Objet 'banque' enregistré dans l'annuaire : IOR:000000000000...
Serveur CORBA Banque démarré, en attente des clients...
```

### Terminal 3 — Client

```bash
cd TP6-DAR/TP6_CorbaBanque_Client
mvn clean compile
mvn exec:java -Dexec.mainClass=corbaClient.BanqueClient
```

Sortie attendue côté client :

```javascript
=== Création des comptes ===
=== Versement de 500 sur le compte 1 ===
Compte n° 1 | solde = 1500.0
=== Retrait de 200 sur le compte 2 ===
Compte n° 2 | solde = 2300.0
=== Consultation du compte 3 ===
Compte n° 3 | solde = 300.0
=== Liste de tous les comptes ===
Compte n° 1 | solde = 1500.0
Compte n° 2 | solde = 2300.0
Compte n° 3 | solde = 300.0
=== Conversion 100 EUR -> DT ===
100 EUR = 335.0 DT
=== Test d'erreur : retrait trop important sur le compte 3 ===
Exception reçue du serveur : Solde insuffisant sur le compte 3
```

Journal correspondant côté serveur :

```javascript
[Serveur] Compte créé : 1 (solde = 1000.0)
[Serveur] Compte créé : 2 (solde = 2500.0)
[Serveur] Compte créé : 3 (solde = 300.0)
[Serveur] Versement de 500.0 sur 1 -> solde = 1500.0
[Serveur] Retrait de 200.0 sur 2 -> solde = 2300.0
```

> 📷 *Insérer ici les captures d'écran de chaque étape (génération IDL, tnameserv, serveur, client) comme l'exige l'énoncé du TP.*

---

## 🩺 Dépannage

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `idlj : command not found` | JDK différent de 8 | Repointer `JAVA_HOME` vers un JDK 8 |
| `tnameserv : command not found` | JDK différent de 8 | Idem |
| `package corbaBanque does not exist` | `idlj` non exécuté | Lancer `idlj -fall` (serveur) ou `idlj -fclient` (client) |
| `CommunicationException: Connection refused` | `tnameserv` non démarré | Démarrer le Terminal 1 en premier |
| `OBJECT_NOT_EXIST` au `lookup` | Objet non enregistré | Démarrer le serveur (Terminal 2) avant le client |
| `BAD_PARAM : Le compte X existe déjà` | État conservé en mémoire | Redémarrer le serveur |
| `Address already in use` (port 900) | Port occupé | `tnameserv -ORBInitialPort 1050` + mise à jour de `jndi.properties` |

---

## 💡 Bilan — CORBA (TP6) vs RMI (TP5)

| Aspect | RMI (TP5) | CORBA (TP6) |
| --- | --- | --- |
| Contrat | interface Java `extends Remote` | fichier **IDL** (indépendant du langage) |
| Stub / Squelette | générés dynamiquement ou via `rmic` | générés par `idlj` |
| Annuaire | `Naming` / `rmiregistry` (port 1099) | JNDI + `tnameserv` (port 900, protocole IIOP) |
| Objet distant | `UnicastRemoteObject` | servant + `POA.servant_to_reference` |
| Champ d'application | Java uniquement | Interopérabilité multi-langage |

Ce TP couvre le cycle de vie complet d'un objet distribué CORBA :

1. **Définition** d'un contrat dans un langage neutre (`Banque.idl`) ;
2. **Génération** des stubs et squelettes par `idlj` ;
3. **Implémentation** du servant par héritage de `IBanqueRemotePOA` ;
4. **Publication** de l'objet dans l'annuaire via JNDI (`rebind`) ;
5. **Découverte** et **invocation** distante côté client (`lookup` + `narrow`).

Cette démarche illustre les principes fondamentaux des architectures orientées objets distribués : séparation contrat/implémentation, transparence de localisation et interopérabilité entre plates-formes.

---

## 📦 Étape 5 — Livrables

- Code source déposé sur **GitHub** ;
- Lien du dépôt soumis sur la plateforme **ENT** ;
- Ce fichier `README.md` accompagné des captures d'écran de chaque étape.