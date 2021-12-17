**Pasos para usar la utilidad multi-idioma:**

1. Importar el componente FormattedMessage en el archivo donde se va a usar la función multi-idioma.

`import { FormattedMessage } from 'react-intl';`


2. Añadir (si todavía no se ha creado) en el json de cada idioma una propiedad para el mensaje que se va a mostrar (el nombre de la propiedad tiene que ser el mismo en el json de mensajes en español y en el de mensajes en inglés). El valor de la propiedad será el mensaje en cada idioma específico.

Ejemplo: 
`"home.welcome": "Bienvenido a Dentist-App"`

3. De nuevo en el componente que quiere mostrar el mensaje, dentro de la etiqueta donde iría el texto, añadimos la etiqueta `<FormattedMessage/>` (una sola etiqueta). Dentro de esta, especificamos en un id el nombre de la propiedad json del mensaje correspondiente y añadimos otra propiedad "defaultMessage" por si fallara el contexto multi-idioma.

Ejemplo:
```
<h1>
                <FormattedMessage
                    id="home.welcome"
                    defaultMessage="Bienvenido"
                />
</h1>
```
