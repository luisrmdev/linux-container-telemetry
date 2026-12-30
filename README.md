# Sistema de Telemetría y Control de Contenedores en Linux

Módulo de kernel de Linux en C y daemon controlador en Go para monitorear memoria y CPU de contenedores Docker en tiempo real. El sistema regula automáticamente la cantidad de contenedores activos según su perfil de carga y persiste métricas históricas en Valkey para su visualización en Grafana.

## Arquitectura

Diagrama de despliegue bajo notación UML 2.5.1 que separa los componentes por entorno de ejecución dentro del host Linux: espacio de kernel, espacio de usuario y motor Docker.

```mermaid
flowchart TB
    subgraph host["«device» Host Linux"]
        subgraph kernel["«executionEnvironment» Espacio de Kernel"]
            mod["`«component»
            **Módulo de Telemetría**
            Lenguaje C`"]
            proc["`«artifact»
            /proc/continfo_pr1_so1_202202331`"]
            mod -.->|"«expose»"| proc
        end

        subgraph userspace["«executionEnvironment» Espacio de Usuario"]
            cron["`«artifact»
            Cronjob Generador de Carga
            Bash`"]
            daemon["`«component»
            **Daemon Controlador**
            Lenguaje Go`"]
        end

        subgraph docker["«executionEnvironment» Docker Engine"]
            workload["`«artifact»
            Contenedores de Carga`"]
            valkey["`«component»
            **Valkey**
            TCP 6379`"]
            grafana["`«component»
            **Grafana**
            HTTP 3000`"]
        end
    end

    cron -.->|"«create»"| workload
    daemon -.->|"«read»"| proc
    daemon -.->|"«signal» SIGKILL / prune"| workload
    daemon -->|"Protocolo Redis / TCP 6379"| valkey
    grafana -->|"Protocolo Redis / TCP 6379"| valkey
```

## Cómo funciona

- **Telemetría directa desde el kernel:** El [módulo en C](kernel/modulo_telemetria.c) consulta las estructuras internas de memoria y procesos de Linux para obtener PID, línea de comandos, memoria virtual, memoria residente y tiempo de CPU. Expone cada lectura en formato CSV mediante un archivo virtual en /proc.
- **Generación de carga:** El [script generador en Bash](scripts/generador_contenedores.sh) corre vía cron cada dos minutos y levanta cinco contenedores Docker aleatorios entre perfiles de alto consumo de RAM, alto consumo de CPU y bajo consumo.
- **Control y equilibrio de poblaciones:** Cada veinte segundos, el [daemon en Go](daemon/main.go) clasifica y ordena los contenedores por consumo para mantener un máximo de tres de bajo consumo y dos de alto consumo. Al superar el umbral, envía SIGKILL al mayor consumidor del grupo dominante para equilibrar CPU y RAM y limpia los contenedores detenidos.
- **Persistencia histórica en Valkey:** La memoria global del host se actualiza en cada ciclo como estado actual, mientras que los mayores consumidores se guardan en conjuntos ordenados junto a un contador acumulado de eliminaciones. Así Grafana conserva el historial incluso después de que un contenedor es detenido.

## Estructura del repositorio

```text
.
├── Documentación/
│   ├── Manual_Tecnico.md
│   └── Manual_Usuario.md
├── daemon/
│   ├── go.mod
│   ├── go.sum
│   └── main.go
├── docker/
│   └── docker-compose.yml
├── kernel/
│   ├── Makefile
│   └── modulo_telemetria.c
└── scripts/
    ├── cargar_modulo.sh
    └── generador_contenedores.sh
```

## Requisitos

- Linux con cabeceras del kernel instaladas para la versión en uso, GCC y Make.
- Go 1.25 o superior.
- Docker y Docker Compose v2.
- Servicio cron activo y privilegios de superusuario.

## Instalación y ejecución

### 1. Compilar y verificar el módulo de kernel

Compila el módulo, insértalo en el kernel y verifica la salida de métricas en el archivo virtual de telemetría:

```bash
cd kernel
make
sudo insmod modulo_telemetria.ko
cat /proc/continfo_pr1_so1_202202331
```

### 2. Iniciar el daemon controlador

Descarga las dependencias de Go e inicia el daemon con privilegios de superusuario. Al arrancar, levanta Valkey y Grafana con Docker Compose, ejecuta el script de compilación y carga del módulo de kernel y registra el cronjob generador de contenedores cada dos minutos:

```bash
cd daemon
go mod download
sudo go run main.go
```

### 3. Configurar y visualizar en Grafana

Abre http://localhost:3000 e inicia sesión con el usuario admin y la contraseña admin. Agrega una fuente de datos Redis apuntando al servicio valkey en el puerto 6379 para consultar las métricas de memoria y los rankings históricos de consumo.

### 4. Detener y limpiar el entorno

Finaliza el daemon con Ctrl+C para que elimine automáticamente la tarea programada en crontab antes de salir. Luego descarga el módulo del kernel y detén los servicios de Docker:

```bash
sudo rmmod modulo_telemetria
docker compose -f docker/docker-compose.yml down
```

## Limitaciones conocidas

- **Clasificación por línea de comandos:** Los perfiles se identifican buscando patrones en el comando de ejecución en lugar de inspeccionar espacios de nombres o grupos de control de Linux.
- **Rutas absolutas en el arranque:** El controlador en Go y el script de carga del módulo conservan rutas fijas del entorno original de desarrollo y requieren ajuste antes de correr en otra máquina.
- **Limpieza global en Docker:** La purga al cierre de cada ciclo elimina cualquier contenedor detenido en el host, no únicamente los creados por la simulación.
- **CPU acumulada:** El módulo reporta ticks acumulados por proceso en lugar de un porcentaje instantáneo calculado entre dos muestras.

## Documentación adicional

- [Manual técnico](Documentación/Manual_Tecnico.md): flujo interno del algoritmo de control y secuencia de escritura y lectura en Valkey.
- [Manual de usuario](Documentación/Manual_Usuario.md): comandos de compilación, carga del módulo y conexión del tablero en Grafana.

## Contexto

Proyecto desarrollado en la Facultad de Ingeniería de la Universidad de San Carlos de Guatemala para el curso de Sistemas Operativos 1.
