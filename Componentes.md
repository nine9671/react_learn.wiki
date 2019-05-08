# ¿Qué son?

Los componentes permiten separar la interfaz de usuario en varias piezas independientes, reutilizables y pensar en cada pieza de forma aislada. Lo componen tanto como código de funcionamiento (backend), como de diseño (frontend)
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