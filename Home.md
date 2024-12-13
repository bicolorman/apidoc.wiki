---
title: Swagger Petstore 2.0 v1.0.0
language_tabs:
  - shell: curl
  - nodejs: NodeJS
toc_footers:
  - <a href="http://swagger.io">Find out more about Swagger</a>
includes: []
search: true
highlight_theme: darkula
headingLevel: 2

---

![](template/Portada.png)

## Documentación Técnica
---
Swagger Petstore 2.0 1.0.0

<div style='page-break-after: always'></div>

© 2024 GBM. Todos los derechos reservados.

**Trademarks**

**IBM API Connect** son marcas registradas de **IBM**. Todas las demás marcas comerciales o marcas registradas son propiedad de sus respectivos dueños.

**Advertencia** 

La información proporcionada en este documento se proporciona "tal cual", sin garantía de ningún tipo. **GBM** renuncia a todas las garantías, ya sean expresas o implícitas, incluidas las garantías de comerciabilidad y de idoneidad para un fin determinado. En ningún caso **GBM** será responsable de ningún daño, incluidos los daños directos, indirectos, accidentales, consecuentes, pérdida de beneficios comerciales o daños especiales, incluso si **GBM** o sus proveedores han sido informados de la posibilidad de dichos daños.

**Documento - Lifetime**

**GBM** puede actualizar ocasionalmente la documentación en línea entre las versiones del software o artefacto relacionado. Por lo tanto, si este documento no se descargó recientemente, es posible que no contenga la información más actualizada. Contacte a  **GBM** para obtener la información más actualizada.

Desde el sitio web, también puede descargar y actualizar este documento si se ha actualizado, como lo indica un cambio en esta fecha: 2024-11-05.

**Dónde obtener ayuda** 

**GBM** La información sobre soporte, productos y licencias de GBM se puede obtener de la siguiente manera. 

**Información del producto:** — Para obtener documentación, notas de la versión, actualizaciones de software o información sobre los productos, licencias y servicios de GBM, visite el sitio web de **GBM**  en:

`	`https://www.gbm.net

**Soporte Técnico** — Para obtener asistencia técnica, acceda a https://www.gbm.net y seleccione Asistencia. En la página de Asistencia, verá varias opciones, incluida una para realizar una solicitud de servicio. Tenga en cuenta que para abrir una solicitud de servicio, debe tener un acuerdo de asistencia válido.

**Sus comentarios** 

Sus sugerencias nos ayudarán a seguir mejorando la precisión, la organización y la calidad general de las publicaciones de los usuarios. Envíe su opinión sobre este documento a: 

`	`ogonzalez@gbm.net

Si tiene problemas, comentarios o preguntas sobre información o procedimientos específicos, incluya el título y, si está disponible, el número de pieza, la revisión, los números de página y cualquier otro detalle que nos ayude a localizar el tema que está abordando.

Prefacio

**Principales Usuarios**

Esta guía forma parte del conjunto de documentación de Artefacto (API). Está destinada a ser utilizada por el desarrollador de APIs o administrador de APIs resultado de la construcción/migración de la API.

Los lectores deben estar familiarizados con los elementos y sintaxis de creación de APIs basadas en el estándar de openapi 

**Convenciones**

Este documento se utilizan las siguientes convenciones:

**Bold**

Nombres de comandos, opciones, programas, procesos, servicios, y utilities 

Nombres de elementos de la interfaz (como ventanas, cuadros de diálogo, botones, campos y menús)

Elementos de la interfaz que el usuario selecciona, hace clic, presiona o escribe 

*Italic* 

Títulos de publicaciones referenciados en el texto

Énfasis (por ejemplo, un término nuevo)

Variables

Courier

Salida del sistema, como un mensaje de error o un script

URL, rutas completas, nombres de archivos, indicaciones y sintaxis

*Courier italic*

Variables en la línea de comandos

Variables de entrada del usuario

< > 	Los corchetes angulares encierran valores de parámetros o variables proporcionados por el usuario

[ ] 	Los corchetes encierran valores opcionales

| 	La barra vertical indica selecciones alternativas: la barra significa "o"

{ } 	Las llaves indican el contenido que debe especificar (es decir, x o y o z)

<div style='page-break-after: always'></div>

## <a name="_toc374447096"></a>Tabla de Contenido

