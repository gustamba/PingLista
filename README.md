# 🖥️ PingLista

O **PingLista** é um mini utilitário em **Java** que realiza testes de conectividade (ping) em uma lista de servidores definida em um arquivo de texto (`servers.txt`).  
Ele ajuda administradores e técnicos a verificarem rapidamente se servidores estão **online** ou **offline**, evitando problemas futuros com indisponibilidade.

---

## 🚀 Funcionalidade

O programa lê um arquivo chamado `servers.txt`, onde cada linha deve conter:
```
NomeDoServidor;IP_ou_Hostname
```

Exemplo de arquivo:
```
Servidor Web;192.168.0.10
Banco de Dados;192.168.0.20
Backup;192.168.0.30
```

Ao executar, ele mostra o status de cada servidor:
```
=== Verificação de Ping ===
Servidor Web -> Online
Banco de Dados -> Offline
Backup -> Online
```

---

## ⚙️ Como usar

### 1️⃣ Pré-requisitos
- Java 8 ou superior instalado  
- O arquivo `servers.txt` deve estar no mesmo diretório do programa

### 2️⃣ Compilação
No terminal (ou CMD), execute:
```bash
javac PingLista.java
```

### 3️⃣ Execução
Depois, rode o programa:
```bash
java PingLista
```

---

## 🧩 Configurações

- **Timeout padrão:** `3000 ms` (3 segundos)  
  Você pode ajustar esse valor no código:
  ```java
  int timeout = 3000; // tempo de espera para resposta do ping
  ```

---

## 📂 Estrutura de arquivos
```
PingLista/
│
├── PingLista.java   # Código-fonte principal
├── servers.txt      # Lista de servidores a verificar
└── README.md        # Documentação do projeto
```

---

## 🧠 Como funciona

1. Lê o arquivo `servers.txt` linha por linha.  
2. Separa o **nome** e o **IP/host** usando `;` como delimitador.  
3. Usa `InetAddress.isReachable(timeout)` para testar a conectividade.  
4. Mostra o resultado (Online / Offline / Erro).  

---

## 🧑‍💻 Autor
**Gustavo Miranda**  
Projeto simples em Java para automatizar tarefas de infraestrutura.

---

## 🪪 Licença
Este projeto é de uso livre para fins educacionais e pessoais.  
Sinta-se à vontade para modificar e adaptar conforme sua necessidade.
