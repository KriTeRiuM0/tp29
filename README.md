# TP29 - Message Broker avec RabbitMQ

<div align="center">

```
    ╔════════════════════════════════════════════════════════════════╗
    ║                                                                ║
    ║   🐰 RabbitMQ - Message Broker                                ║
    ║                                                                ║
    ║   Producer ──►  [Exchange] ──► [Queue] ──► Consumer          ║
    ║                                                                ║
    ╚════════════════════════════════════════════════════════════════╝
```

**Communication asynchrone entre microservices**

</div>

---

## 🎯 Concepts Clés

| Terme | Description |
|-------|-------------|
| **Producer** | Envoie des messages |
| **Queue** | File d'attente stockant les messages |
| **Consumer** | Reçoit et traite les messages |
| **Exchange** | Route les messages vers les queues |
| **Binding** | Règle de routage exchange → queue |

## 📊 Types d'Exchange

```
┌─────────────────────────────────────────────────────────────┐
│                      EXCHANGE TYPES                         │
├──────────┬──────────────────────────────────────────────────┤
│ Direct   │  Route par routing key exacte                   │
│ Fanout   │  Broadcast à toutes les queues                  │
│ Topic    │  Pattern matching (*.error, #)                  │
│ Headers  │  Route par headers du message                   │
└──────────┴──────────────────────────────────────────────────┘
```

## 🐳 Démarrage Docker

```bash
docker run -d --name rabbitmq \
  -p 5672:5672 \      # AMQP
  -p 15672:15672 \    # Management UI
  rabbitmq:3-management
```

## 🌐 Accès Management

| Interface | URL | Credentials |
|-----------|-----|-------------|
| Dashboard | http://localhost:15672 | guest / guest |
| AMQP | localhost:5672 | - |

## ⚙️ Configuration Spring

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: guest
    password: guest
```

## 💻 Code Producer

```java
@Service
public class MessageProducer {
    @Autowired
    private RabbitTemplate template;

    public void send(String message) {
        template.convertAndSend("my-exchange", "routing.key", message);
    }
}
```

## 💻 Code Consumer

```java
@Component
public class MessageConsumer {
    
    @RabbitListener(queues = "my-queue")
    public void receive(String message) {
        System.out.println("Received: " + message);
    }
}
```

## 📸 RabbitMQ Dashboard

![Overview](https://github.com/user-attachments/assets/8afc2327-b8ba-49d6-a086-172be58aaa36)
![Queues](https://github.com/user-attachments/assets/a8df4db9-cf01-4b7d-ab96-8c3f1c709d1e)
![Messages](https://github.com/user-attachments/assets/7b1c0859-b9de-4d97-a97d-79a0a410cb65)

---
*TP29 - Asynchronous Messaging*
