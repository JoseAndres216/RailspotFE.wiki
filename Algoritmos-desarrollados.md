### Componentes
Para el diseño visual de la página se optó por desarrollar cada una de las secciones como un subcomponente individual, donde cada subcomponente posee aua respectivos inputs en forma de objetos de Material UI, que corresponden a los objetos que se muestran visualmente en la página web. De este modo es posible ver que la clase App.js posee unicamente la instanciación de los diferentes subcomponentes, por lo que es posible ver la estructura base que tine la pagina web unicamente analizando el contenido de dicha clase:


![App](https://user-images.githubusercontent.com/49073376/90192971-3fda1d00-dd81-11ea-92ac-f061c95276cf.png)

Sin embargo, algunos de estos componentes se despliegan en un "efecto acordeón", ya que un subcomponente es capaz de desplegar otros subcomponentes basandose en cambios de estado (atributo "show" de la clase).
Asimismo cada uno de estos componentes cuenta con una estructura individual basada en el uso de botones (buttons), pickers (selects) y campos de texto (textFields), que facilitan la interacción con el usuario, el siguiente código representa la estructura de la clase AdminLogin.js, como ejemplificación de la estructura que posee cada subcomponente y del despliegue de otros subcomponentes a partir de un subcomponente base:

![AdminLogin](https://user-images.githubusercontent.com/49073376/90192850-01dcf900-dd81-11ea-9f2c-2c276848e595.png)

Esto se implementó de esta forma con base en el principio "divide y vencerás", ya que al dividir un componente principal en subcomponentes se puede diseñar cada uno por aparte y resulta en una mejor orgranización para el proyecto, además, a la hora de analizar el funcionamiento de la página, visualmente resulta mas atractivo un diseño que despliegue las secciones (subcomponentes) conforme se avanza en el proceso de compra o de inicio de sesión, antes que un diseño en el que todas las secciones (subcomponentes) se muestren en la página desde un inicio.