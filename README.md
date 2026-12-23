# Simulador de biblioteca universitaria

Simulación de eventos discretos de una biblioteca con varias colas de espera. Permite armar un escenario, correrlo y ver cuánto se espera en cada servicio, sin tocar el sistema real.

Proyecto universitario (Simulación), 2026. Se puede usar desde una interfaz web o por consola.

## Qué preguntas responde

- ¿Cuánto espera en promedio una persona en cada servicio?
- ¿Qué porcentaje del tiempo está ocupado cada servidor?
- ¿Qué servicio tiene la menor espera?
- ¿Qué pasa si un servicio se interrumpe?
- ¿Qué probabilidad hay de que la cola de información supere cierto largo?
- ¿Qué cambia si parte de la gente pasa después a un servicio nuevo?

## Cómo funciona

La biblioteca tiene cinco servicios: préstamo, devolución, consulta, computadoras e información. Hay un sexto, `nuevo_servicio`, que es opcional. Cada uno tiene su cola, su cantidad de servidores y sus tasas de llegada y de atención por hora.

1. Se programa la primera llegada de cada servicio y las interrupciones.
2. El reloj avanza siempre al próximo evento, usando una cola de prioridad (`heapq`).
3. Cada evento actualiza el estado y puede programar otros.
4. Después de los eventos se guarda una fila del vector de estado.
5. Al terminar se calculan las métricas.

Reglas del modelo:

- Las llegadas y las atenciones siguen una distribución exponencial.
- En el escenario por defecto, devolución se interrumpe cada 240 minutos durante 60.
- Quien llega a un servicio interrumpido vuelve a intentarlo 60 minutos después.
- Si el servicio nuevo está activo, cada persona que termina en otro servicio tiene un 35 % de probabilidad de pasar por él.

## Resultados

- **Métricas por servicio:** personas atendidas, espera promedio, largo promedio de la cola y ocupación de cada servidor.
- **Vector de estado:** el detalle del sistema evento por evento, con el reloj, las colas, los servidores y los acumuladores.

## Tecnologías

| Parte | Tecnologías |
|---|---|
| Motor de simulación | Python, NumPy |
| API | FastAPI, Uvicorn |
| Frontend | React, Vite, Tailwind CSS, Axios |

## Arquitectura

| Archivo | Función |
|---|---|
| [`core/simulador.py`](core/simulador.py) | Reloj, agenda de eventos, vector de estado y métricas |
| [`core/servidor.py`](core/servidor.py) | Cola, servidores y tiempos aleatorios de cada servicio |
| [`core/eventos.py`](core/eventos.py) | Estructura y orden de los eventos |
| [`config/parametros.py`](config/parametros.py) | Escenario por defecto |
| [`api.py`](api.py) | API que recibe un escenario y devuelve los resultados |
| [`main.py`](main.py) | Ejecución por consola |
| [`SimuladorForm.jsx`](frontend/simulador-frontend/src/components/SimuladorForm.jsx) | Pantalla principal del frontend |

## Cómo ejecutarlo

Necesitás Python 3.10 o superior y Node.js 18 o superior. Los comandos son para PowerShell.

### 1. Instalar el backend

Desde la raíz del proyecto:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Correr la simulación por consola

```powershell
python main.py
```

Usa el escenario de [`config/parametros.py`](config/parametros.py) y muestra el resumen por servicio.

### 3. Usar la interfaz web

Levantá la API:

```powershell
uvicorn api:app --reload
```

En otra terminal, desde la raíz, levantá el frontend:

```powershell
cd frontend\simulador-frontend
npm install
npm run dev
```

La interfaz queda en http://localhost:5173 y la documentación de la API en http://127.0.0.1:8000/docs.

## API

`POST /simular` recibe el escenario y devuelve `vector_estado`, `metricas` y `probabilidad_cola_info_mayor_a_3`.

```json
{
  "N": 10000,
  "desde": 1,
  "hasta": 301,
  "duracion_maxima": 720,
  "umbral_cola_info": 3,
  "usar_nuevo_servicio": true,
  "interrupciones": [
    { "servicio": "devolucion", "cada": 240, "duracion": 60 }
  ],
  "servicios": {
    "prestamo": { "tasa_llegada": 20, "servidores": 3, "tasa_atencion": 10 },
    "devolucion": { "tasa_llegada": 15, "servidores": 2, "tasa_atencion": 12 },
    "consulta": { "tasa_llegada": 10, "servidores": 2, "tasa_atencion": 8 },
    "computadoras": { "tasa_llegada": 8, "servidores": 6, "tasa_atencion": 5 },
    "informacion": { "tasa_llegada": 25, "servidores": 2, "tasa_atencion": 15 },
    "nuevo_servicio": { "tasa_llegada": null, "servidores": 1, "tasa_atencion": 7 }
  }
}
```

| Campo | Significado |
|---|---|
| `N` | Cantidad de eventos a simular |
| `desde`, `hasta` | Filas del vector de estado que se devuelven |
| `duracion_maxima` | Minutos en los que se programan interrupciones |
| `umbral_cola_info` | Largo de cola a evaluar en información |
| `usar_nuevo_servicio` | Activa el servicio opcional |
| `tasa_llegada`, `tasa_atencion` | Personas por hora |

## Créditos

Desarrollado en equipo por Manuel Pereira Duarte y Bautista Roffe Apra. Lo trabajamos juntos en local y se publicó desde la cuenta de Bautista.

Repositorio original: [bautistaroffe/Simulacion](https://github.com/bautistaroffe/Simulacion).
