# TP7 : Introduction à gRPC

> **Matière :** SoA et Microservices  
> **Enseignant :** Dr. Salah Gontara  
> **Classe :** 4Info — A.U. 2025/2026

---

## 🎯 Objectifs

- Mettre en place un **service gRPC** capable de recevoir des requêtes et renvoyer des réponses structurées via un protocole de communication performant.
- Créer un **reverse proxy** qui agit comme interface pour les clients et redirige les requêtes vers le service gRPC.

---

## 🛠️ Outils utilisés

| Outil | Rôle |
|-------|------|
| `node` | Environnement d'exécution JavaScript |
| `protobuf` | Sérialisation des données structurées |
| `@grpc/grpc-js` | Framework gRPC pour Node.js |
| `@grpc/proto-loader` | Chargement dynamique des fichiers `.proto` |

---

## 📁 Structure du projet
---

## 🚀 Installation & Lancement

### 1. Installer les dépendances

```bash
npm install
```

### 2. Démarrer le serveur gRPC

```bash
node server.js
```

### 3. Lancer le client gRPC

```bash
node client.js
```

---

## 📄 Définition du service (`hello.proto`)

```proto
syntax = "proto3";
package hello;

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply) {}
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

---

## 🧪 Test avec Postman

1. Créer une nouvelle requête **gRPC** (`New → gRPC Request`).
2. Indiquer `localhost:50051` comme hôte.
3. Importer le fichier `hello.proto`.
4. Sélectionner le service `Greeter` et la méthode `SayHello`.
5. Envoyer le payload suivant :

```json
{ "name": "TestUser" }
```

<img width="904" height="773" alt="Test Postman gRPC" src="https://github.com/user-attachments/assets/6b1dd8e2-274a-4b9d-b1c1-82e90e7eeab7" />