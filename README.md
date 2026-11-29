# Catálogo Guapas & Guapos

Catálogo web de ropa infantil (Niña / Niño). Cada prenda se pide por WhatsApp al +57 312 464 2074.

**Enlace público:** https://34lau.github.io/CATALOGO-GUAPAS-GUAPOS/

## Enlaces directos para campañas

| Abre en… | Enlace |
|---|---|
| Sección Niña | `…/CATALOGO-GUAPAS-GUAPOS/#nina` |
| Sección Niño | `…/CATALOGO-GUAPAS-GUAPOS/#nino` |
| Una categoría | `#nina-chaquetas`, `#nina-chalecos`, `#nina-sacos`, `#nina-conjuntos`, `#nina-pantalones`, `#nina-faldas`, `#nino-chaquetas`, `#nino-sacos`, `#nino-camisetas`, `#nino-sets`, `#nino-pantalones` |
| Una prenda | la referencia en minúscula, p. ej. `#na-chq-04` |

## Cómo agregar o quitar una prenda

1. Sube la foto a la carpeta `img/` en formato `.webp`, de 720 × 900 px (proporción 4:5), con un nombre como `na-chq-11.webp`.
2. En `data.js`, añade una línea en la sección correspondiente. Para un nuevo color de un modelo que ya existe, agrega la variante dentro de `c:[ … ]`.
3. Para quitar una prenda, borra su línea (o su variante) en `data.js`.

Prefijos: `na-` niña, `no-` niño · `chq` chaquetas, `chl` chalecos, `sue` sacos/buzos, `cnj` conjuntos, `pan` pantalones, `fal` faldas y shorts, `cam` camisetas, `set` sets.

## Archivos

- `index.html`: diseño y funcionamiento del catálogo
- `data.js`: lista de prendas, colores y descripciones
- `img/`: fotos de las prendas, logo y mascota
