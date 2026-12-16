# GastroPedidos · demostración pública

Versión 23.6.2. Presentación interactiva con datos ficticios. No es una instalación PHP ni procesa operaciones comerciales.

Los productos, configuración y pedidos se guardan solo en el navegador. El panel es público y no representa autenticación real. No cargar credenciales, clientes comerciales, claves API o respaldos de producción. La ubicación es opcional y consulta Photon con las coordenadas autorizadas por el visitante; verificá la dirección antes de compartirla. No se usa ninguna API de Google en esta demo. WhatsApp se simula en el navegador. Los avisos locales y los pagos ficticios no contactan a terceros. Las fotografías del ejemplo son ilustraciones generadas.

El código de producción se mantiene en un repositorio privado. Este repositorio contiene solo el artefacto de demostración, sin PHP, SQL, claves o datos del comercio.

Cada actualización del artefacto conserva el enlace de GitHub Pages. La fuente de verdad de esta edición es el proyecto privado; no editar el bundle a mano. Consultar manifest.json para la versión y huellas.

Licencia: todos los derechos reservados para el código propio. Se permite visualizar esta demostración. No se concede una licencia de redistribución o explotación comercial del producto.

Vue 3.5.47 y React 19.3.1 incluidos con licencia MIT.

# Componentes de terceros

El código propio se distribuye bajo las condiciones comerciales de LICENSE. No se atribuye la autoría de los componentes siguientes.

## Vue 3.5.47

El frontend compilado incluye el runtime de Vue. Se conserva su licencia completa:

```text
The MIT License (MIT)

Copyright (c) 2018-present, Yuxi (Evan) You

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

```

## Herramientas de compilación

El directorio frontend/package-lock.json fija las versiones y registra las licencias declaradas de dependencias, incluidos @vue/compiler-sfc, esbuild y sus dependencias. node_modules no se distribuye en este repositorio. Al modificar dependencias, revisar sus licencias y actualizar este inventario y los avisos exigidos antes de publicar.

## Imágenes y tipografías

La edición comercial neutral contiene solo SVG de interfaz y un marcador visual, sin fotografías gastronómicas, logotipos ni carteles de la instalación original. Usa fuentes del sistema, sin archivos de tipografías de terceros. Cada comercio debe aportar imágenes sobre las que tenga permiso de uso. La licencia de una fotografía cargada por un cliente no queda sustituida por la licencia del programa.

## React, React DOM y Scheduler

MIT License

Copyright (c) Meta Platforms, Inc. and affiliates.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

