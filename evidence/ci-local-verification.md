# Evidencia de Verificación Local (CI / Build / Lint / Regresión)

- **Proyecto:** JunaMap (`v1.0.0`)
- **Rama verificada:** `feat/estabilizacion-evaluacion-final`
- **Commit base de verificación:** `ee3ce57`
- **Fecha de ejecución:** 2026-12-02

---

## 1. Suite de Pruebas Automatizadas (`npm test`)

Comando ejecutado: `npm test` (`vitest run`)

```text
> junamap@1.0.0 test
> vitest run

 RUN  v5.1.0 C:/Users/migue/Junamap

 ✓ src/__tests__/regression.test.js (6 tests) 6ms

 Test Files  1 passed (1)
      Tests  6 passed (6)
```

Escenarios cubiertos:
- `REG-01`: Cálculo geodésico `calcDist` (Haversine) sin `NaN` ante datos numéricos de BD.
- `REG-02 / AC-03`: Filtrado por comida específica (`Completos`).
- `REG-03 / AC-04`: Caso borde sin coincidencias (`Sushi`) retorna arreglo vacío sin excepciones.
- `REG-04`: Normalización Unicode (tildes y mayúsculas).
- `REG-05 / QA-08`: Sanitización `sanitizeInput` elimina payloads XSS (`<script>`).
- `REG-06 / DA-02`: Filtrado de favoritos en Modo Invitado (`localStorage`).

---

## 2. Análisis Estático (`npm run lint`)

Comando ejecutado: `npm run lint` (`eslint .`)

- **Resultado:** Código de salida `0` (0 errores, 0 advertencias).

---

## 3. Compilación de Producción (`npm run build`)

Comando ejecutado: `npm run build` (`vite build`) tras `npm audit fix`

```text
vite v8.4.1 building client environment for production...
✓ 1915 modules transformed.
dist/index.html                   0.80 kB │ gzip:   0.50 kB
dist/assets/index-CfScU45N.css   38.20 kB │ gzip:   8.59 kB
dist/assets/index-DPvTWrDS.js   633.05 kB │ gzip: 180.46 kB
✓ built in 1.51s
```

- **Resultado:** Código de salida `0` (compilación exitosa; aviso no bloqueante de tamaño de chunk > 500 kB debido a Leaflet + React + Supabase JS en un único bundle).
