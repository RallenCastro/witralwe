# Witralwe
Witralwe es una herramienta web interactiva diseñada para tejedoras y tejedores de witral (telar mapuche). Permite diseñar patrones textiles en una grilla de píxeles, previsualizar la armonía de colores en repetición continua y calcular automáticamente la cantidad exacta de hilos necesarios para el urdido según la técnica tradicional empleada.

### el problema
Al planificar un txariwe o txarilonko (prenda/faja mapuche), el proceso de “visualizar” o probar combinaciones de colores o proporciones suele ocurrir sobre el telar:
Tiempo y material: Una paleta de lanas puede lucir bonita a simple vista, pero plasmada en el telar puede no funcionar o colocarse los colores donde no encajan, todo eso ya una vez el telar está urdido y tejido. Deshacer un Ñimin implica tiempo que pueden conllevar horas, perdido, además de lana ya recortada que en algunos casos no alcanza a ser reutilizada.
El cálculo de urdimbre: para tejedores/as principiantes, incluso algunas experimentadas, puede resultar confuso o tardado calcular la cantidad de lana, pares de hilos o ancho equivalente para cada telar, especialmente si se intercambia entre las técnicas (suplementaria, complementaria, peinecillo).
herramientas actuales: si se busca algo similar, lo más útil es una grilla de pixeles cualquiera, pero no tiene las herramientas para crear intuitivamente tejidos mapuche, o el planeo de cuanta lana se ocupa, además de que no se puede visualizar más realísticamente.

Esa etapa de experimentación es facilitada en Witralwe, lo lleva a un entorno digital, rápido y gratuito, que ayudará tanto a quien teje, como a quien busca ver cómo será el producto final de lo que compra.


### Que verás en la página
* Lienzo textil en grilla: un plano editable con píxeles adaptados para simular la tensión y proporción real en la urdimbre.
* Paleta de colores: se ofrece selección libre de colores, además de unos predeterminados comúnmente usados.
* Simular continuidad: una muestra del diseño creado, repetido verticalmente para visualizar mejor la armonía visual.
* Calculadora inteligente para la urdimbre: dependiendo de la técnica elegida, puede calcular los pares o distribución de hilos según el diseño, puede sumar en efecto espejo los bordes, que también pueden ser diseñados (solo estarán disponibles las técnicas suplementaria y peinecillo en la primera versión de la página).
* Herramientas de diseño prácticas: como mencionado antes, se integra simetria o “efecto espejo” verticalmente (horizontal planeado a futuro) para la creación de iconografía simetrica como para los lukutuwe, además, de un historial con deshacer y rehacer.
* Local y exportar: en primera instancia lo que se crea de queda guardado en el navegador (localstorage), el respaldo/carga de proyectos en formato .json

### stack tecnológico
El proyecto se planificó simple por ahora, una SPA (Single Page Application), sin servidores externos ni bases de datos.

Se usa React y Typescript como Frontend, con Vite como Builder, Tailwind CSS para los estilos, Se utiliza el <canvas> de HTML5 para el renderizado gráfico y Github pages como Despliegue.

### Instalación y uso local (desarrollador)
1. Clonar el repositorio “git clone https://github.com/RallenCastro/witralwe.git”
 “cd witralwe”
2. Instalar dependencias “npm install”
3. Inicializar el servidor “npm run dev”
4. Compilar para producción “npm run build”
			           “npm run deploy”

### Importante antes del deploy
Antes de ejecutar npm run deploy, asegúrate de configurar la propiedad base en vite.config.ts con el nombre exacto del repositorio para que las rutas de los scripts y estilos carguen correctamente:
“””
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
  base: '/Nimiwe/', 
})
“””

### roadmap
[x] Definición de arquitectura y modelado de datos textiles.

[ ] Implementación del lienzo de píxeles con soporte de simetría y paleta de lanas

[ ] Cálculo diferencial (Urdimbre Complementaria y Peinecillo).

[ ] Vista previa de repetición continua.

[ ] Exportación de ficha técnica imprimible (.png) y respaldo de diseños (.json).

[ ] Biblioteca base de diseños tradicionales mapuche editables.
