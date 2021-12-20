# useForm para formularios


1.  importar useForm e iniciarlo con la siguiente sintaxis:

`const ['nombreObjeto', handleInputChange] = useForm({ modelo de objeto opcional });`


*aconsejo mandar el objeto inicial con los campos que querremos que tenga con el valor de un string vacío.



2. Generar el formulario y en cada <input/> colocar el atributo onChange llamando a la funccion handleInputChange

`<form onSubmit={onSubmitHandle}>`
  `<input`
    `type="text"`
    `onChange={handleInputChange}`
    `value={'nombreObjeto.nombreAtributo'}`
    `name="nombreAtributo"`
`<form/>`


* **Es muy importante que el atributo name del input coincida con el atributo que queremos que tenga el objeto final **(el mismo que inicializamos en el useForm)



3. En la función que llamamos cuando hagamos submit ('onSubmitHandle'), podremos usar el objeto recibido mediante el useForm ('nombreObjeto')
con toda la información completamente actualizada y lista para ser despachada


`const onSubmitHandle = (e) => {`
  `e.preventDefault(); //importante para que la página sea reactiva`

  `console.log('nombreObjeto');`
`}`



Debería imprimir en consola un objetos con los atributos que contenga nuestro formulario