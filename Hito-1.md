# 1. Actualización de miembros
José Castro, ROL: 202073550-6, continúa del grupo 6 del paralelo 201.

Bastian Ortega, ROL: 202173547-k , se agrega del grupo 11 del paralelo 201.

Francisco Rebolledo, ROL: 202004556-9 , se agrega del grupo 3 del paralelo 200.

Ian Rossi A., ROL: 202004612-3, continúa del grupo 6 del paralelo 201.

# 2. Alphas
Se usarán los Alpha del estándar Essence, de los cuales consideramos como prioridad en este momento el Equipo y la Forma de Trabajo, por lo cual estos serán vistos antes que los demás Alphas.

## 2.1. Equipo
Debido a que no tenemos continuidad total desde el semestre pasado, tenemos que establecer tanto el
equipo como la forma de trabajo desde 0, por lo que lo evaluaríamos el primero como:

![TEAMS](https://github.com/Kano-1/INF225-2024-1-GRUPO-9/assets/141551596/da7ecf2d-0372-43e8-b402-13e784ee937c)

- Estado actual: Seeded

Medidas concretas y operacionales a implementar para alcanzar el siguiente estado: Podemos aprovechar
el hecho de que todos los miembros del equipo tienen experiencia en ’ponerse al día’ rápidamente para
trabajar en un proyecto nuevo, por lo que solo sería necesario establecer una comunicación directa entre
los miembros de para tener un buen comienzo.

## 2.2. Forma de trabajo
Al igual que en el punto anterior dado que no poseemos continuidad total del semestre pasado tendremos algunos
problemas para iniciar y coordinar nuestras formas de trabajo por lo que debemos partir desde más atras:

![WOW](https://github.com/Kano-1/INF225-2024-1-GRUPO-9/assets/141551596/3ed88fa8-30ea-4ce3-a796-cdddf92c3742)

- Estado actual: Principles Established

Medidas concretas y operacionales a implementar para alcanzar el siguiente estado: Pese a no haber
trabajado juntos antes compartimos mucha experiencia en común, particularmente con el trabajo del
proyecto durante el semestre pasado, al punto que solo necesitamos que los stakeholders esten de acuerdo
con los principios para poder pasar al estado siguiente.

## 2.3. Trabajo
El trabajo en si ya posee avances del semetre anterior por lo que inicia desde una fase superior y todos mantenemos
cierto nivel de conocimiento previo en lo que respecta al trabajo y como manejarlo:

![WORK](https://github.com/Kano-1/INF225-2024-1-GRUPO-9/assets/141551596/8a85d76b-6cbb-4c38-8d86-46cf2838641d)

- Estado actual: Started

## 2.4. Sistema de Software
El Software no posee un diseño pulido al punto de ser utilizado por entidades reales a gusto, mas bien esta en una fase
en la que es aceptable su uso, pero no al nivel deseado por una empresa seria y con necesidades claramente definidas:

![SOFTWARESYSTEM](https://github.com/Kano-1/INF225-2024-1-GRUPO-9/assets/141551596/163dc719-ebda-493c-a7d1-c4f1f3373b44)

- Estado actual: Useable

## 2.5. Requisitos
Tras haber desarrollado el software bajo unas necesidades claras y satisfechas previamente podemos decir que partimos de
un punto aceptable para completar los alphas de requisitos pues si van surgiendo nuevas necesidades las podremos manejar:

![REQUIREMENTS](https://github.com/Kano-1/INF225-2024-1-GRUPO-9/assets/141551596/53727d7c-df2c-4c7a-9b69-e5ab91f609d5)

- Estado actual: Acceptable

## 2.6. Stakeholders
Tras haber sido cambiados de proyecto 2 de nuestros compañeros identificamos que el software desarrollado representa al
equipo de trabajo, pero aun no se siente del todo completo ni de prferencia de los usuarios:

![STAKEHOLDERS](https://github.com/Kano-1/INF225-2024-1-GRUPO-9/assets/141551596/ebc8509f-e4ae-45cb-9c15-9ed8441f6ae9)

- Estado actual: Represented

## 2.7. Oportunidades
Tras analizar el proyecto vemos que necesitamos arreglar aplunas partes de este para trabajar correctamente pero tenemos
confianza en que después de estar todos al día con el trabajo se verá una clara mejoría en el diseño del proyecto:

![OPPORTUNITY](https://github.com/Kano-1/INF225-2024-1-GRUPO-9/assets/141551596/7afc0fdd-20cb-4e9f-bfa0-a2a9ca53c3a4)

- Estado actual: Solution Needed

# 3. Riesgos

Riesgo a nivel de software(Ordenados por Prioridad):

1. No soporta la concurrencia, es decir si se ingresan 2 horas a la misma vez y para la misma fecha y hora, este
no sabra como proceder con las peticiones y se generará una hora duplicada en el sistema. Una forma de solucionar
este riesgo seria buscar un método tal que se esté constantemente verificando las horas y sus posibles duplicados,
tal que si ocurre se mande un mensaje de error y pida agendar la hora otra vez.

2. El software posee riesgos de que si se pierde u olvidan las cuentas de usuario administrador estos deberan ser
creados mediante la base de datos, es decir, un posible cliente no tendria forma de recuperarlos sin ayuda. Una forma
de arreglar este error podria ser el recuperar las contraseñas mediante un correo de verificación opcional en la 
pestaña de inicio de sesión como ocurre en otras web apps.

3. Un riesgo menos importante pero digno de destacar es la posibilidad de que se caiga o pierdan datos desde la base
de datos y con esto se pueda caer en un problema a gran escala con las horas en el sistema. Este riesgo si bien suena
muy perjudicial para el cliente se ve mediado por el distribuidor de la base de datos, tal que existen copias de
seguridad e incluso se podria generar un guardado de las horas más proximas por si el error en la BD perdura un tiempo.
