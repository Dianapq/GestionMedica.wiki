# GESTIÓN DE SERVICIOS CLÍNICOS
Lo que mostrará la plataforma:
 
* Reserva de citas.
* Atención presencial y remota.
* Seguimiento de estado de salud.

●	Pacientes:
* Nombre completo.
* DI
* Fecha nacimiento.
* Info. contacto.
* Historial medico.
* Cobertura de salud.


●	Profesionales Medicos:
* Nombre completo.
* Especialidad.
* Licencia medica.
* Horario de atencion.
* Consultorios asignados.
* Acceso a historias clinicas.
* Acceso a prescripciones.

●	Personal Administrativo (Configuracion de la clínica):
* Gestion de usuarios.
* Horarios disponibles.
* Operacion diaria.


Todos los usuarios acceden mediante credenciales seguras y su actividad queda registrada para garantizar trazabilidad, privacidad y cumplimiento de normas sanitarias y legales.

## **1.Requerimientos Funcionales**
* Registro de Usuarios: el sistema debe permitir el registro y autenticación segura de los usuarios correspondientes a su rol.
* El sistema debe permitir registrar nuevos datos si se requiere actualizar la información personal.
* El sistema debe permitir anexar nueva información en la historia clínica, como diagnósticos y prescripciones y actualizarla una vez finalice la consulta.
* Cada rol debe tener acceso solo a sus funciones correspondientes.
* Visualización de la plataforma para pacientes: los pacientes deben poder visualizar su historial clínico, citas próximas, recetas y prescripciones
* El sistema debe registrar y guardar la actividad de los usuarios para garantizar trazabilidad.
* Los profesionales deben poder crear y actualizar registros clínicos durante la atención médica.
* Reserva de citas médicas: los pacientes deben poder reservar citas médicas según la modalidad (presencial/remota), horario y profesional disponible.
* El sistema debe asignar citas de manera automática teniendo en cuenta la disponibilidad del profesional y consultorio.
* En el sistema se debe poder modificar o cancelar citas cuando se requiera solo por personal autorizado.
* Consultas remotas: el sistema debe verificar la identidad del paciente y registrar el consentimiento informado.
* El personal administrativo debe poder gestionar información como sedes, horarios y consultorios, usuarios y operaciones diarias.
* El sistema debe poder generar reportes a partir de datos simulados para la toma de decisiones y estos deben ser visiblesgpt para poder realizar análisis de patrones de uso y desempeño del sistema.

**Requerimientos No Funcionales**

* Seguridad: el sistema debe garantizar la privacidad de la información cumpliendo con normativas legales y sanitarias.
* Autenticación: debe haber autenticación y control de acceso para cadsa uno de los roles.
* Escalabilidad: se debe generar una plataforma que sea escalable para dar cumplimiento con el requerimiento de uso de diferentes sedes.
* Disponibilidad: el sistema debe estar disponible el 99% del tiempo.
* Rendimiento: la reservación de citas, accesos al historial médico o prescripciones se debe hacer en menos de 2 segundos.
* Eficiencia: el sistema debe poder manejar varias consultas de manera simultánea sin que se vean tiempos de cargue largos, fallas o errores.
* Mantenibilidad: el sistema debe estar desarrollado en TypeScript y debe tener una arquitectura modular para facilitar el mantenimiento, además debe tener un desarrollo en Angular para el frontend y Nest.js para el backend.
* Usabilidad: la interfaz debe ser intuitiva y accesible, cumpliendo con estándares de usabilidad para pacientes de distintas edades.

## **2. Priorización de atributos de calidad.**
* Seguridad (Alta/Alta): la seguridad es prioritaria ya que se trata de información médica confidencial.
* Privacidad (Alta/Alta): existen normas legales y sanitarias como el consentimiento informado o autorización para manipulación de datos.
* Integridad de los Datos (Alta/Alta): La información médica debe estar completa, correcta y protegida.
* Escalabilidad (Alta/Alta): El sistema debe poder expandirse a múltiples sedes sin perder su rendimiento.
* Disponibilidad (Alta/Media): El sistema debe estar activo durante las horas de atención clínica.
* Trazabilidad (Alta/Media): Se debe registrar toda la actividad para auditoría médica y legal.
* Usabilidad (Alta /Media): es importante para la correcta interacción de los usuarios con la plataforma. 
* Mantenibilidad	(Media/Alta): es importante que la plataforma se adapte a futuros cambios.
* Interoperabilidad (Media/Media): permite la integración con EPS, laboratorios, etc.
* Adaptabilidad (Baja/Media): permite que la plataforma sea adaptable para otros tipos de servicio o entornos.

