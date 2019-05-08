# ¿Qué son?

Los componentes permiten separar la interfaz de usuario en varias piezas independientes, reutilizables y pensar en cada pieza de forma aislada. Lo componen tanto como código de funcionamiento (backend), como de diseño (frontend).

Conceptualmente, los componentes son como las funciones de JavaScript. Aceptan entradas arbitrarias (llamadas "**props**") y devuelven a React elementos que describen lo que debe aparecer en la pantalla.

## Componentes funcionales
La forma más sencilla (por general, también la por defecto) de definir un componente es escribir una función de JavaScript

``` javascript
function Welcome(props){
    return <h1> Hello, {props.name} /h1>
}
```

> Esta función es un componente React válido por que acepta un argumento de objeto (_props_) con datos y devuelve un elemento de React. Llamamos a dichos componentes "funcionales", debido, literalmente, son funciones JavaScript.
 
## Componentes de Clase

``` javascript
class Welcome extends React.Component{
    render(){
        return <h1> Hello, {this.props.name} </h1>;
    }
}
```
> Esta es una función de clase, ya que para su creación hace referencia (hereda) de un clase React(en este caso padre), por lo tanto hereda cierta características de este.


***
## Comó usarlos
> Partiremos el desarrollo de este modulo, con desarrollo del modulo anterior, sino lo tienes date una vuelta a "Introducción e Instalación"

1. Creamos las carpetas que se mostrara a continuación, en **src** `components >> Global >> css` y  `components >> Global >> image`  .
2. Buscamos los archivos **App.js**, guardamos como en la carpeta `components`.
3. Luego eliminamos archivo original.
4. Cambiar de carpeta el archivo **App.css** (a `src >> components >> Global >> css` ) y **logo.svg** (`src >> components >> Global >> image`), cambiar a carpeta segun corresponda.
5. Cambiar **componente funcional** a **componente de clase** (de tipo _React.Component_) en el archivo **Header.js** de la siguiente manera:

``` javascript
import React from 'react';
/**
 * Importaciones de imagenes, hoja de estilos, etc.
*/
import logo from './images/logo.svg';
import './css/Header.css';
/**
* FIN ~ Importaciones de imagenes, hoja de estilos, etc.
*/

class Header extends React.Component{
    render (){
        return(
            <div className="Header">
                <div clasName="Column">
                    <img src={logo} alt="logo" className="Logo" />
                </div>

                <div clasName="Column">
                    <h2> Bienvenido </h2>
                </div>

                <div clasName="Column">
                    <p> Hello World React JS </p>
                </div>
            </div>
        );
    };
}

export default Header;
```
> En caso NO de existir archivo **Header** dentro de `components`, crear archivo y pegar código.

6. Cambiar rutas en **App.js**, fijate que la ruta sea valida, en esta caso la declaración del import seria así: 
``` javascript
// Agregar debajo del encabezado
import Header from './Global/Header';
. . .

//Cambiar codigo que no coincide por este
class App extends React.Component{
    render(){
        return(
            <div className="App">
                </Header>
                . . .
            </div>
        );
    };
}

export default App;
```
> ### Notas
> * Ten cuidado con las mayusculas.
> * En el archivo **index.js**, tenga las invocaciones validas y necesarias de los imports.