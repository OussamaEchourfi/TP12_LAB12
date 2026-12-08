# TP12 — Services Web SOAP avec Apache CXF & WS-Security

Ce projet met en œuvre un service Web SOAP (`HelloService`) en Java 21 avec **Apache CXF (JAX-WS)**, **JAXB** pour le mapping XML, ainsi qu'une version sécurisée utilisant **WS-Security (`UsernameToken`)**.

---

## Technologies utilisées

- **Java 21**
- **Apache Maven**
- **Apache CXF 4.0.3** (`cxf-rt-frontend-jaxws`, `cxf-rt-transports-http-jetty`, `cxf-rt-ws-security`)
- **Jakarta XML Binding (JAXB 4)**
- **JUnit 5**

---

## Structure du projet

```text
TP12_LAB12/
├── pom.xml
├── captures/
│   ├── 1.png
│   ├── 2.png
│   ├── 3.png
│   ├── 4.png
│   ├── 5.png
│   └── 6.png
└── src/main/java/org/example/
    ├── Main.java                          # Lanceur alternatif sur le port 8080
    ├── api/
    │   └── HelloService.java              # Interface @WebService (SayHello, FindPerson)
    ├── impl/
    │   └── HelloServiceImpl.java          # Implémentation du service SOAP
    ├── model/
    │   └── Person.java                    # Modèle JAXB (@XmlRootElement)
    ├── security/
    │   └── UTPasswordCallback.java        # Validation UsernameToken (WS-Security)
    └── cxf/
        ├── Server.java                    # Serveur SOAP standard (port 9090)
        ├── SecureServer.java              # Serveur SOAP sécurisé WS-Security (port 9091)
        └── client/
            └── ClientDemo.java            # Client Java JAX-WS
```

---

## Compilation et exécution

### 1. Compiler le projet
```powershell
mvn clean compile
```

### 2. Lancer le serveur SOAP standard (`Server.java`)
```powershell
mvn clean compile exec:java "-Dexec.mainClass=org.example.cxf.Server"
```
- **Endpoint** : `http://localhost:9090/services/hello`
- **WSDL** : `http://localhost:9090/services/hello?wsdl`

### 3. Exécuter le client Java (`ClientDemo.java`)
Dans un second terminal (pendant que `Server` tourne) :
```powershell
mvn exec:java "-Dexec.mainClass=org.example.cxf.client.ClientDemo"
```

### 4. Lancer le serveur sécurisé WS-Security (`SecureServer.java`)
```powershell
mvn clean compile exec:java "-Dexec.mainClass=org.example.cxf.SecureServer"
```
- **Endpoint** : `http://localhost:9091/services/hello-secure`
- **WSDL** : `http://localhost:9091/services/hello-secure?wsdl`
- **Identifiants `UsernameToken`** (`PasswordText`) : `student` / `secret123`

---

## Tests et captures d'écran

### Service standard (`http://localhost:9090/services/hello`)

1. **Vérification du WSDL** (`http://localhost:9090/services/hello?wsdl`) :

   ![WSDL du service standard](captures/1.png)

2. **Test Postman — Opération `SayHello`** :

   ![Test Postman SayHello sur serveur standard](captures/2.png)

3. **Test Postman — Opération `FindPerson`** :

   ![Test Postman FindPerson sur serveur standard](captures/3.png)

---

### Service sécurisé WS-Security (`http://localhost:9091/services/hello-secure`)

4. **Vérification du WSDL sécurisé** (`http://localhost:9091/services/hello-secure?wsdl`) :

   ![WSDL du service sécurisé](captures/4.png)

5. **Test Postman — Opération `SayHello` avec `UsernameToken`** :

   ![Test Postman SayHello avec WS-Security](captures/5.png)

6. **Test Postman — Opération `FindPerson` avec `UsernameToken`** :

   ![Test Postman FindPerson avec WS-Security](captures/6.png)