## **3. Definición de ASR’s.**

* Tiempo optimo de reserva de citas.
Descripción: El sistema debe garantizar que las solicitudes de reserva de citas se procesen en un tiempo máximo de 2 segundos, incluso ante concurrencia alta.
Escenario Relacionado: Latencia en Reserva de Citas.

* Tiempo de respuesta para consulta de historial médico.
Descripción: El sistema debe permitir que un paciente consulte su historial clínico completo en un tiempo máximo de 2 segundos desde que realiza la solicitud.
Escenario Relacionado: Latencia en Consulta de Historial Médico.

* Escalabilidad para la expansión de sedes.
Descripción: El sistema debe soportar la incorporación de nuevas sedes médicas sin necesidad de rediseños arquitectónicos, garantizando eficiencia y continuidad operativa.
Escenario Relacionado: Escalabilidad ante Registro de Nuevas Sedes.

* Escalabilidad para incremento masivo de usuarios.
Descripción: El sistema debe escalar automáticamente su capacidad para atender un incremento repentino de usuarios (hasta 3 veces el volumen normal), manteniendo un máximo de error del 5%.
Escenario Relacionado: Escalabilidad bajo Incremento de Usuarios por Campaña de Salud.

* Disponibilidad continua bajo alta concurrencia.
Descripción: El sistema debe mantener al menos el 99% de disponibilidad operacional cuando existan hasta 1000 usuarios concurrentes.
Escenario Relacionado: Disponibilidad en Alta Concurrencia de Usuarios.

* Recuperación automática ante fallos críticos.
Descripción: El sistema debe detectar fallos en servicios críticos y recuperarse automáticamente en un tiempo no superior a 1 minuto.
Escenario Relacionado: Recuperación ante Falla de Servicios Críticos.

## **4. Escenarios de calidad. **

## **5. Justificación de decisiones arquitectónicas.**

La arquitectura del sistema fue diseñada para garantizar el cumplimiento de los requisitos funcionales y no funcionales, especialmente los atributos de calidad priorizados: latencia, disponibilidad y escalabilidad.
* Procesamiento rápido para reservas de citas
Decisión: utilizar mecanismos de encolado y procesamiento optimizado para las reservas de citas médicas. Justificación: para cumplir con el ASR de Tiempo Óptimo de Reserva de Citas, se requiere una arquitectura que minimice tiempos de espera y asegure respuesta en ≤ 2 segundos, incluso bajo alta concurrencia 
* Optimización de consultas para historial clínico
Decisión: implementar consultas eficientes, paginadas o por demanda, sobre los historiales clínicos.
Justificación: para lograr el ASR de Tiempo de Respuesta para Consulta de Historial Médico, es necesario minimizar la cantidad de datos transferidos y optimizar el acceso a la información más relevante.
* Alta disponibilidad para soportar alta concurrencia
Decisión: implementar redundancia de servicios críticos, balanceadores de carga y replicación de bases de datos.
Justificación: para cumplir el ASR de Disponibilidad Continua bajo Alta Concurrencia, es fundamental evitar puntos únicos de falla y distribuir la carga entre múltiples instancias del sistema.
* Mecanismos de recuperación automática ante fallos
Decisión: integrar monitoreo proactivo y recuperación automática de servicios ante fallas (autohealing).
Justificación: para garantizar el ASR de Recuperación Automática ante Fallos Críticos, es clave que el sistema detecte fallos y se recupere solo, manteniendo la disponibilidad requerida.
* Arquitectura modular para escalabilidad de sedes
Decisión: adoptar una arquitectura modular basada en servicios independientes para cada sede.
Justificación: para lograr el ASR de Escalabilidad para la Expansión de Sedes, la modularidad facilita la incorporación de nuevas unidades médicas sin afectar la operación de las existentes.
* Elasticidad para manejar crecimiento masivo de usuarios
Decisión: usar infraestructura escalable dinámicamente (autoescalado horizontal o vertical según demanda).
Justificación: para cumplir el ASR de Escalabilidad para Incremento Masivo de Usuarios, se debe permitir que los recursos se ajusten automáticamente ante aumentos inesperados en la carga del sistema.

