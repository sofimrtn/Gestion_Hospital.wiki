# Descripción del sistema
El sistema desarrollado es una aplicación de ordenador para gestionar un centro de atención primaria. Desde la aplicación, se podrá tanto registrar médicos como pacientes, además de poder gestionarlos.   

En el caso de los médicos, desde la propia aplicación se podrá dar de alta a un médico, modificar sus datos e incluso darlo de baja. Respecto a su gestión, el administrador o gestor que use dicha aplicación podrá asignar a dichos médicos jornadas laborales en las que tenga que trabajar y días de vacaciones, en los que se incluye tanto vacaciones asignadas al propio médico como días libres que, por ley, dicho médico pueda solicitar. Además, también se le podrán asignar citas desde dicha aplicación, avisando en caso de que dicho médico no trabaje en el horario y fecha de la cita. 
 
Respecto a los pacientes, de nuevo el sistema nos ofrece la posibilidad de darlos de alta, modificarlos y darlos de baja. Sobre su gestión, desde la aplicación, además de poder asignarle la cita con el médico o los médicos correspondientes, el propio médico podrá modificar tanto en el propio horario de la cita como en otro momento posterior, datos relativos a dicha cita, los cuales se almacenarán en el propio historial del paciente.  

Como medida de seguridad básica, el sistema posee un log de registro de actividad en la aplicación, de forma que se tenga constancia de que usuarios acceden o modifican distintos datos o registros de la aplicación. Es decir, si una cita de un paciente se modifica, o su propio historial, el sistema guarda un registro con el id del usuario que accede e información de los datos que modifica (Todo esto con la fecha y la hora en la que sucede).

