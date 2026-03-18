# OdontoWeb
Sistema de gestión de citas odontológicas. Es una solución web que elimina la dependencia de agendas físicas y procesos manuales.
# Introducción
La gestión de citas en un consultorio puede ser un problema si no se lleva a cabo correctamente. Muchos consultorios odontológicos todavía dependen de agendas físicas, o métodos manuales que pueden ocasionar problemas como la doble reserva de horarios, la pérdida de citas o el olvido de los pacientes.

DentaBook es un sistema sencillo que permite a los pacientes agendar sus propias citas en línea, sin necesidad de llamar, y ayuda al personal del consultorio a mantener una buena organización de forma más sencilla.

# Descripción general 
Nombre:  
 DentaBook.

**Problema que resuelve.**   
Existen diferentes problemas a los que se enfrenta un consultorio cuando realiza la agenda de citas de forma común. Estos son algunos de los problemas que se resuelven utilizando DentaBook:  
* Pérdida de tiempo y recursos: Agendar citas de forma manual, puede ocasionar errores como la doble reserva en un mismo horario, o la perdida de citas, lo que genera huecos en la agenda y pérdida de ingresos.  
* Falta de accesibilidad para el paciente: Los pacientes solo pueden agendar reprogramar o cancelar una cita en horario de oficina, lo cual es una desventaja que puede llegar a ocasionar la deslealtad del paciente.  
* Altas tasas de inasistencia: Sin un sistema de recordatorios automatizados, es común que los pacientes olviden sus citas, lo que afecta la productividad del consultorio.  
* Información del paciente desordenada: Muchas veces, la historia clínica del paciente está por un lado y la agenda por otro. Esto hace difícil planificar tratamientos largos que necesitan varias citas o preparar con tiempo el material que se va a usar.  
* Ineficiencia administrativa: Cuando el personal dedica tiempo a tareas repetitivas como llamar para confirmar citas, les quita tiempo para realizar otras funciones importantes.   

**Usuarios principales**  
El sistema tiene tres perfiles de usuarios, cada uno con sus propias necesidades:  
**Paciente**  
Es la persona que busca atención odontológica. Necesita poder ver los horarios disponibles, agendar, cambiar o cancelar sus citas de forma fácil, y recibir recordatorios para no olvidar sus turnos.  
**Asistente / Recepcionista**  
Es quien maneja la agenda y atiende a los pacientes en el día a día. Su labor incluye gestionar la agenda de los odontólogos, registrar citas por teléfono o presencialmente, confirmar o rechazar solicitudes, y mantener actualizada la información básica de los pacientes.  
**Odontólogo**  
Es el profesional que atiende las consultas. Necesita ver su agenda diaria y semanal de forma clara, conocer el historial de citas de cada paciente y el motivo de la consulta, y poder bloquear horarios cuando no esté disponible por vacaciones, estudios o ausencias.  

**Objetivo general**  
Desarrollar un sistema de gestión de citas en línea para consultorios odontológicos que permita automatizar y optimizar la reserva de turnos. Se busca mejorar la experiencia del paciente, reducir la carga administrativa del personal y disminuir las inasistencias, para lograr un consultorio más eficiente y productivo.  

# Producto
**Funcionalidades principales**  
**Agendamiento en línea para pacientes:** Los pacientes pueden ver horarios disponibles y reservar, cambiar o cancelar sus citas sin necesidad de llamar por teléfono. 
**Gestión de agenda para el consultorio:** El recepcionista y el odontólogo pueden visualizar todas las citas agendadas y próximas de forma clara y ordenada.  
**Control de disponibilidad:** El odontólogo puede bloquear horarios por vacaciones, estudios o ausencias.  
**Información del paciente vinculada:** Se busca conectar la cita con el historial del paciente para una mejor planificación de tratamientos.  
**Acceso diferenciado:** Existe un apartado especial para administradores donde pueden ver todas las citas y el tipo de caso de cada paciente.  

**Requisitos basicos**  
* Navegación: La página debe ser accesible desde ordenadores y dispositivos móviles.  
* Disponibilidad en tiempo real: El sistema debe mostrar únicamente los horarios que estén libres y evitar la doble reserva.  
* Validación de datos: No se deben permitir fechas pasadas, formatos de correo incorrectos o campos vacíos.  
* Seguridad: Un paciente no puede ver los datos de otro paciente.  
* Notificaciones: El sistema debe enviar recordatorios automáticos para reducir las inasistencias.  

**Caracteristicas del software**  
Tipo de aplicación: Página web.  
Tecnologías utilizadas:  
* Frontend: HTML5, CSS3, JavaScript.  
* Backend: PHP.  
* Base de datos: MySQL.  
Diseño: Prototipos creados en Figma para asegurar una interfaz intuitiva.  
Control de versiones: Uso de Git y GitHub para gestionar los cambios y evitar pérdidas de código.  
Estándares de codificación:  
* HTML semántico.  
* CSS con metodología BEM.
*  PHP con estándar PSR-12.  
JavaScript claro y ordenado. 

**Criterios de calidad**  
* Confiabilidad: El sistema debe evitar errores como la doble reserva de horarios mediante control de concurrencia en la base de datos.  
* Usabilidad: Las pruebas con usuarios reales deben demostrar que el proceso de agendado es intuitivo y fácil de entender.  
* Mantenibilidad: El código debe ser limpio y seguir estándares para que cualquier desarrollador pueda modificarlo en el futuro.  
* Integridad de datos: La conexión entre la aplicación y la base de datos debe ser estable y segura.  
* Pruebas exhaustivas: Se realizarán pruebas unitarias, de integración y de aceptación para garantizar que todo funcione como se espera.  

**¿Que haria que el producto fracase?**  
* Que tenga dobles reservas: Si dos pacientes agendan el mismo horario por error, el sistema pierde toda su credibilidad.  
* Que sea difícil de usar: Si los pacientes o el personal del consultorio no entienden cómo funciona, nadie lo va a querer usar.  
* Que no cumpla los plazos de entrega: Un retraso significativo puede afectar la confianza del cliente o la calificación del proyecto.  
* Que tenga errores graves: Por ejemplo, que no lleguen los recordatorios, que se pierdan citas agendadas o que los datos de los pacientes queden expuestos.  
* Mala conexión con la base de datos: Si la página falla seguido o los datos no se guardan correctamente, el consultorio no podrá confiar en el sistema.  
* Pérdida de código: Si no se usa correctamente el control de versiones y se pierde trabajo avanzado, el proyecto puede retrasarse gravemente o no terminarse.
## Tecnologías
- Base de datosd MySQL, diseñada para proteger la integridad de los datos y el historial clínico.
- PHP para el desarrollo del backend bajo el estándar PSR-12
- Interfaz desarrollada con HTML5, CSS3 y Javascript para validaciones dinàmicas en tiempo real.
- Prototipado diseñado en Figma

## Propósito 
+ Reducción de inasistencias: Implementando un sistema de recordatorios automatizados, mejoramos la puntualidad
+ Accesibilidad total: Los usuarios pueden agendar, reprogramar o cancelar citas fuera del horario de oficina desde cualquier dispositivo.
+ Control de reservas: Mediante el control de concurrencias en la basre de datos, se evita que dos pacientes ocupen el mismo horario.

## Perfiles de usuario
1. Paciente: Gestiona sus propias citas.
2. Asistente: Administra la agenda global y confirma solicitudes.
3. Odontólogo: Visualiza su cronograma diario y recibe movitos de atención.