## **7. Modelos de Datos**

* Entidades y Relaciones (ER)
* Usuario (id, nombre, email, rol, credenciales, activo)
* Paciente (extends Usuario + documento, fecha_nacimiento, cobertura_id)
* Profesional (extends Usuario + licencia, especialidad_id, horarios)
* Administrador (extends Usuario)
* Sede (id, nombre, dirección, datos_contacto)
* Consultorio (id, sede_id, código, capacidad)
* Cita (id, paciente_id, profesional_id, consultorio_id?, modalidad, motivo, estado, fecha_hora)
* HistoriaClínica (id, paciente_id, profesional_id, cit a_id, diagnósticos, exámenes, observaciones)

Propuesta de Arquitectura Técnica
* Backend (Nest.js)
* Monorepo o microservicios con @nestjs/cli: Auth Module: JWT, Passport, OAuth2.
```
src/
│
├── auth/                # Autenticación, JWT, estrategias
├── usuarios/            # Módulo de usuarios (pacientes, profesionales, admins)
├── citas/               # Gestión de citas médicas
├── historias-clinicas/  # Módulo para historias clínicas
├── sedes/               # Módulo de sedes clínicas
├── dashboard/           # Estadísticas y métricas del sistema
├── common/              # Pipes, guards, interceptors, decorators
└── main.ts              # Punto de entrada

```

* WebSockets/Gateway: notificaciones en tiempo real.

Frontend (Angular)
* Estructura de Módulos:
src/
├── app/
│   ├── auth/                  # Autenticación y guardias
│   ├── dashboard/             # Layout principal y navegación
│   │   ├── pages/             # Vistas principales por módulo
│   │   ├── components/        # Componentes compartidos por módulo
│   │   ├── services/          # Servicios RESTful
│   ├── environment.ts         # URL del API backend

* Servicios HTTP con HttpClient y guardas (RouteGuards) para RBAC.
* UI Library: Angular Material o shadcn/ui con Tailwind.

## **8. Pruebas funcionales para asegurar el correcto ingreso y salida de datos.**

Registro y autenticación de usuarios:
* Caso de prueba: registro de un nuevo paciente, profesional y administrativo.
* Verificación: el sistema debe almacenar los datos y permitir el inicio de sesión.
* Salida esperada: usuario registrado correctamente.
* Caso de prueba: ingresar un usuario con credenciales incorrectas.
* Verificación: el sistema debe mostrar un mensaje de error, acceso denegado.
* Caso de prueba: ingresar un usuario con credenciales correctas.
* Verificación: el sistema debe desplegar el perfil del usuario según su rol correspondiente.

Actualización de datos personales:
* Caso de prueba: un usuario realiza la actualización de su información personal.
* Verificación: el cambio debe reflejarse inmediatamente en su perfil.
* Manejo de historia clínica
* Caso de prueba: se agrega un diagnóstico o prescripción médica durante la consulta.
* Salida esperada: el historial médico debe actualizarse con la nueva información.
* Verificación: consultar la historia clínica después de una actualización para validar que el registro o actualización sea correcto.

Reserva, modificación y cancelación de citas:
* Caso de prueba: reservar una cita eligiendo la modalidad, motivo y el profesional.
* Verificación: el paciente debe poder ver toda la información de la cita en su perfil.
* Caso de prueba: modificar o cancelar una cita.
* Verificación: el paciente o personal autorizado cancela la cita, se debe mostrar mensaje en el perfil del paciente y la agenda se debe actualizar.

Pruebas de roles y permisos correspondientes:
* Caso de prueba: acceso restringido dependiendo del rol.
* Verificación:
Los pacientes no pueden modificar datos administrativos ni historias clínicas ajenas.
Los profesionales solo pueden editar historias clínicas.
El área administrativa puede gestionar usuarios, horarios de citas, pero no tiene permitido modificar historias clínicas.