[1. Descripción general	](#_toc1585517532)

[1.1. Convenciones ](#_toc386297261)

[1.2. Versión Actual ](#_toc367867954)

[1.3. Schema ](#_toc1437320434)

[1.4. HTTP Requests ](#_toc1233552553)

[1.5. Autenticación	](#_toc901061462)

[1.6. Formato URL	](#_toc1304217784)

[2. Documentación de referencia de API ](#_toc1380942968)

[2.1. Información General	](#_toc2043429123)

[2.2 Path y Operaciones](#_toc1193626296)

<div style='page-break-after: always'></div>

## Historia del documento

Las copias en papel son válidas únicamente el día de su impresión. Póngase en contacto con el autor si tiene alguna duda sobre la exactitud de este documento..

## Historial de revisiones

Este documento ha sido revisado por:

|Numero de Revisión|Fecha de Revisión |Resumen de cambios|Autor|
| :- | :- | :- | :- |
|v1|12/10/2024|Versión Inicial|Oscar Darío González Eslava|

## Documentos de referencia

Para obtener más información, consulte los siguientes documentos:

|Nombre del Documento|Versión|Enlace de Referencia|
| :- | :- | :- |
|API Development|1\.0.0|<https://swagger.io/solutions/api-development/>|
|API Design|1\.0.0|<https://swagger.io/solutions/api-design/>|

## Lista de Distribución

Este documento ha sido distribuido a:

|Nombre|Posición|Compañía|Acción|
| :- | :- | :- | :- |
|Eliecer Quesada|DS Team Lider|GBM|Revisar|

# <a name="_toc1585517532"></a><a name="_toc9415722"></a>Descripción general
Una API, o interfaz de programación de aplicaciones, es un conjunto de reglas y protocolos que permite que las aplicaciones se comuniquen entre sí para intercambiar datos, características y funcionalidades. 

Las API simplifican y aceleran el desarrollo de aplicaciones y software permitiendo a los desarrolladores integrar datos, servicios y capacidades de otras aplicaciones, en lugar de desarrollarlas desde cero. Las API también ofrecen a los propietarios de aplicaciones una forma sencilla y segura de poner los datos y las funciones de sus aplicaciones a disposición de los departamentos de su organización. Los propietarios de aplicaciones también pueden compartir o comercializar datos y funciones con socios comerciales o terceros.

Las API son un software intermediario que permite a las aplicaciones utilizar las funcionalidades de otras aplicaciones o servicios sin necesidad de conocer todos los detalles internos de cómo funciona. 

Algunos ejemplos de API son:

- Inicios de sesión universales
- Internet de las cosas (IoT)
- Comparaciones de reservaciones de viajes
- Aplicaciones de navegación
- Redes sociales
- Aplicaciones SaaS 

Las API permiten compartir solo la información necesaria, manteniendo ocultos otros detalles internos del sistema, lo que ayuda a la seguridad del sistema. Los servidores o dispositivos no tienen que exponer completamente los datos: las API permiten compartir pequeños paquetes de datos, relevantes para la solicitud específica.

La documentación de la API es como un manual de instrucciones técnicas que proporciona detalles sobre una API e información para los desarrolladores sobre cómo trabajar con una API y sus servicios.  Una documentación bien diseñada promueve una mejor experiencia de API para los usuarios y, en general, hace que las API sean más exitosas.

Es útil pensar en la comunicación de la API en términos de una solicitud y respuesta entre un cliente y un servidor. La aplicación que envía la solicitud es el cliente y el servidor proporciona la respuesta. La API es el puente que establece la conexión entre ellos.

Una manera sencilla de entender cómo funcionan las API es examinar un ejemplo común: el procesamiento de pagos de terceros. Cuando un usuario compra un producto en un sitio de comercio electrónico, es posible que se le pida que "pague con PayPal" u otro tipo de sistema externo. Esta función depende de las API para realizar la conexión.

- Cuando el comprador hace clic en el botón de pago, se envía una llamada a la API para recuperar la información. Esta es la petición. Esta solicitud se procesa desde una aplicación al servidor web a través del identificador uniforme de recursos (URI) de la API e incluye un verbo de solicitud, una cabecera y, a veces, un cuerpo de solicitud.
- Tras recibir una solicitud válida desde la página web del producto, la API llama al programa externo o al servidor web, en este caso, al sistema de pago externo.
- El servidor envía una respuesta a la API con la información solicitada.
- La API transfiere los datos a la aplicación solicitante inicial, en este caso, el sitio web del producto.

Si bien la transferencia de datos diferida según el servicio web utilizado, las solicitudes y respuestas se realizan a través de una API. No hay visibilidad en la interfaz de usuario, lo que significa que las API intercambian datos dentro del ordenador o la aplicación, y aparecen ante el usuario como una conexión sin fisuras.
## <a name="_toc386297261"></a>1.1 Convenciones

En este documento utilizamos las siguientes convenciones:

- Las respuestas se enumeran en "Respuestas" para cada método.
- Las respuestas están en formato JSON o XML.
- Los parámetros de solicitud son obligatorios a menos que se marquen explícitamente como opcionales.
- El tipo de valores aceptados para un parámetro de solicitud se muestran en la columna de valores.
- El símbolo | significa OR

## <a name="_toc367867954"></a>1.2 Versión Actual
Esta API se encuentra en la versión 1.0.0

## <a name="_toc1437320434"></a>1.3 Schema

Un API Schema es un documento que describe cómo se estructuran los datos de una API y cómo funcionan sus operaciones. Es una herramienta legible para humanos y máquinas que ayuda a los desarrolladores a integrar API, crear documentación y hacer que las API sean más fáciles de usar.

Esta API Contiene los siguientes schema(s).

<h2 id="tocS_Order">Order</h2>

<a id="schemaorder"></a>
<a id="schema_Order"></a>
<a id="tocSorder"></a>
<a id="tocsorder"></a>

```json
{
  "id": 0,
  "petId": 0,
  "quantity": 0,
  "shipDate": "2019-08-24T14:15:22Z",
  "status": "placed",
  "complete": false
}

```

### Propiedades

|Nombre|Tipo|Requerido|Restricciones|Descripción|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|petId|integer(int64)|false|none|none|
|quantity|integer(int32)|false|none|none|
|shipDate|string(date-time)|false|none|none|
|status|string|false|none|Order Status|
|complete|boolean|false|none|none|

#### Enumerated Values

|Propiedad|Valor|
|---|---|
|status|placed|
|status|approved|
|status|delivered|

<h2 id="tocS_Category">Category</h2>

<a id="schemacategory"></a>
<a id="schema_Category"></a>
<a id="tocScategory"></a>
<a id="tocscategory"></a>

```json
{
  "id": 0,
  "name": "string"
}

```

### Propiedades

|Nombre|Tipo|Requerido|Restricciones|Descripción|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|name|string|false|none|none|

<h2 id="tocS_User">User</h2>

<a id="schemauser"></a>
<a id="schema_User"></a>
<a id="tocSuser"></a>
<a id="tocsuser"></a>

```json
{
  "id": 0,
  "username": "string",
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "password": "string",
  "phone": "string",
  "userStatus": 0
}

```

### Propiedades

|Nombre|Tipo|Requerido|Restricciones|Descripción|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|username|string|false|none|none|
|firstName|string|false|none|none|
|lastName|string|false|none|none|
|email|string|false|none|none|
|password|string|false|none|none|
|phone|string|false|none|none|
|userStatus|integer(int32)|false|none|User Status|

<h2 id="tocS_Tag">Tag</h2>

<a id="schematag"></a>
<a id="schema_Tag"></a>
<a id="tocStag"></a>
<a id="tocstag"></a>

```json
{
  "id": 0,
  "name": "string"
}

```

### Propiedades

|Nombre|Tipo|Requerido|Restricciones|Descripción|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|name|string|false|none|none|

<h2 id="tocS_Pet">Pet</h2>

<a id="schemapet"></a>
<a id="schema_Pet"></a>
<a id="tocSpet"></a>
<a id="tocspet"></a>

```json
{
  "id": 0,
  "category": {
    "id": 0,
    "name": "string"
  },
  "name": "doggie",
  "photoUrls": [
    "string"
  ],
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "status": "available"
}

```

### Propiedades

|Nombre|Tipo|Requerido|Restricciones|Descripción|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|category|[Category](#schemacategory)|false|none|none|
|name|string|true|none|none|
|photoUrls|[string]|true|none|none|
|tags|[[Tag](#schematag)]|false|none|none|
|status|string|false|none|pet status in the store|

#### Enumerated Values

|Propiedad|Valor|
|---|---|
|status|available|
|status|pending|
|status|sold|

<h2 id="tocS_ApiResponse">ApiResponse</h2>

<a id="schemaapiresponse"></a>
<a id="schema_ApiResponse"></a>
<a id="tocSapiresponse"></a>
<a id="tocsapiresponse"></a>

```json
{
  "code": 0,
  "type": "string",
  "message": "string"
}

```

### Propiedades

|Nombre|Tipo|Requerido|Restricciones|Descripción|
|---|---|---|---|---|
|code|integer(int32)|false|none|none|
|type|string|false|none|none|
|message|string|false|none|none|

## <a name="_toc1233552553"></a>1.4 HTTP Requests
Las solicitudes de API son escritos en solicitudes HTTP e incluyen los siguientes componentes:

- **Método HTTP**: Describe el tipo de acción HTTP (POST, GET, PUT o DELETE)
- **URL**: Describe el recurso que estás creando o al que estás accediendo, junto con cualquier argumento opcional.
- **HTTP** **Headers**: Especifica los atributos de la solicitud, incluida la autenticación, la codificación y el formato de la solicitud.
- **Request** **Body**: Es el conjunto de datos que un cliente envía a una API. Se utiliza para enviar información desde un cliente, como un navegador, a una API.

## <a name="_toc901061462"></a>1.5 Autenticación
La autenticación de API es el proceso de verificar la identidad de un usuario o aplicación que accede a una interfaz de programación de aplicaciones (API). 

La autenticación es un proceso fundamental para la seguridad de las API, ya que garantiza que el acceso a los recursos sea controlado. Para autenticar a un usuario, se pueden utilizar credenciales como el nombre de usuario y la contraseña, un certificado o el inicio de sesión único (SSO). 

La autenticación de API se complementa con la autorización, que es el proceso de verificar si un usuario tiene los permisos necesarios para realizar una tarea específica. La autorización se basa en el rol del usuario dentro de la organización, que puede tener un nivel de acceso predefinido. 

Para autenticar una solicitud de API, se puede utilizar un token de API. Para generar el encabezado de autorización, se puede combinar la dirección de correo electrónico y el token de API y formatearlo como una cadena codificada Base-64.

Informacion de seguridad de la API:

- Authenticación OAuth2. 

    - Flow: implicit
    - URL de Autorización = [http://petstore.swagger.io/oauth/dialog](http://petstore.swagger.io/oauth/dialog)

|Scope|Descripción del Scope|
|---|---|
|write:pets|modify pets in your account|
|read:pets|read your pets|

* API Key (api_key)
    - Nombre del parámetro: **api_key**, ubicado en: header. 

## <a name="_toc1304217784"></a>1.6 Formato URL

La URL de la API utiliza el siguiente formato 

> \<protocolo\>\:\/\/\<host>\:\<puerto>\/<organización>\/\<catalogo>\/\<base-path\/\<path>

Protocolo:
> https

Host de la API:
> petstore.swagger.io

Base Path de la API:
> https://petstore.swagger.io/v2

<div style='page-break-after: always'></div>

# <a name="_toc1380942968"></a>2. Documentación de referencia de API
![](Aspose.Words.cc6027fe-b065-4ce6-a80c-3d684f5c05bb.003.png)

## <a name="_toc2043429123"></a>2.1 Información General

##### Swagger Petstore 2.0 v1.0.0

###### This is a sample server Petstore server.  You can find out more about     Swagger at [http://swagger.io](http://swagger.io) or on [irc.freenode.net, #swagger](http://swagger.io/irc/).      For this sample, you can use the api key `special-key` to test the authorization     filters.

Base URLs:

* <a href="https://petstore.swagger.io/v2">https://petstore.swagger.io/v2</a>

* <a href="http://petstore.swagger.io/v2">http://petstore.swagger.io/v2</a>

<a href="http://swagger.io/terms/">Terminos del servicio</a>
Email: <a href="mailto:apiteam@swagger.io">Support</a> 
Licencia: <a href="http://www.apache.org/licenses/LICENSE-2.0.html">Apache 2.0</a>

## <a name="_toc1193626296"></a>2.2 Paths y Operaciones

Un Path es una unidad de una API REST que puedes llamar. Una ruta comprende un verbo HTTP y una ruta URL. Al configurar la ruta, defines cómo se expone la API a tus desarrolladores. 

Informacion de Path(s) y operacion(es) de la API:

<div id="swagger-petstore-2-0-pet">pet</div>

Everything about your Pets

<a href="http://swagger.io">Find out more</a>

## addPet

<a id="opIdaddPet"></a>

`POST /pet`

*Add a new pet to the store*

> Parámetro Body

```json
{
  "id": 0,
  "category": {
    "id": 0,
    "name": "string"
  },
  "name": "doggie",
  "photoUrls": [
    "string"
  ],
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "status": "available"
}
```

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<Pet>
  <id>0</id>
  <category>
    <id>0</id>
    <name>string</name>
  </category>
  <name>doggie</name>
  <photoUrls>string</photoUrls>
  <tags>
    <id>0</id>
    <name>string</name>
  </tags>
  <status>available</status>
</Pet>
```

<h3 id="addpet-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|body|body|[Pet](#schemapet)|true|Pet object that needs to be added to the store|

<h3 id="addpet-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid input|No hay Schema|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation exception|No hay Schema|

<aside class="warning">
Para realizar esta operación deberá estar autenticado mediante alguno de los siguientes métodos:
petstore_auth ( Scopes: write:pets read:pets )
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X POST https://petstore.swagger.io/v2/pet \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');
const inputBody = {
  "id": 0,
  "category": {
    "id": 0,
    "name": "string"
  },
  "name": "doggie",
  "photoUrls": [
    "string"
  ],
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "status": "available"
};
const headers = {
  'Content-Type':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('https://petstore.swagger.io/v2/pet',
{
  method: 'POST',
  body: JSON.stringify(inputBody),
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## updatePet

<a id="opIdupdatePet"></a>

`PUT /pet`

*Update an existing pet*

> Parámetro Body

```json
{
  "id": 0,
  "category": {
    "id": 0,
    "name": "string"
  },
  "name": "doggie",
  "photoUrls": [
    "string"
  ],
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "status": "available"
}
```

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<Pet>
  <id>0</id>
  <category>
    <id>0</id>
    <name>string</name>
  </category>
  <name>doggie</name>
  <photoUrls>string</photoUrls>
  <tags>
    <id>0</id>
    <name>string</name>
  </tags>
  <status>available</status>
</Pet>
```

<h3 id="updatepet-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|body|body|[Pet](#schemapet)|true|Pet object that needs to be added to the store|

<h3 id="updatepet-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid ID supplied|No hay Schema|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Pet not found|No hay Schema|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation exception|No hay Schema|

<aside class="warning">
Para realizar esta operación deberá estar autenticado mediante alguno de los siguientes métodos:
petstore_auth ( Scopes: write:pets read:pets )
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X PUT https://petstore.swagger.io/v2/pet \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');
const inputBody = {
  "id": 0,
  "category": {
    "id": 0,
    "name": "string"
  },
  "name": "doggie",
  "photoUrls": [
    "string"
  ],
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "status": "available"
};
const headers = {
  'Content-Type':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('https://petstore.swagger.io/v2/pet',
{
  method: 'PUT',
  body: JSON.stringify(inputBody),
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## findPetsByStatus

<a id="opIdfindPetsByStatus"></a>

`GET /pet/findByStatus`

*Finds Pets by status*

Multiple status values can be provided with comma separated strings

<h3 id="findpetsbystatus-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|status|query|array[string]|true|Status values that need to be considered for filter|

#### Valores Enumerados

|Parametro|Valor|
|---|---|
|status|available|
|status|pending|
|status|sold|

> Respuestas de ejemplo

> 200 Respuesta

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<id>0</id>
<category>
  <id>0</id>
  <name>string</name>
</category>
<name>doggie</name>
<photoUrls>string</photoUrls>
<tags>
  <id>0</id>
  <name>string</name>
</tags>
<status>available</status>
```

```json
[
  {
    "id": 0,
    "category": {
      "id": 0,
      "name": "string"
    },
    "name": "doggie",
    "photoUrls": [
      "string"
    ],
    "tags": [
      {
        "id": 0,
        "name": "string"
      }
    ],
    "status": "available"
  }
]
```

<h3 id="findpetsbystatus-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|successful operation|Schema Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid status value|No hay Schema|

<h3 id="findpetsbystatus-responseschema">Schema de respuesta</h3>

Status Code **200**

|Nombre|Tipo|Requerido|Restricciones|Descripción|
|---|---|---|---|---|
|*anonymous*|[[Pet](#schemapet)]|false|none|none|
|» id|integer(int64)|false|none|none|
|» category|[Category](#schemacategory)|false|none|none|
|»» id|integer(int64)|false|none|none|
|»» name|string|false|none|none|
|» name|string|true|none|none|
|» photoUrls|[string]|true|none|none|
|» tags|[[Tag](#schematag)]|false|none|none|
|»» id|integer(int64)|false|none|none|
|»» name|string|false|none|none|
|» status|string|false|none|pet status in the store|

#### Valores Enumerados

|Propiedad|Valor|
|---|---|
|status|available|
|status|pending|
|status|sold|

<aside class="warning">
Para realizar esta operación deberá estar autenticado mediante alguno de los siguientes métodos:
petstore_auth ( Scopes: write:pets read:pets )
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X GET https://petstore.swagger.io/v2/pet/findByStatus?status=available \
  -H 'Accept: application/xml' \
  -H 'Authorization: Bearer {access-token}'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');

const headers = {
  'Accept':'application/xml',
  'Authorization':'Bearer {access-token}'
};

fetch('https://petstore.swagger.io/v2/pet/findByStatus?status=available',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## findPetsByTags

<a id="opIdfindPetsByTags"></a>

`GET /pet/findByTags`

*Finds Pets by tags*

Multiple tags can be provided with comma separated strings. Use         tag1, tag2, tag3 for testing.

<h3 id="findpetsbytags-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|tags|query|array[string]|true|Tags to filter by|

> Respuestas de ejemplo

> 200 Respuesta

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<id>0</id>
<category>
  <id>0</id>
  <name>string</name>
</category>
<name>doggie</name>
<photoUrls>string</photoUrls>
<tags>
  <id>0</id>
  <name>string</name>
</tags>
<status>available</status>
```

```json
[
  {
    "id": 0,
    "category": {
      "id": 0,
      "name": "string"
    },
    "name": "doggie",
    "photoUrls": [
      "string"
    ],
    "tags": [
      {
        "id": 0,
        "name": "string"
      }
    ],
    "status": "available"
  }
]
```

<h3 id="findpetsbytags-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|successful operation|Schema Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid tag value|No hay Schema|

<h3 id="findpetsbytags-responseschema">Schema de respuesta</h3>

Status Code **200**

|Nombre|Tipo|Requerido|Restricciones|Descripción|
|---|---|---|---|---|
|*anonymous*|[[Pet](#schemapet)]|false|none|none|
|» id|integer(int64)|false|none|none|
|» category|[Category](#schemacategory)|false|none|none|
|»» id|integer(int64)|false|none|none|
|»» name|string|false|none|none|
|» name|string|true|none|none|
|» photoUrls|[string]|true|none|none|
|» tags|[[Tag](#schematag)]|false|none|none|
|»» id|integer(int64)|false|none|none|
|»» name|string|false|none|none|
|» status|string|false|none|pet status in the store|

#### Valores Enumerados

|Propiedad|Valor|
|---|---|
|status|available|
|status|pending|
|status|sold|

<aside class="warning">
Para realizar esta operación deberá estar autenticado mediante alguno de los siguientes métodos:
petstore_auth ( Scopes: write:pets read:pets )
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X GET https://petstore.swagger.io/v2/pet/findByTags?tags=string \
  -H 'Accept: application/xml' \
  -H 'Authorization: Bearer {access-token}'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');

const headers = {
  'Accept':'application/xml',
  'Authorization':'Bearer {access-token}'
};

fetch('https://petstore.swagger.io/v2/pet/findByTags?tags=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## getPetById

<a id="opIdgetPetById"></a>

`GET /pet/{petId}`

*Find pet by ID*

Returns a single pet

<h3 id="getpetbyid-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|petId|path|integer(int64)|true|ID of pet to return|

> Respuestas de ejemplo

> 200 Respuesta

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<Pet>
  <id>0</id>
  <category>
    <id>0</id>
    <name>string</name>
  </category>
  <name>doggie</name>
  <photoUrls>string</photoUrls>
  <tags>
    <id>0</id>
    <name>string</name>
  </tags>
  <status>available</status>
</Pet>
```

```json
{
  "id": 0,
  "category": {
    "id": 0,
    "name": "string"
  },
  "name": "doggie",
  "photoUrls": [
    "string"
  ],
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "status": "available"
}
```

<h3 id="getpetbyid-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|successful operation|[Pet](#schemapet)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid ID supplied|No hay Schema|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Pet not found|No hay Schema|

<aside class="warning">
Para realizar esta operación deberá estar autenticado mediante alguno de los siguientes métodos:
api_key
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X GET https://petstore.swagger.io/v2/pet/{petId} \
  -H 'Accept: application/xml' \
  -H 'api_key: API_KEY'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');

const headers = {
  'Accept':'application/xml',
  'api_key':'API_KEY'
};

fetch('https://petstore.swagger.io/v2/pet/{petId}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## updatePetWithForm

<a id="opIdupdatePetWithForm"></a>

`POST /pet/{petId}`

*Updates a pet in the store with form data*

> Parámetro Body

```yaml
name: string
status: string

```

<h3 id="updatepetwithform-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|petId|path|integer(int64)|true|ID of pet that needs to be updated|
|body|body|object|false|none|
|» name|body|string|false|Updated name of the pet|
|» status|body|string|false|Updated status of the pet|

<h3 id="updatepetwithform-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid input|No hay Schema|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation exception|No hay Schema|

<aside class="warning">
Para realizar esta operación deberá estar autenticado mediante alguno de los siguientes métodos:
petstore_auth ( Scopes: write:pets read:pets )
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X POST https://petstore.swagger.io/v2/pet/{petId} \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -H 'Authorization: Bearer {access-token}'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');
const inputBody = {
  "name": "string",
  "status": "string"
};
const headers = {
  'Content-Type':'application/x-www-form-urlencoded',
  'Authorization':'Bearer {access-token}'
};

fetch('https://petstore.swagger.io/v2/pet/{petId}',
{
  method: 'POST',
  body: JSON.stringify(inputBody),
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## deletePet

<a id="opIddeletePet"></a>

`DELETE /pet/{petId}`

*Deletes a pet*

<h3 id="deletepet-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|api_key|header|string|false|none|
|petId|path|integer(int64)|true|Pet id to delete|

<h3 id="deletepet-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid ID supplied|No hay Schema|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Pet not found|No hay Schema|

<aside class="warning">
Para realizar esta operación deberá estar autenticado mediante alguno de los siguientes métodos:
petstore_auth ( Scopes: write:pets read:pets )
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X DELETE https://petstore.swagger.io/v2/pet/{petId} \
  -H 'api_key: string' \
  -H 'Authorization: Bearer {access-token}'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');

const headers = {
  'api_key':'string',
  'Authorization':'Bearer {access-token}'
};

fetch('https://petstore.swagger.io/v2/pet/{petId}',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## uploadFile

<a id="opIduploadFile"></a>

`POST /pet/{petId}/uploadImage`

*uploads an image*

> Parámetro Body

```yaml
additionalMetadata: string
file: string

```

<h3 id="uploadfile-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|petId|path|integer(int64)|true|ID of pet to update|
|body|body|object|false|none|
|» additionalMetadata|body|string|false|Additional data to pass to server|
|» file|body|string(binary)|false|file to upload|

> Respuestas de ejemplo

> 200 Respuesta

```json
{
  "code": 0,
  "type": "string",
  "message": "string"
}
```

<h3 id="uploadfile-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|successful operation|[ApiResponse](#schemaapiresponse)|

<aside class="warning">
Para realizar esta operación deberá estar autenticado mediante alguno de los siguientes métodos:
petstore_auth ( Scopes: write:pets read:pets )
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X POST https://petstore.swagger.io/v2/pet/{petId}/uploadImage \
  -H 'Content-Type: multipart/form-data' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');
const inputBody = {
  "additionalMetadata": "string",
  "file": "string"
};
const headers = {
  'Content-Type':'multipart/form-data',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('https://petstore.swagger.io/v2/pet/{petId}/uploadImage',
{
  method: 'POST',
  body: JSON.stringify(inputBody),
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

<div id="swagger-petstore-2-0-store">store</div>

Access to Petstore orders

## getInventory

<a id="opIdgetInventory"></a>

`GET /store/inventory`

*Returns pet inventories by status*

Returns a map of status codes to quantities

> Respuestas de ejemplo

> 200 Respuesta

```json
{
  "property1": 0,
  "property2": 0
}
```

<h3 id="getinventory-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|successful operation|Schema Inline|

<h3 id="getinventory-responseschema">Schema de respuesta</h3>

Status Code **200**

|Nombre|Tipo|Requerido|Restricciones|Descripción|
|---|---|---|---|---|
|» **additionalProperties**|integer(int32)|false|none|none|

<aside class="warning">
Para realizar esta operación deberá estar autenticado mediante alguno de los siguientes métodos:
api_key
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X GET https://petstore.swagger.io/v2/store/inventory \
  -H 'Accept: application/json' \
  -H 'api_key: API_KEY'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');

const headers = {
  'Accept':'application/json',
  'api_key':'API_KEY'
};

fetch('https://petstore.swagger.io/v2/store/inventory',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## placeOrder

<a id="opIdplaceOrder"></a>

`POST /store/order`

*Place an order for a pet*

> Parámetro Body

```json
{
  "id": 0,
  "petId": 0,
  "quantity": 0,
  "shipDate": "2019-08-24T14:15:22Z",
  "status": "placed",
  "complete": false
}
```

<h3 id="placeorder-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|body|body|[Order](#schemaorder)|true|order placed for purchasing the pet|

> Respuestas de ejemplo

> 200 Respuesta

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<Order>
  <id>0</id>
  <petId>0</petId>
  <quantity>0</quantity>
  <shipDate>2019-08-24T14:15:22Z</shipDate>
  <status>placed</status>
  <complete>false</complete>
</Order>
```

```json
{
  "id": 0,
  "petId": 0,
  "quantity": 0,
  "shipDate": "2019-08-24T14:15:22Z",
  "status": "placed",
  "complete": false
}
```

<h3 id="placeorder-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|successful operation|[Order](#schemaorder)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid Order|No hay Schema|

<aside class="success">
Esta operación no requiere autenticación.
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X POST https://petstore.swagger.io/v2/store/order \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/xml'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');
const inputBody = {
  "id": 0,
  "petId": 0,
  "quantity": 0,
  "shipDate": "2019-08-24T14:15:22Z",
  "status": "placed",
  "complete": false
};
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/xml'
};

fetch('https://petstore.swagger.io/v2/store/order',
{
  method: 'POST',
  body: JSON.stringify(inputBody),
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## getOrderById

<a id="opIdgetOrderById"></a>

`GET /store/order/{orderId}`

*Find purchase order by ID*

For valid response try integer IDs with value >= 1 and <= 10.         Other values will generated exceptions

<h3 id="getorderbyid-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|orderId|path|integer(int64)|true|ID of pet that needs to be fetched|

> Respuestas de ejemplo

> 200 Respuesta

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<Order>
  <id>0</id>
  <petId>0</petId>
  <quantity>0</quantity>
  <shipDate>2019-08-24T14:15:22Z</shipDate>
  <status>placed</status>
  <complete>false</complete>
</Order>
```

```json
{
  "id": 0,
  "petId": 0,
  "quantity": 0,
  "shipDate": "2019-08-24T14:15:22Z",
  "status": "placed",
  "complete": false
}
```

<h3 id="getorderbyid-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|successful operation|[Order](#schemaorder)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid ID supplied|No hay Schema|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Order not found|No hay Schema|

<aside class="success">
Esta operación no requiere autenticación.
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X GET https://petstore.swagger.io/v2/store/order/{orderId} \
  -H 'Accept: application/xml'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');

const headers = {
  'Accept':'application/xml'
};

fetch('https://petstore.swagger.io/v2/store/order/{orderId}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## deleteOrder

<a id="opIddeleteOrder"></a>

`DELETE /store/order/{orderId}`

*Delete purchase order by ID*

For valid response try integer IDs with positive integer value.         Negative or non-integer values will generate API errors

<h3 id="deleteorder-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|orderId|path|integer(int64)|true|ID of the order that needs to be deleted|

<h3 id="deleteorder-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid ID supplied|No hay Schema|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Order not found|No hay Schema|

<aside class="success">
Esta operación no requiere autenticación.
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X DELETE https://petstore.swagger.io/v2/store/order/{orderId}

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');

fetch('https://petstore.swagger.io/v2/store/order/{orderId}',
{
  method: 'DELETE'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

<div id="swagger-petstore-2-0-user">user</div>

Operations about user

<a href="http://swagger.io">Find out more about our store</a>

## createUser

<a id="opIdcreateUser"></a>

`POST /user`

*Create user*

This can only be done by the logged in user.

> Parámetro Body

```json
{
  "id": 0,
  "username": "string",
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "password": "string",
  "phone": "string",
  "userStatus": 0
}
```

<h3 id="createuser-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|body|body|[User](#schemauser)|true|Created user object|

<h3 id="createuser-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|default|Respuesta por defecto|successful operation|No hay Schema|

<aside class="success">
Esta operación no requiere autenticación.
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X POST https://petstore.swagger.io/v2/user \
  -H 'Content-Type: application/json'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');
const inputBody = {
  "id": 0,
  "username": "string",
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "password": "string",
  "phone": "string",
  "userStatus": 0
};
const headers = {
  'Content-Type':'application/json'
};

fetch('https://petstore.swagger.io/v2/user',
{
  method: 'POST',
  body: JSON.stringify(inputBody),
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## createUsersWithArrayInput

<a id="opIdcreateUsersWithArrayInput"></a>

`POST /user/createWithArray`

*Creates list of users with given input array*

> Parámetro Body

```json
[
  {
    "id": 0,
    "username": "string",
    "firstName": "string",
    "lastName": "string",
    "email": "string",
    "password": "string",
    "phone": "string",
    "userStatus": 0
  }
]
```

<h3 id="createuserswitharrayinput-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|body|body|[User](#schemauser)|true|List of user object|

<h3 id="createuserswitharrayinput-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|default|Respuesta por defecto|successful operation|No hay Schema|

<aside class="success">
Esta operación no requiere autenticación.
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X POST https://petstore.swagger.io/v2/user/createWithArray \
  -H 'Content-Type: application/json'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');
const inputBody = [
  {
    "id": 0,
    "username": "string",
    "firstName": "string",
    "lastName": "string",
    "email": "string",
    "password": "string",
    "phone": "string",
    "userStatus": 0
  }
];
const headers = {
  'Content-Type':'application/json'
};

fetch('https://petstore.swagger.io/v2/user/createWithArray',
{
  method: 'POST',
  body: JSON.stringify(inputBody),
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## createUsersWithListInput

<a id="opIdcreateUsersWithListInput"></a>

`POST /user/createWithList`

*Creates list of users with given input array*

> Parámetro Body

```json
[
  {
    "id": 0,
    "username": "string",
    "firstName": "string",
    "lastName": "string",
    "email": "string",
    "password": "string",
    "phone": "string",
    "userStatus": 0
  }
]
```

<h3 id="createuserswithlistinput-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|body|body|[User](#schemauser)|true|List of user object|

<h3 id="createuserswithlistinput-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|default|Respuesta por defecto|successful operation|No hay Schema|

<aside class="success">
Esta operación no requiere autenticación.
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X POST https://petstore.swagger.io/v2/user/createWithList \
  -H 'Content-Type: application/json'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');
const inputBody = [
  {
    "id": 0,
    "username": "string",
    "firstName": "string",
    "lastName": "string",
    "email": "string",
    "password": "string",
    "phone": "string",
    "userStatus": 0
  }
];
const headers = {
  'Content-Type':'application/json'
};

fetch('https://petstore.swagger.io/v2/user/createWithList',
{
  method: 'POST',
  body: JSON.stringify(inputBody),
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## loginUser

<a id="opIdloginUser"></a>

`GET /user/login`

*Logs user into the system*

<h3 id="loginuser-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|username|query|string|true|The user name for login|
|password|query|string|true|The password for login in clear text|

> Respuestas de ejemplo

> 200 Respuesta

```json
"string"
```

<h3 id="loginuser-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|successful operation|string|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid username/password supplied|No hay Schema|

### Response Headers

|Codigo de estadp|Header|Tipo|Formato|Descripción|
|---|---|---|---|---|
|200|X-Rate-Limit|integer|int32|calls per hour allowed by the user|
|200|X-Expires-After|string|date-time|date in UTC when token expires|

<aside class="success">
Esta operación no requiere autenticación.
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X GET https://petstore.swagger.io/v2/user/login?username=string&password=string \
  -H 'Accept: application/xml'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');

const headers = {
  'Accept':'application/xml'
};

fetch('https://petstore.swagger.io/v2/user/login?username=string&password=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## logoutUser

<a id="opIdlogoutUser"></a>

`GET /user/logout`

*Logs out current logged in user session*

<h3 id="logoutuser-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|default|Respuesta por defecto|successful operation|No hay Schema|

<aside class="success">
Esta operación no requiere autenticación.
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X GET https://petstore.swagger.io/v2/user/logout

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');

fetch('https://petstore.swagger.io/v2/user/logout',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## getUserByName

<a id="opIdgetUserByName"></a>

`GET /user/{username}`

*Get user by user name*

<h3 id="getuserbyname-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|username|path|string|true|The name that needs to be fetched. Use user1 for testing. |

> Respuestas de ejemplo

> 200 Respuesta

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<User>
  <id>0</id>
  <username>string</username>
  <firstName>string</firstName>
  <lastName>string</lastName>
  <email>string</email>
  <password>string</password>
  <phone>string</phone>
  <userStatus>0</userStatus>
</User>
```

```json
{
  "id": 0,
  "username": "string",
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "password": "string",
  "phone": "string",
  "userStatus": 0
}
```

<h3 id="getuserbyname-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|successful operation|[User](#schemauser)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid username supplied|No hay Schema|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|User not found|No hay Schema|

<aside class="success">
Esta operación no requiere autenticación.
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X GET https://petstore.swagger.io/v2/user/{username} \
  -H 'Accept: application/xml'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');

const headers = {
  'Accept':'application/xml'
};

fetch('https://petstore.swagger.io/v2/user/{username}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## updateUser

<a id="opIdupdateUser"></a>

`PUT /user/{username}`

*Updated user*

This can only be done by the logged in user.

> Parámetro Body

```json
{
  "id": 0,
  "username": "string",
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "password": "string",
  "phone": "string",
  "userStatus": 0
}
```

<h3 id="updateuser-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|username|path|string|true|name that need to be updated|
|body|body|[User](#schemauser)|true|Updated user object|

<h3 id="updateuser-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid user supplied|No hay Schema|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|User not found|No hay Schema|

<aside class="success">
Esta operación no requiere autenticación.
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X PUT https://petstore.swagger.io/v2/user/{username} \
  -H 'Content-Type: application/json'

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');
const inputBody = {
  "id": 0,
  "username": "string",
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "password": "string",
  "phone": "string",
  "userStatus": 0
};
const headers = {
  'Content-Type':'application/json'
};

fetch('https://petstore.swagger.io/v2/user/{username}',
{
  method: 'PUT',
  body: JSON.stringify(inputBody),
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

## deleteUser

<a id="opIddeleteUser"></a>

`DELETE /user/{username}`

*Delete user*

This can only be done by the logged in user.

<h3 id="deleteuser-parameters">Parámetros</h3>

|Nombre|Ubicación|Tipo|Requerido|Descripción|
|---|---|---|---|---|
|username|path|string|true|The name that needs to be deleted|

<h3 id="deleteuser-responses">Respuestas</h3>

|Codigo de estadp|Significado|Descripción|Schema|
|---|---|---|---|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid username supplied|No hay Schema|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|User not found|No hay Schema|

<aside class="success">
Esta operación no requiere autenticación.
</aside>

  

#### Ejemplos de Codigo

```shell
# Ejemplo de código usando curl
# Usted puede usar wget
curl -X DELETE https://petstore.swagger.io/v2/user/{username}

```

```nodejs
# Ejemplo de código usando NodeJS

const fetch = require('node-fetch');

fetch('https://petstore.swagger.io/v2/user/{username}',
{
  method: 'DELETE'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

![](template/Final.png)

[GBM-we build clouds BN]: template/Logo.png