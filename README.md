# Tripleten web_project_around_es

Around The U.S.

Una página web donde puedes compartir los lugares que más te gustan del mundo. Este proyecto hace parte del Sprint 6 de mi formación como desarrollador web y es donde aprendí a darle vida a una página con JavaScript: ventanas emergentes, formularios y tarjetas que se crean, se marcan y se borran en tiempo real.

¿De qué trata?

Around The U.S. muestra un perfil (nombre, descripción y foto) y una galería de tarjetas con paisajes. Puedes editar tu perfil, agregar nuevos lugares, darle "Me gusta" a los que más te gusten, eliminar los que no quieras y ver cada foto en grande, todo sin salir de la página.

¿Qué puedes hacer?

Editar tu perfil: con el botón del lápiz se abre una ventana con tu nombre y descripción actuales ya escritos. Al guardar, la página se actualiza al instante.
Agregar un lugar: con el botón "+" abres un formulario donde escribes un título y el enlace de una imagen. La nueva tarjeta aparece de primera.
Dar "Me gusta": el corazón de cada tarjeta cambia de color al hacer clic, y vuelve a su color original al pulsarlo otra vez.
Eliminar tarjetas: la papelera borra la tarjeta correspondiente.
Ver la imagen ampliada: al hacer clic en una foto se abre una ventana con la imagen en grande y su título.
Datos incompletos: si a una tarjeta le falta el nombre o la imagen, se muestra "Sin título" y una imagen de marcador de posición.

Por ahora los cambios no se conservan al recargar la página.

¿Cómo está hecho?

Todo el código está en scripts/index.js, organizado en bloques para que sea fácil de leer:

Datos: el arreglo initialCards con los seis lugares iniciales.
Elementos del DOM: se seleccionan una sola vez al principio (botones, ventanas, formularios y campos).
Funciones: cada una hace una sola tarea.
openModal() y closeModal() abren y cierran cualquier ventana emergente.
fillProfileForm(), handleOpenEditModal() y handleProfileFormSubmit() se encargan de editar el perfil.
getCardElement() fabrica una tarjeta a partir de un <template> del HTML, con parámetros predeterminados para datos incompletos.
renderCard() coloca la tarjeta al principio del contenedor.
handleCardFormSubmit() crea una tarjeta nueva desde el formulario.
handleLikeClick(), handleDeleteClick() y handleImageClick() manejan el corazón, la papelera y la imagen ampliada.
Eventos: se conecta cada acción del usuario con su función usando addEventListener. Los eventos de las tarjetas se conectan dentro de getCardElement(), para que cada tarjeta, original o nueva, nazca con todo funcionando.
Renderizado inicial: un forEach recorre initialCards y muestra las tarjetas.

Tecnologías

HTML5 (incluyendo la etiqueta <template>)
CSS3 (con metodología BEM para los nombres de las clases)
JavaScript (manipulación del DOM, eventos, parámetros predeterminados)

Lo que aprendí

Crear elementos dinámicamente a partir de un <template> con cloneNode(true).
Separar responsabilidades: una función crea, otra muestra.
Entender por qué los eventos se conectan dentro de la función que fabrica los elementos.
Usar evt.target, closest() y classList.toggle() para responder a lo que hace el usuario.

Ver el proyecto en línea: https://jaiverm426-max.github.io/web_project_around_es/

Hecho por [Jaiver Martinez].
