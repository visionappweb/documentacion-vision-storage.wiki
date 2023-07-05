# GET FILE

## Header Autorización:

- AccessKeyId
- SecretAccessKey

```javascript
{
    "AccessKeyId" : "***********************************",
    "SecretAccessKey" : "***********************************"
}
```
## Parametros:
   
    host = http://storage.visionappweb.com/
    storage test = cloud-auditmed
    directorio = /auditmed/name-file.png

## Ejemplo:

    GET:http://storage.visionappweb.com/cloud-auditmed/auditmed/ePt7UXThyrn3ncF0snHlpa5cBNfnUpMheE1Lcfk2.png



____
# POST FILE

    http://api.visionappweb.com/api/storage/files

___
### Header Autorización:

- AccessKeyId
- SecretAccessKey

```javascript
{
    "AccessKeyId" : "***********************************",
    "SecretAccessKey" : "***********************************"
}
```
___

### Body form-data:

El Endpoint Recibe N cantidad de archivos en su Body form-data siempre y cuando el peso total de los archivos no excedan los 40MG

| File      | Tipo                                                   |Descripción |
|-----------|--------------------------------------------------------|------------|
| Files (N) | (.bmp, .jpg, .gif, .jpg, jpeg, png)                    | Imagenes   |
| Files (N) | ( .doc, .docx, .pdf, .ppt, .pptx, .xls, .xlsx, .txt)   | Documentos |
| Directory | /path/                                                 | Directorio |

___

## Respuesta 
___
### Exitosa:

- Código de estado: 201 "Recurso creado exitosamente."

___

## Respuesta de Error:

- Código de estado: 400 Bad request

```javascript
{
    "message" : "Descripción del error"
}
```
----
Código de estado: 401 Unauthorized

- message

```javascript
{
    "message": "Descripción del error"
}
```


    
    
    