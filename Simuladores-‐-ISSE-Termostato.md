# ISSE_Simuladores

Simuladores HIL (Hardware-in-the-Loop) para testing del sistema ISSE_Termostato en Raspberry Pi.

## Descripción

Conjunto de aplicaciones desktop PyQt6 que simulan sensores y proporcionan interfaz de usuario para testing sin hardware físico.

## Arquitectura

```mermaid
  graph TD
    %% Definicion de Nodos Fisicos
    subgraph Desktop ["🖥️ Escritorio (Mac/PC)"]
        direction TB
        subgraph SimEnv ["Entorno de Simulacion"]
            ST["<b>Simulador Temperatura</b><br/>(TCP Server :14001)"]
            SB["<b>Simulador Batería</b><br/>(TCP Server :14002)"]
            UX["<b>UX Termostato</b><br/>(TCP Server :14003/4)"]
        end
    end

    subgraph RPi ["🍓 Raspberry Pi"]
        subgraph OS ["Raspbian OS"]
            App["<b>ISSE_Termostato</b><br/>(TCP Client)"]
        end
    end

    %% Definición de Conexiones (Flujo de Solicitud)
    App -- "Socket Puro" --> ST
    App -- "Socket Puro" --> SB
    App -- "Socket Puro" --> UX

    %% Estilos para mayor claridad visual
    style Desktop fill:#f5f5f5,stroke:#333,stroke-width:2px
    style RPi fill:#fff0f0,stroke:#d00,stroke-width:2px
    style App fill:#fff,stroke:#333,stroke-width:1px
``` 

## Productos

| Producto | Descripción | Puerto |
|----------|-------------|--------|
| **Simulador Temperatura** | Simula sensor de temperatura | 14001 |
| **Simulador Batería** | Simula sensor con carga/descarga | 14002 |
| **UX Termostato** | Interfaz de usuario del termostato | 14003/14004 |

## Requisitos

- Python 3.12+
- PyQt6
- pyqtgraph

## Instalación

```bash
git clone https://github.com/vvalotto/ISSE_Simuladores.git
cd ISSE_Simuladores
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Uso

```bash
# Simulador de Temperatura
python simulador_temperatura/run.py

# Simulador de Batería
python simulador_bateria/run.py

# UX Termostato
python ux_termostato/run.py
```

## Configuración

Editar `config.json` para ajustar IP de Raspberry Pi y parámetros de simulación.

## Estructura

```
ISSE_Simuladores/
├── simulador_temperatura/    # Producto 1
├── simulador_bateria/        # Producto 2
├── ux_termostato/            # Producto 3
├── compartido/               # Código reutilizable
├── config.json               # Configuración de red
└── requirements.txt          # Dependencias
```

## Quality Gates

Cada producto mantiene estándares de calidad:
- Complejidad Ciclomática promedio ≤ 10
- Índice de Mantenibilidad > 20
- Pylint Score ≥ 8.0

## Simuladores

- [Simulador de Temperatura](README-simulador-temperatura)
- [Simulador de Batería](README-simulador-batería)

## Autor

Victor Valotto - Diciembre 2025

## Licencia

Proyecto académico - ISSE
