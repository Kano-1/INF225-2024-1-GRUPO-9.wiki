# Objetivos y criterios de éxito del proyecto

El objetivo del proyecto es automatizar el registro de horas para exámenes en el área de imagenología, facilitando así el arduo trabajo del personal de salud. Esto permitirá que, cuando un paciente solicite una consulta, no sea necesario realizar manualmente la tediosa tarea de buscar disponibilidad, reduciendo la sobrecarga de trabajo y eliminando problemas de legibilidad, ya que todo se gestionará digitalmente adicionalmente permitirá a los pacientes gestionar sus horas a través de la plataforma . Además, el sistema almacenará información del paciente y los resultados de las imágenes entregadas por los equipos en un perfil único para así el médico Tecnólogo o Radiólogo puedan visualizar los resultados mediante la plataforma. Por otra parte almacenará información del personal, ya sea disponibilidad, personal en vacaciones, con licencias o permisos administrativos. Cualquier modificación en la agenda, como añadir, eliminar o reprogramar citas, quedará registrada automáticamente. Esto facilitará la generación de estadísticas e informes diarios, semanales, mensuales requeridos por el área de imagenología.

Los criterios para el éxito del proyecto son que al momento de que el paciente llegue con su orden el/la encargado/a de registrar la hora (esto en caso de ser la primera vez para así crear el perfil único del paciente), este/a ingrese los datos del mismo junto a los de la orden y le agende una hora, que esta hora esté dentro de los horarios de realización del examen, que respete el tiempo que tarda el examen  según el tipo, además de que al momento de revisar el registro de horas se muestre claramente quién fue el/la encargado/a que le entregó la hora al paciente.

# Actores relevantes

Los actores relevantes son:

- Pacientes

- Jefe de Unidad Rx

- Secretaria de Unidad Rx

- TENS de Unidad Rx

- Tecnólogo Medico Rx

- Médico Radiólogo Unidad Rx

- Equipo de toma de imágenes 

# Diagrama de contexto

![image](https://github.com/Kano-1/INF225-2024-1-GRUPO-9/assets/121909049/a663c529-7144-44ea-9323-96fb4ecd47e5)

# Modelo de dominio 

![image](https://github.com/Kano-1/INF225-2024-1-GRUPO-9/assets/121909049/f7e3b13c-7f8c-45c7-acd7-9577541e019b)

# Proceso descrito por el cliente

El cliente mencionó que habrán múltiples personas que van a interactuar con el software como son:

-Secretaria/o , TENS , pacientes , quienes van a interactuar con el software principalmente con todo lo relacionado con horas médicas. (Pacientes podrán solicitar sus propias horas una vez se les haya creado su perfil).

-Jefe de unidad , de igual manera estará relacionado con las horas médicas pero sobre todo con los sobrecupos ya que él tendrá la autoridad y el permiso para dar sobrecupo.

-Equipo , el software contendrá las horas correspondiente a cada equipo con su respectivo paciente. Además de interactuar con el software para ingresar el resultado obtenido en la ficha del paciente.  

-Tecnólogo médico y médico Radiólogo, interactuaran con el software con el fin de poder ver los resultados de los exámenes de los pacientes. 

# Historias de usuario

## 1. Crear/modificar perfil único de paciente.

- Como secretaria/o quiero poder crear el perfil único del paciente para almacenar tanto su información personal como médica.

Criterios de aceptación:

- Dado un paciente nuevo cuando solicita agendar una hora, entonces el encargado/a de registrar la hora crea un perfil con la información del paciente la cual quedará en la plataforma.

- Dado un paciente cuando solicita editar información de su perfil, entonces el encargado/a de registrar la hora edita el perfil del cliente mediante la plataforma.

## 2. Ver horarios disponibles.

- Como secretario/a quiero poder ver las horas disponible de cada equipo para poder agendar horas.

Criterios de aceptación:

- Dado un paciente cuando solicita agendar una hora, entonces el encargado/a de registrar la hora podrá ver los horarios disponibles de cada equipo en la plataforma.

- Dado un encargado/a de tomar exámenes cuando quiere revisar los horarios de los equipos, entonces a través de la plataforma podrá ver los horarios de los equipos en los cuales se tomarán exámenes. 