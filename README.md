# Plataforma de Gestión de Servicios y Portafolio para Freelancers (Myco.dev)

## Descripción

Aplicación web para que los profesionales independientes publiquen su portafolio, reciban solicitudes de servicio y cobren por hitos.

## Stack

| Capa          | Tecnología                                           |
| ------------- | ---------------------------------------------------- |
| Interfaz      | React 19 + Vite                                      |
| API           | Node.js + Express, JWT y control de acceso por roles |
| Base de datos | PostgreSQL 19                                        |
| Pagos         | AZUL (Página de Pago) con simulador local            |
| Gestión       | Git y GitHub             |

## Cómo ejecutarlo

Requisitos: Node.js 22.22 o superior y Docker Desktop abierto.

```bash
npm install
npm run setup     # crea .env con un secreto aleatorio
npm run db:up     # PostgreSQL 19 en el puerto 5433, con datos de prueba
npm run dev       # API en :4000 e interfaz en http://localhost:5173
```

| Comando            | Para qué sirve                                                 |
| ------------------ | -------------------------------------------------------------- |
| `npm test`         | Pruebas de validaciones, permisos y estados                    |
| `npm run build`    | Compila la interfaz                                            |
| `npm run db:reset` | Borra la base local y la crea de nuevo con los datos de prueba |
| `npm run db:down`  | Detiene la base de datos                                       |

Si tu base local ya existía, actualízala sin perder datos (cada migración puede repetirse):

```bash
for f in database/migraciones/*.sql; do docker compose -f database/docker-compose.yml exec -T db psql -U myco -d myco -v ON_ERROR_STOP=1 < "$f"; done
```

## Recorrido principal

1. El freelancer publica un proyecto en **Portafolio**; puede editarlo o eliminarlo después.
2. El cliente lo abre en **Servicios** y envía la solicitud.
3. El freelancer la acepta en **Reservas** y define los hitos.
4. El cliente aprueba el plan y paga un hito en el simulador.
5. Ambos consultan el recibo en **Pagos**.
   
   

## Arquitectura del proyecto

### Patrón elegido

**MVC con capa de servicios**, sobre una arquitectura cliente-servidor. React es la vista; en la API de Express se separan rutas, controladores, servicios y modelos.

### Diagrama de capas

    [ Vista ]          React 19 + Vite: páginas y componentes
                                  |  HTTPS / JSON + JWT
    [ Rutas ]          Express: direcciones de la API, autenticación y roles
                                  |
    [ Controladores ]  Validan la petición y arman la respuesta
                                  |
    [ Servicios ]      Reglas de negocio (hitos = 100 %, estados)  --->  [ Adaptador de pagos ] ---> AZUL o simulador
                                  |
    [ Modelos ]        Consultas SQL
                                  |
    [ Datos ]          PostgreSQL 19

### Estructura de carpetas

    plataforma-freelancers/
    ├── client/src/
    │   ├── pages/            pantallas
    │   ├── components/       componentes reutilizables
    │   ├── services/         llamadas a la API
    │   └── context/          sesión del usuario
    ├── server/src/
    │   ├── routes/
    │   ├── controllers/
    │   ├── services/
    │   ├── models/
    │   ├── middlewares/      JWT y roles
    │   └── adapters/payments/  AZUL y simulador local
    ├── shared/               reglas de validación comunes
    └── database/             script de creación y datos de prueba

### Justificación

El equipo es de una persona y dispone de unas ocho semanas, por lo que se necesita un patrón conocido y con poca ceremonia. MVC separa la interfaz, el control de las peticiones y los datos, y la capa de servicios concentra las reglas que no deben repetirse (la suma de hitos y los estados de reserva y pago), lo que permite probarlas sin levantar la interfaz. El adaptador de pagos permite desarrollar con un simulador mientras llega el acceso a AZUL y cambiar de pasarela sin tocar la lógica de hitos. Se descartó Clean Architecture porque añade capas e interfaces que este alcance no justifica, y MVVM porque React ya maneja el estado con componentes y hooks, sin necesitar una capa ViewModel propia. 
