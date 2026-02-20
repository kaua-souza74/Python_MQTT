# Python MQTT

Este projeto demonstra como utilizar o protocolo MQTT em Python para comunicação entre dispositivos IoT.

## Requisitos

- Python 3.x
- Biblioteca `paho-mqtt`

## Instalação

```bash
pip install paho-mqtt
```

## Como usar

1. Clone este repositório.
2. Execute o script desejado para publicar ou assinar tópicos MQTT.

## Exemplo de uso

```python
import paho.mqtt.client as mqtt

def on_connect(client, userdata, flags, rc):
    print("Conectado com código de resultado "+str(rc))
    client.subscribe("topico/teste")

def on_message(client, userdata, msg):
    print(msg.topic+" "+str(msg.payload))

client = mqtt.Client()
client.on_connect = on_connect
client.on_message = on_message

client.connect("broker.hivemq.com", 1883, 60)
client.loop_forever()
```

## Licença

MIT