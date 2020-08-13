### Componentes
Para el diseño visual de la página se optó por desarrollar cada una de las secciones como un componente individual, donde cada componente posee subcomponentes que corresponden a los objetos que se muestran visualmente en la página web. De este modo es posible ver que la clase App.js posee unicamente la instanciación de los diferentes componentes, por lo que es posible ver la estructura base que tine la pagina web unicamente analizando el contenido de dicha clase:
![carbon (6)](https://user-images.githubusercontent.com/51096767/90191416-723a4900-dd86-11ea-9eb9-21b4285fe0ff.png)
![Estructura](https://user-images.githubusercontent.com/49073376/89971107-93c8f280-dc17-11ea-8122-e903dffaa3d9.png)

Asimismo cada uno de estos componentes cuenta con una estructura individual basada en el uso de botones (buttons), pickers (selects) y campos de texto (textFields), que facilitan la interacción con el usuario, el siguiente código representa la estructura de la clase ConsultTickets.js, como ejemplificación de la estructura que posee cada componente:

![carbon (5)](https://user-images.githubusercontent.com/51096767/90191231-1bcd0a80-dd86-11ea-9404-d664c29c5cbe.png)

Esto se implementó de esta forma con base en el principio "divide y vencerás", ya que al dividir un componente principal en subcomponentes se puede diseñar cada uno por aparte y resulta en una mejor orgranización para el proyecto.