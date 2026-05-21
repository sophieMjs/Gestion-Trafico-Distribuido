# Gestion Inteligente de Trafico Urbano
## Segunda Entrega — Introducción a Sistemas Distribuidos

**Autores:** Sophie Mejía y Esteban Blanco

## Descripcion General
Este proyecto implementa una arquitectura de sistema distribuido para la gestion automatizada del trafico urbano. Utiliza C++ para la logica, ZeroMQ para la mensajeria asincrona y MongoDB para la persistencia de datos. El sistema esta diseñado para tolerar fallos de red, soportar alta concurrencia mediante multihilado y garantizar la consistencia eventual de los datos entre nodos.

## Arquitectura y Direcciones IP
El sistema se divide en tres nodos fisicos/virtuales conectados a traves de una red Overlay (ZeroTier):

- PC1 (10.177.102.147): Generacion de datos. Contiene los simuladores de sensores (Camara, Espira, GPS) y el Broker centralizador (ZeroMQ PUB/SUB).
- PC2 (10.177.102.19): Procesamiento. Aloja el motor de analitica, el controlador de semaforos y la base de datos de replica local.
- PC3 (10.177.102.11): Almacenamiento y Control. Contiene la base de datos principal y el modulo de monitoreo interactivo del operador.

## Dependencias
Para compilar y ejecutar el sistema, todas las maquinas deben contar con:

- Compilador G++ compatible con C++11 o superior.
- Libreria ZeroMQ (libzmq3-dev).
- Libreria JSON for Modern C++ (nlohmann/json).
- Driver C++ de MongoDB (mongocxx, bsoncxx).
- Herramienta de pruebas de red (iperf3).

## Instrucciones de Compilacion

En PC1 (Sensores y Broker):
```bash
g++ pc1_broker.cpp -o pc1_broker -lzmq -pthread
g++ pc1_sensores.cpp -o pc1_sensores -lzmq -pthread
```

En PC2 (Logica y Replica):
```bash
g++ pc2_db_replica.cpp -o pc2_db_replica -lzmq $(pkg-config --cflags --libs libmongocxx) -pthread
g++ pc2_control_semaforos.cpp -o pc2_control_semaforos -lzmq
g++ pc2_analitica.cpp -o pc2_analitica -lzmq -pthread
```

En PC3 (Base Principal y Monitor):
```bash
g++ -std=c++17 pc3_db_mongo.cpp -o pc3_db_mongo $(pkg-config --cflags --libs libmongocxx) -lzmq -pthread
g++ pc3_monitoreo_consulta.cpp -o pc3_monitoreo_consulta -lzmq
```

## Orden de Ejecucion y Despliegue

Para evitar perdida de mensajes de inicializacion, se debe seguir el orden estricto:

1. En PC3: Iniciar el motor de almacenamiento principal.
```bash
./pc3_db_mongo
```

2. En PC2: Iniciar los servicios de logica y respaldo.
```bash
./pc2_db_replica
./pc2_control_semaforos
./pc2_analitica
```

3. En PC1: Iniciar el broker (elegir un modo) y posteriormente los sensores.
```bash
./pc1_broker base # O usar './pc1_broker hilo' para arquitectura concurrente
./pc1_sensores 10 1 # Frecuencia (s) y cantidad de vias activas
```

4. En PC3: Iniciar la interfaz del operador.
```bash
./pc3_monitoreo_consulta
```

## Mecanismo de Tolerancia a Fallos

Si el PC3 pierde conexion, el servicio de monitoreo queda indisponible temporalmente. Sin embargo, el nodo de Analitica (PC2) continua operando y guardando los registros en la replica local.

Para garantizar la consistencia, Analitica marca cada evento con un id_evento unico que incluye una marca de tiempo en milisegundos. Cuando PC3 se recupera, la replica de PC2 envia los datos almacenados de forma asincrona. La base de datos principal utiliza este ID para filtrar inserciones, ignorando duplicados e insertando unicamente los eventos que se perdieron durante la desconexion.

## Documentación y demo

- Video del funcionamiento: https://youtu.be/QRMAai-IiB4
- Informe de la entrega: [docs/Intro. Sis. Distribuidos - Entrega 2.pdf](docs/)
- Pruebas de rendimiento: [docs/Intro__Sis__Distribuidos___Pruebas_de_Rendimiento.pdf](docs/)
