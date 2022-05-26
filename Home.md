Welcome to the senes-proteges wiki!

en esta wiki documentaremos el proceso de creation del proyecto senes-salutem-proteges, 

# PROYECTO
El asilo de ancianos Nueva Vida, Lo ha contratado a usted como Ingeniero en Sistemas
para que desarrolle e implemente un software para gestionar las operaciones del asilo y
llevar el registro de cada uno de sus internos.


Los datos solicitados:

*  Estudios de Factibilidad
*  Análisis de requerimientos
*  Planificación y Asignación de Recursos
*  Metodología de desarrollo (incluyendo todas sus fases)
*  Diagrama de flujo de datos UML, casos de uso, secuencias y estados completamente documentados.
*  Diseño de la arquitectónico
*  UX Design y IU Design del usuario y sus métricas.
*  Funcionamiento completo de la aplicación
*  Utilizar las herramientas de software que desee.
*  Utilizar SGBD (Oracle o SQL server)
*  Solo se calificaran los proyectos que corran en una nube la que mejor les convenga,
el día de entrega es el día del examen oral del área de Análisis, Diseño y Desarrollo.


## modulos:
### Módulo de Reportes.
El sistema debe de generar informes estadísticos, de:
* Los costos de cada citapor paciente, este debe de incluir exámenes de laboratorio y medicamentos.
*  Reporte de Análisis médicos por paciente donde pueda ver su ficha médica. Porque fue recluido y medicamento.
* Reporte de cobros por paciente por rango de fecha (incluir gastos médicos como detalle)
* Reporte de pagos a la fundación
* Reporte de Entradas donaciones y cobros
* Reporte de exámenes médicos realizados por paciente.
* Reporte de medicamentos aplicados por paciente
* Como funcionalidad adicional el sistema deberá enviar un correo electrónico al familiar del paciente cuando se crea una solicitud para un médico informando el estado del paciente y a que medico fue referido para mantenerlo informado de los servicios prestados

### Módulo de Entradas, Salidas y Manejo de Caja.

El sistema deberá registrar el costo total que se le debe a la fundación, en medicamentos,
consultas y exámenes de laboratorio. Es importante llevar un control de cuales citas aún
no están completamente canceladas.

El asilo se maneja por donaciones, la cuales las pueden hacer empresas internacionales,
nacionales, gobierno y personas particulares, pero adicional ah esto los familiares de los
pacientes pagan una cuota mensual por tener a sus familiares en el asilo.

El costo de la cita, de los exámenes de laboratorio, farmacia son cargados a la cuenta del
familiar siempre con el descuento que proporciona la fundación.

Es importante llevar un buen control de las donaciones, cobros y gastos que el asilo. Por
ejemplo, en gastos podemos mencionar algunos, como lo son, pagos de luz, agua.

### los requerimientos:

Actualmente se tiene una ficha por cada uno de los internos donde se lleva un pequeño
control de la psicopatología que padece y los medicamentos que se aplican. Eso si presenta
alguna de ellas, podríamos decir medicinas de cajón. Adicional a eso es necesario poder
llevar el historial médico de cada uno de ellos.

El asilo cuenta con la ayuda de una fundación la cual tiene a su servicio una serie de médicos
con distintas especialidades, farmacia y laboratorio clínico biológico para realizar toda serie
de exámenes. Por esa razón le brinda precios especiales por consulta médica, por laboratorio
y por farmacia a los miembros del asilo.

Es necesario llevar el control en una la ficha medica de cada paciente, esta información es
de suma importancia porque permite ver los padecimientos y enfermedades que cada uno
ha presentado.

Por tal razón la información para cada ficha es la siguiente.
*  Fecha de visita
*  Motivo de visita
*  Médico tratante – (Saber la especialidad)
*  Exámenes de laboratorio que se realizaron
*  Resultados de los exámenes
*  Diagnostico
*  Medicamento aplicado, cantidad y tiempo de aplicación.
*  Observaciones médicas.

El asilo cuenta con un médico general quien es el primero que lo evalúa y determina a que
especialidad será remitido dicho paciente, por lo que es necesario desarrollar una solución
web donde se pueda hacer dichas solicitudes y asignar el enfermero(a) que acompañara al
paciente.

Dichas solicitudes tendrán que aparecer en un módulo que se le proporcionará a la
fundación, para que ellos asignen el horario que el paciente será atendido y el medico
asignado.

Cuando el medico reciba al paciente, deberá de ver la solicitud del paciente y el motivo
porque fue referido dicho paciente, esta solicitud ahora pasa a convertirse en la visita
médica, con todos los requerimientos indicados arriba. 
Tomar en cuenta que este puede tener acceso a la ficha médica del paciente para hacer un análisis de los padecimientos del
paciente.

En caso de necesitar exámenes estos serán asignados a la visita médica para que el asilo
tome en cuenta el costo de dichos exámenes.

En el laboratorio al momento de llegar el paciente, se identifica como paciente del asilo y
realiza los exámenes solicitados. En el laboratorio se podrá tener acceso a la visita médica
del paciente del asilo para que cuando estos están los resultados un espacio los guarde y así
puedan ser consultados por el médico.

Si hubiera algún medicamento a proporcionar, el medico indicara el medicamento en un
área específica y como tomarlo. Luego se puede pasar a farmacia a recoger el medicamento
el cual se asignará a la visita medica para llevar el control del costo