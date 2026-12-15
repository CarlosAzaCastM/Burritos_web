<p align="center"><img src="imgs/LogoBurritosDeLaAbuela.png" alt="Burritos Web" width="120"></p>

# Burritos Web

Aplicación web en Python con Flet para pedir burritos: registro e inicio de sesión de alumnos, menú de sabores, control de stock y envío del pedido por WhatsApp.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flet-FF4C6A?style=flat-square" alt="Flet">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="WhatsApp">
</p>

## Características principales

- **Registro e inicio de sesión** de usuarios con matrícula, aula y salón (incluidos aula y salón de inglés).
- **Menú de burritos** con sabores como chicharrón rojo, chicharrón verde y el sabor del día (carnitas, tinga, deshebrada, papas con picadillo o pastor).
- **Pedido por WhatsApp**: el pedido se arma como mensaje con cantidades, lugar de entrega, tipo de pago y total, y se abre en WhatsApp (`wa.me`) listo para enviar.
- **Control de stock**: activación y desactivación de la existencia de cada sabor.
- **Administración de productos**: CRUD de burritos (`crudBurritos.py`).
- **Corte, pedidos y detalles**: pantallas de consulta de cortes y pedidos realizados.
- **Actualización de datos** del usuario y pantalla de desarrolladores.

## Tech Stack

- **Frontend / app:** Python con [Flet](https://flet.dev/) (interfaz web, `view=ft.WEB_BROWSER`).
- **Base de datos:** PostgreSQL, accedida con `psycopg2` desde `db.py`.
- **Mensajería:** enlaces `wa.me` de WhatsApp para enviar el pedido.

## Instalación y uso

Requisitos: Python 3 y acceso a una base de datos PostgreSQL con el esquema del proyecto.

```bash
# Instalar dependencias
pip install -r requirements.txt

# Ejecutar la aplicación (se abre en el navegador)
python main.py
```

> **Nota:** la conexión a la base de datos se configura en `main.py` (parámetros `dbname`, `user`, `password`, `host` y `port` de la clase `Database`). Ajusta esos valores a tu propio entorno antes de ejecutar; se recomienda moverlos a variables de entorno y no versionar credenciales reales.

## Estructura del proyecto

```
main.py                  # Punto de entrada y navegación entre vistas
inicio_sesion.py         # Inicio de sesión
registro.py              # Registro de usuarios
menu.py                  # Menú y pedido de burritos
menu_elecciones.py       # Menú principal de opciones
actulizar.py             # Actualización de datos del usuario
corte_pedido_detalles.py # Corte, pedidos y detalles
stock_burritos.py        # Control de existencia por sabor
crudBurritos.py          # CRUD de productos
developers.py            # Pantalla de desarrolladores
audio.py                 # Vista de audio
whatstest.py             # Envío del pedido por WhatsApp
db.py                    # Capa de acceso a PostgreSQL
imgs/                    # Logotipos del proyecto
```

## Integrantes del proyecto

- Castañeda Muñoz Carlos Azael — CarlosAzaCastM
- Salas Hernandez Adolfo Yahir — 240508
- Romo Peralta Luis Fernando — 230193
- Santillan Castañeda Oscar Fernando — 240299
