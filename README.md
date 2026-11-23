# Tripleten web_project_around_es

Around The U.S.

Una página web donde puedes compartir los lugares que más te gustan del mundo. Este proyecto hace parte del Sprint 6 de mi formación como desarrollador web y es una de las piezas con las que voy practicando cómo darle vida a una página con JavaScript.

¿De qué trata?

Around The U.S. muestra un perfil (nombre, descripción y foto) y una galería de tarjetas con paisajes. La idea es que cualquier persona pueda editar su perfil, agregar nuevos lugares y ver las fotos en grande, todo sin salir de la página.

¿Qué funciona hasta ahora?

En esta etapa del proyecto trabajé con la ventana emergente "Editar perfil":

Abrir la ventana: al hacer clic en el botón del lápiz, aparece la ventana de edición.
Cerrarla: con el botón de la X, la ventana se cierra. Si escribiste algo y cierras así, los cambios no se guardan.
Formulario con datos actuales: al abrirla, los campos "Nombre" y "Acerca de mí" ya vienen rellenos con lo que se ve en la página.
Guardar cambios: al presionar "Guardar" (o la tecla Enter), el perfil se actualiza al instante y la ventana se cierra sola.

¿Cómo lo hice?

Todo el código está en scripts/index.js y lo organicé en bloques para que sea fácil de leer:

Datos: el arreglo initialCards con los seis lugares iniciales.

Elementos del DOM: selecciono una sola vez los elementos que necesito (botones, ventana, formulario y campos).

Funciones: cada una hace una sola tarea.

openModal(modal) y closeModal(modal) abren y cierran cualquier ventana emergente. Las hice reutilizables para usarlas
luego con las otras dos ventanas.

fillProfileForm() rellena los campos con los datos actuales del perfil.

handleOpenEditModal() rellena el formulario y después abre la ventana.

handleProfileFormSubmit(evt) guarda lo escrito en el perfil y cierra la ventana.

Eventos: al final conecto cada acción del usuario con su función usando addEventListener.

Tecnologías:

HTML5

CSS3 (con metodología BEM para los nombres de las clases)

JavaScript (manipulación del DOM y manejo de eventos)
