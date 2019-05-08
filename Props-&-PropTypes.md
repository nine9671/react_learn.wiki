#  PropTypes, ¿Qué es?
* **Prop**: _Propiedades_, puede ser un array, string, etc.
* **PropTypes**: Paquete de React que nos permite validar, el envío y declaración de propiedades entre clase, funciones, etc.
Es recomendable de usar para asegurar el correcto funcionamiento de la app. Principalmente para obtener la información (o data) necesaria para el correcto funcionamiento.

## Instalación
``` linux
sudo npm install -g yarn
yarn add prop-types
```
> Realizar los comandos dentro de la carpeta del proyecto.

## ¿Cómo usar?
1. Una vez instalado, en el componente principal, **App.js**, agregar import para data
``` javascript
import items from '../data/menu';
```
2. Agregar carpeta `data` dentro de carpeta `src`.
3. Agregar archivo **menu.js**, dentro de la carpeta recién creada, con el siguiente contenido:
``` javascript
export default[
    {
        title: 'Home',
        url: '/'
    },
    {
        title: 'Blog',
        url: '/blog'
    },
    {
        title: 'About Us',
        url: '/about'
    },
    {
        title: 'Contact Us',
        url: '/contact'
    }
];
```
4. Volvemos a archivo **App.js** y dentro del tag `< Header />` poner:
``` javascript
<Header title="título página" items={items} />
```
> `title="título página" items={items}` es variable. En el caso de **_title_** es un variable de tipo string; **_items_** es un array mandado por parametros ó props.
5. En el archivo **Header.js**, agregar el siguiente import:
``` javascript
import PropTypes from 'prop-types';
```
6. En el mismo archivo (**Header.js**), dentro de la clase, agregar:
``` javascript
class Header extends React.Component{
    static propTypes = {
        title: PropTypes.string.isRequired,
        items: PropTypes.array.isRequired
    };
    render(){
        const { title, items } = this.props;

        return(
            <div className="Header">
                <div className="Logo">
                    <img src={logo} alt="logo" />
                    <h2> {title} </h2>
                </div>
                <ul className="Menu">
                    { items && items.map((item, key) => <li key={key}> {item.title} </li>) }
                </ul>
            </div>
        );
    };
}
```
### Notas
* Si se desea agregar texto por default, en caso de no haber datos disponibles
``` javascript
const { copyright='&copy; React 2019. ' } = this.props;
```
* Si desea agregar un caracter especial, sin ningún problema, utilice la instrucción `dangerouslySetInnerHTML` de la siguiente manera:
``` jsx
<p dangerouslySetInnerHTML = {{ __html: copyright }} />
```