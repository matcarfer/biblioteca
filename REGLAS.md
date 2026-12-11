# Reglas

Valen para todos los repos de matcarfer. La misma copia está en `biblioteca` (antes `library`) y en `llaves`.

## Todos los repos públicos

1. Menos es más: descripción corta y simple, con fotos.
2. El link de descarga va al principio, grande y fácil de ver.
3. Inglés por defecto (`README.md`) y un link a español bien visible arriba (`README.es.md`). Vale para todos los repos, también los privados. La descripción del repo va en inglés.
4. TODOS los repos llevan la licencia completa en español (`LICENSE`) y en inglés (`LICENSE.en`). En el README va resumida en una línea, con link.
5. Todas las apps son de código cerrado: código en un repo privado `<App>-source`; el público `<App>` solo tiene README, licencia, privacidad, fotos y la descarga en Releases. Excepciones: `aic8800-wifi6-linux`, `actualizar-impresoras-de-red`, `CopiaTags`, `InstantFTP`, `sega-rally-revo-pc-stutter-fix` (GPL-3.0) y `tl-wr1043nd-v1-openwrt-mod` (GPL-2.0) son código abierto por decisión del autor, con todo el código en el repo público (sin repo `-source`).
6. Mismo modelo de licencia y mismos links de colaboración en el repo y dentro de la app, siempre en este orden: Cafecito (https://cafecito.app/matcarfer), Mercado Pago (https://link.mercadopago.com.ar/matcarfer), Ko-fi (https://ko-fi.com/matcarfer), Patreon (https://www.patreon.com/matcarfer), GitHub Sponsors (https://github.com/sponsors/matcarfer). En `.github/FUNDING.yml` el mismo orden (`github: matcarfer` y `ko_fi: matcarfer` son claves propias; el resto va en `custom`).
7. En Releases queda SOLO la última versión. Las anteriores se borran.
8. Nombre público: Matías Ferrero, siempre junto a su GitHub matcarfer (https://github.com/matcarfer), en todo: repos, licencias, créditos y dentro de las apps. Sin otros datos personales. El email no se publica en ningún repo: el contacto es el LinkedIn (perfil y demos de apps pagas).
9. Las llaves de firma no se publican nunca.
10. Compatibilidad como rango: "Compatible con Android X a Y". Y es la última versión probada de verdad. Nunca "X+".
11. Todo repo público lleva topics.
12. Ninguna demo menciona a un cliente: nombre, logo y colores propios.
13. Antes de modificar, mostrar qué se va a hacer y cómo, y esperar el OK.
14. ID interno de toda app Android propia: `io.github.matcarfer.<app>` (minúsculas, sin guiones ni espacios). El nombre visible no lleva matcarfer. Al migrar no importa tener que desinstalar la versión anterior.

## Biblioteca (`biblioteca`)

1. Inglés primero: `README.md` en inglés, `README.es.md` en español. Todo cambio va en los dos. Las filas en español enlazan al `README.es.md` de cada repo.
2. Una tabla por categoría: Android, Windows, Linux, Routers. Nada de gaming: va en `biblioteca-gaming`. Dentro de cada una, pagas (con demo gratis) primero y gratis después. Una sección sin apps no se muestra.
3. El contacto no va en la biblioteca.
4. Dentro de cada sección, orden alfabético. A la izquierda del nombre va el ícono de la app.
5. Columnas: Nombre (con link) y Descripción, de un renglón corto. Sin versión ni fecha; los detalles van en el repo.
6. Solo links al repo de cada app, nunca a la descarga. La biblioteca no tiene releases.
7. Cada app tiene su propia licencia, en su repo y dentro de la app.

## Biblioteca gaming (`biblioteca-gaming`)

1. Mismas reglas que `biblioteca`, solo para gaming. Secciones: Android, Trainers, Arreglos.
2. Aclarar al pie que las donaciones no corresponden a LD Studio.

## Al publicar una app

1. Probarla en los celulares y sacar las fotos ahí.
2. En Descargas de cada celular queda solo el último APK de esa app.
3. Verificar la firma, la descarga y los links. Actualizar la biblioteca que corresponda.
