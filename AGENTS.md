# AGENTS.md

Instrucciones de trabajo para el repositorio `alternock/web_pi`.

## Proyecto

Sitio estático de una sola página (`index.html`) que lista ventajas de Pi frente a otros agentes de codificación. Sin build ni dependencias externas. Desplegado en Vercel (`proyecto_web_ai`, https://proyectowebai.vercel.app) con deployments automáticos al hacer push a `main`.

Convenciones generales:
- Idioma de la interfaz y de la documentación: **español**.
- Commits con **Conventional Commits** (`feat:`, `fix:`, `chore:`, `docs:`, etc.).
- Preferir HTML/CSS/JS vanilla; no añadir frameworks ni librerías sin autorización.

## UI/UX changes — verification gate

**Regla obligatoria:** siempre que se modifique la interfaz o la experiencia de usuario, se debe validar con Playwright en modo **headed** (navegador visible) antes de subir el cambio.

Se considera cambio de UI/UX, entre otros: maquetación, estilos, colores, tema claro/oscuro, paginador, textos visibles, iconos, animaciones y accesibilidad de `index.html`.

### Procedimiento

1. Levantar el sitio en local (eligiendo un puerto libre, p. ej. 4173):

   ```bash
   python3 -m http.server 4173
   # o: npx serve . -l 4173
   ```

2. Abrir el navegador en modo headed usando el skill `playwright-cli` instalado en el proyecto (`.agents/skills/playwright-cli`):

   ```bash
   playwright-cli open http://localhost:4173 --headed
   ```

3. Ejecutar la comprobación de lo que se cambió. Como mínimo:
   - verificar que la página carga y que el contenido esperado está visible (`playwright-cli snapshot`);
   - probar las interacciones afectadas (p. ej. alternar el tema, navegar el paginador cuando exista);
   - revisar que no haya errores en consola;
   - si algo falla, guardar `playwright-cli screenshot` como evidencia.

4. Cerrar la sesión:

   ```bash
   playwright-cli close
   ```

5. Decidir según el resultado:

   | Resultado | Acción |
   |---|---|
   | ✅ Test correcto | Hacer commit con Conventional Commits y ejecutar `git push`. |
   | ❌ Test fallido | **No hacer `git push`.** Avisar al usuario con el detalle del fallo (mensaje de error, snapshot o captura) y corregir antes de reintentar. |

### Reglas del gate

- Un push de un cambio de UI/UX sin haber ejecutado el test en modo `--headed` se considera un error del flujo de trabajo.
- Si no es posible ejecutar el navegador headed en el entorno actual, se debe informar al usuario y esperar su instrucción; **nunca** se omite la validación ni se simula su resultado.
- Los cambios que no afectan UI/UX (documentación, configuración, dependencias, issues) no requieren esta comprobación.
- Esta regla aplica al issue #2 (paginador), a mejoras del tema claro/oscuro (#3) y a cualquier cambio visual futuro.
