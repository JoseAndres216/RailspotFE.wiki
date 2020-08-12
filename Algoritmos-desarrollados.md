## Componentes
Para el diseño visual de la página se optó por desarrollar cada una de las secciones como un componente individual, donde cada componente posee subcomponentes que corresponden a los objetos que se muestran visualmente en la página web. De este modo es posible ver que la clase App.js posee unicamente la instanciación de los diferentes componentes, por lo que es posible ver la estructura base que tine la pagina web unicamente analizando el contenido de dicha clase:
![App,js](https://user-images.githubusercontent.com/49073376/89968909-59108b80-dc12-11ea-9881-2aa0ff1eb917.png)![Estructura](https://user-images.githubusercontent.com/49073376/89971107-93c8f280-dc17-11ea-8122-e903dffaa3d9.png)

Asimismo cada uno de estos componentes cuenta con una estructura individual basada en el uso de botones (buttons), pickers (selects) y campos de texto (textFields), que facilitan la interacción con el usuario, el siguiente código representa la estructura de la clase ConsultTickets.js, como ejemplificación de la estructura que posee cada componente:

![ConsultTickets js](https://user-images.githubusercontent.com/49073376/89972083-2a96ae80-dc1a-11ea-876f-118310ea1d5f.png)

Esto se implementó de esta forma con base en el principio "divide y vencerás", ya que al dividir un componente principal en subcomponentes se puede diseñar cada uno por aparte y resulta en una mejor orgranización para el proyecto.