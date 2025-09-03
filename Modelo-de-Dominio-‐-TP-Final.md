![Imagen final del Diagrama de Clases](<img width="2372" height="1624" alt="image" src="https://github.com/user-attachments/assets/61fc812d-b697-4514-835b-2d133f9340df" />)
Usuario — Entity-Aggregate Root
-Modela la cuenta de una persona (nombreUsuario, mail)
Tiene identidad estable (UsuarioId), cambia en el tiempo (foto, contraseña).
y es aggregate root a su vez porque es el punto de entrada para cosas del usuario.

Administrador / UsuarioComun — (roles del usuario)
Modelan tipos de rol.

Destino — Entity-Aggregate Root
Modela un lugar turístico (nombre, país, población).
Es entity ya que tiene identidad estable. 
Es aggregate root porque: agrupa información y reglas de negocio sobre sus calificaciones y comentarios

ListaSeguimiento — Entity-Aggregate Root
Es la colección/favoritos del usuario.
Es entity ya que consideramos que tiene identidad estable. 
Es aggregate root porque contiene ítems (ids de destinos).

Comentario — Entity
Modela el texto que un usuario deja sobre un destino.
Es entity ya que dos comentarios iguales, no siempre son del mismo usuario por ejemplo.

Calificacion — Entity
Modela el puntaje que un usuario asigna a un destino.
Es entity ya que por ejemplo dos calificaciones iguales no significan que son el mismo objeto o provienen de la misma persona. 


Notificacion — Entity
Modelan propuestas/novedades que serán enviadas al usuario. 
Es una entity porque son particulares a cada usuario. 

Metrica — Value Object
Modela métricas de uso (cantidad de búsquedas, tiempos promedio).
Es VO ya que no precisa ser un objeto unico (entity) sino que lo importante son los valores de sus atributos.


LogEntry — Value Object
Modela un dato estructurado de log/auditoría que el servicio administra.
Es VO ya que no tiene identidad única, si dos entradas son exactamente iguales, son indistinguibles.

AdministradorService — Service
Modela lógica que no cabe naturalmente en una sola entidad (p. ej., tareas administrativas, auditoría). Orquesta repos/ARs.

NotificacionService — Service
Modela caso de uso de emitir y marcar notificaciones (puede integrar email/push).
Es service ya que esta accion no pertenece solo a una entidad

DestinoRepository / ListaSeguimientoRepository / NotificacionRepository — Repository
Son los accesos a almacenamiento de las aggregate root.

Las clases se relacionan de la siguiente manera:
Usuario (AR) :  contiene Roles, se relaciona con ListaSeguimiento (AR) y Notificacion.
Destino (AR):  contiene Comentario y Calificacion.
ListaSeguimiento (AR) :referencia a Destino (AR).
Notificacion (Entity) : pertenece a Usuario.
AdministradorService : coordina operaciones globales sobre Usuario, Destino, LogEntry.
NotificacionService : Se encarga del envío y manejo de Notificacion.
Repositories : persisten los Aggregate Roots (Usuario, Destino, ListaSeguimiento).
Forma parte de un único bounded context porque todas las clases comparten un mismo lenguaje (usuarios, destinos, listas, comentarios, notificaciones) y resuelven un solo dominio: la experiencia turística/social de los usuarios.