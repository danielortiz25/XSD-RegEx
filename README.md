# Validación de XML con XSD y Expresiones Regulares

Este repositorio contiene un documento XML con datos de usuarios y un esquema XSD encargado de validar su estructura, formato y restricciones. La actividad forma parte del RA 4 del módulo Lenguajes de Marcas, centrado en la validación de documentos XML mediante XSD y expresiones regulares.

## Archivos del repositorio

- usuarios.xml – Documento XML con varios usuarios de ejemplo.
- usuarios.xsd – Esquema XSD que valida el XML.
- video-validacion.mp4 – Grabación mostrando la validación en VS Code y el uso de regex101.
- README.md – Documento explicativo del proyecto.

## Estructura del XML

Cada usuario del XML contiene los siguientes elementos:

- nombreUsuario
- email
- telefono
- codigoPostal
- contrasena

El XML referencia al XSD mediante:

```xml
xsi:noNamespaceSchemaLocation="usuarios.xsd"
```
|

## Nota sobre la validación de la contraseña

La actividad exige que la contraseña incluya mayúsculas, minúsculas, números, símbolos y un mínimo de 8 caracteres.  
Sin embargo, el motor de expresiones regulares de XML Schema (XSD) no soporta lookaheads, por lo que expresiones como:

```
(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^A-Za-z0-9])
```

no son compatibles y generan error en VS Code.

Por este motivo, en el XSD se valida únicamente la longitud mínima.  
La validación completa de complejidad se demuestra en regex101.com, tal como solicita la actividad, y se muestra en el vídeo incluido.

## Herramientas utilizadas

- Visual Studio Code
- Extensiones XML/XSD
- regex101.com
- Git y GitHub
- Grabación de pantalla para la validación

## Validación incluida

El vídeo muestra:

1. El XML y el XSD abiertos en VS Code
2. La validación automática del XML contra el XSD
3. Las expresiones regulares probadas en regex101
4. Explicación de las restricciones aplicadas

## Estado final del proyecto

El XML valida correctamente contra el XSD.  
Las expresiones regulares cumplen los requisitos de la actividad.  
El repositorio contiene todos los elementos solicitados para la entrega.
