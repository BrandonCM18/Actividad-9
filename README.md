# 🔄 Problemas Clásicos de Concurrencia y Sincronización

Implementación de tres problemas clásicos de concurrencia en sistemas operativos utilizando JavaScript con interfaces gráficas interactivas.

**Materia:** Seminario de Sistemas Operativos 
**Actividad:** Actividad 9 Problemas de Concurrencia y Sincronización  

---

## 📋 Tabla de Contenidos

- [Descripción General](#-descripción-general)
- [Problemas Implementados](#-problemas-implementados)
  - [1. Barbero Dormilón](#1-barbero-dormilón)
  - [2. Cena de los Filósofos](#2-cena-de-los-filósofos)
  - [3. Productor-Consumidor](#3-productor-consumidor)
- [Características Técnicas](#-características-técnicas)
- [Requisitos](#-requisitos)
- [Instalación y Uso](#-instalación-y-uso)
- [Diagramas de Flujo](#-diagramas-de-flujo)
- [Videos Demostrativos](#-videos-demostrativos)
- [Conceptos Clave](#-conceptos-clave)
- [Autor](#-autor)

---

## 🎯 Descripción General

Este proyecto implementa tres problemas clásicos de la programación concurrente propuestos por Edsger Dijkstra. Cada implementación incluye:

- ✅ Uso de **semáforos** para sincronización
- ✅ **Exclusión mutua** (mutex) para proteger secciones críticas
- ✅ Prevención de **condiciones de carrera**
- ✅ Prevención de **deadlocks** (interbloqueos)
- ✅ **Interfaz gráfica** interactiva
- ✅ **Control de velocidad** ajustable
- ✅ **Estadísticas** en tiempo real
- ✅ **Logs** de eventos

---

## 🧩 Problemas Implementados

### 1. Barbero Dormilón

#### 📖 Descripción del Problema
Una barbería tiene un barbero, un sillón de barbero y una sala de espera con 5 sillas. Cuando no hay clientes, el barbero duerme. Los clientes que llegan despiertan al barbero o se sientan a esperar. Si todas las sillas están ocupadas, el cliente se va.

#### 🔧 Solución Implementada
- **Semáforos utilizados:**
  - `customersSemaphore`: Cuenta clientes esperando
  - `barberSemaphore`: Sincroniza barbero con cliente
  - `mutex`: Protege la cola de espera
  
- **Características:**
  - Simulación de tiempo real (12:00 PM - 8:00 PM)
  - Cada corte dura 30 minutos simulados
  - Flujo realista de clientes (más en horas pico)
  - Control de velocidad 1x-10x
  - Estadísticas: clientes atendidos, rechazados, tiempo promedio de espera

#### 🎮 Controles
- **Agregar Cliente**: Añade un cliente manualmente
- **Iniciar Día**: Inicia simulación automática con llegadas aleatorias
- **Velocidad**: Ajusta la velocidad del tiempo (1x = realista, 10x = rápido)
- **Reiniciar**: Resetea la simulación

#### 📊 Archivo
`barbero-dormilon.html`

---

### 2. Cena de los Filósofos

#### 📖 Descripción del Problema
Cinco filósofos se sientan alrededor de una mesa circular. Entre cada par de filósofos hay un tenedor (5 en total). Para comer, un filósofo necesita ambos tenedores (izquierdo y derecho). El resto del tiempo están pensando.

#### 🔧 Solución Implementada
- **Prevención de Deadlock:**
  - Filósofos con ID **par**: Toman primero tenedor izquierdo, luego derecho
  - Filósofos con ID **impar**: Toman primero tenedor derecho, luego izquierdo
  - Esta estrategia asimétrica **previene el interbloqueo**

- **Características:**
  - 5 filósofos: Platón, Aristóteles, Sócrates, Kant, Nietzsche
  - Visualización circular de mesa y tenedores
  - Estados codificados por color:
    - 🟪 Morado: Pensando
    - 🟥 Rosa: Hambriento
    - 🟢 Verde: Comiendo
  - Control de velocidad ajustable
  - Contador de comidas por filósofo

#### 🎮 Controles
- **Iniciar Simulación**: Comienza la cena
- **Pausar**: Detiene la simulación
- **Velocidad**: Ajusta velocidad de acciones (1x-10x)
- **Reiniciar**: Resetea contadores y estados

#### 📊 Archivo
`cena-filosofos.html`

---

### 3. Productor-Consumidor

#### 📖 Descripción del Problema
Un productor genera datos y los coloca en un buffer compartido. Un consumidor toma los datos del buffer y los procesa. El buffer tiene capacidad limitada (10 espacios).

#### 🔧 Solución Implementada
- **Semáforos utilizados:**
  - `empty`: Cuenta espacios vacíos en buffer (inicial: 10)
  - `full`: Cuenta espacios ocupados en buffer (inicial: 0)
  - `mutex`: Protege acceso al buffer
  
- **Reglas implementadas:**
  - Productor espera si buffer está lleno
  - Consumidor espera si buffer está vacío
  - Exclusión mutua al acceder al buffer
  - Ningún dato se pierde

#### 🎮 Características
- Buffer visual de 10 espacios
- Control de velocidad independiente para productor y consumidor
- Visualización en tiempo real:
  - 🏭 Productor (rosa)
  - 🛒 Consumidor (azul)
  - 📦 Buffer compartido
- Estadísticas:
  - Items producidos
  - Items consumidos
  - Veces que buffer estuvo lleno
  - Veces que buffer estuvo vacío

#### 🎮 Controles
- **Iniciar**: Comienza la simulación
- **Pausar**: Detiene productores y consumidores
- **Velocidad Productor**: Ajusta tiempo de producción (0.5s-6s)
- **Velocidad Consumidor**: Ajusta tiempo de consumo (0.5s-6s)
- **Reiniciar**: Limpia buffer y resetea contadores

#### 📊 Archivo
`productor-consumidor.html`

---

## 🛠️ Características Técnicas

### Tecnologías Utilizadas
- **HTML5**: Estructura
- **CSS3**: Estilos y animaciones
- **JavaScript (ES6+)**: Lógica y concurrencia
- **Programación Asíncrona**: async/await para simular concurrencia

### Implementación de Semáforos
```javascript
class Semaphore {
    constructor(initial) {
        this.count = initial;
        this.waiting = [];
    }

    async wait() {
        this.count--;
        if (this.count < 0) {
            await new Promise(resolve => this.waiting.push(resolve));
        }
    }

    signal() {
        this.count++;
        if (this.count <= 0 && this.waiting.length > 0) {
            const resolve = this.waiting.shift();
            resolve();
        }
    }
}
```

### Prevención de Problemas
| Problema | Solución Implementada |
|----------|----------------------|
| **Condición de carrera** | Mutex para secciones críticas |
| **Deadlock** | Orden asimétrico de recursos (Filósofos) |
| **Inanición** | Algoritmo justo (FIFO en colas) |
| **Buffer overflow** | Semáforo `empty` limita producción |
| **Buffer underflow** | Semáforo `full` bloquea consumo |

---

## 📦 Requisitos

- Navegador web moderno (Chrome, Firefox, Edge, Safari)
- JavaScript habilitado
- No requiere instalación de dependencias
- No requiere servidor web (ejecutable localmente)

---

## 🚀 Instalación y Uso

### Opción 1: Clonar el repositorio
```bash
git clone https://github.com/BrandonCM18/Actividad-9.git
cd concurrencia-sistemas-operativos
```

### Opción 2: Descargar ZIP
1. Descarga el repositorio como ZIP
2. Extrae los archivos
3. Navega a la carpeta extraída

### Ejecutar las simulaciones
Simplemente abre cualquier archivo `.html` en tu navegador:

```bash
# Doble clic en el archivo o abrir con navegador
barbero-dormilon.html
cena-filosofos.html
productor-consumidor.html
```

O arrastra el archivo al navegador.

### Con Visual Studio Code + Live Server
1. Instala la extensión "Live Server"
2. Clic derecho en el archivo HTML
3. Selecciona "Open with Live Server"

---

## 📊 Diagramas de Flujo

### Barbero Dormilón
![Diagrama Barbero Dormilón](/img/DiagramaFlujo1.png)

**Descripción:** Muestra el flujo de sincronización entre el proceso del barbero y los clientes que llegan, incluyendo el uso de semáforos y mutex para evitar condiciones de carrera.

---

### Cena de los Filósofos
![Diagrama Cena de los Filósofos](/img/DiagramaFlujo2.png)

**Descripción:** Ilustra el algoritmo de prevención de deadlock mediante la estrategia asimétrica de toma de tenedores (filósofos pares vs impares).

---

### Productor-Consumidor
![Diagrama Productor-Consumidor](/img/DiagramaFlujo3.png)

**Descripción:** Representa la sincronización entre productor y consumidor usando tres semáforos (empty, full, mutex) para coordinar el acceso al buffer compartido.

---

## 🎥 Videos Demostrativos

### 1. Barbero Dormilón - Demostración
[![Barbero Dormilón](/img/ImagenBarbero.png)](https://youtu.be/PWmfvr36myw)

**Contenido del video:**
- Explicación del problema
- Demostración de la simulación
- Casos: clientes aceptados y rechazados
- Cierre de barbería a las 8 PM
- Estadísticas y control de velocidad

---

### 2. Cena de los Filósofos - Demostración
[![Cena de los Filósofos](/img/ImagenCena.png)](https://youtu.be/SDSTKCJqFNY)

**Contenido del video:**
- Explicación del problema y deadlock
- Estrategia de prevención implementada
- Visualización de estados (pensando, hambriento, comiendo)
- Demostración de que no hay interbloqueo
- Estadísticas de comidas

---

### 3. Productor-Consumidor - Demostración
[![Productor-Consumidor](/img/ImagenProductor.png)](https://youtu.be/E_thTQU8Wr0)


## 👨‍💻 Autor

**[Axel Brandon Chavez Medrano]**
- GitHub: [BrandonCM18](https://github.com/BrandonCM18)
- Email: axel.chavez5039@alumnos.udg.mx

**Materia:** Seminario de Sistemas Operativos   
**Institución:** [CUCEI]  
**Fecha:** Noviembre 2025

---

## 📄 Licencia

Este proyecto fue desarrollado con fines educativos para la materia de Sistemas Operativos.

---

