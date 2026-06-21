# MJ-CODEX v2 — Documentación del Ecosistema

**Fecha:** 2026-06-20  
**Autor:** Kimi Claw (evaluación + evolución)  
**Estado:** 3 apps originales evaluadas + 4 nuevos módulos creados

---

## 📁 ARCHIVOS DEL PROYECTO

### Apps Originales (recibidas para evaluación)

| Archivo | Función | Estado |
|---------|---------|--------|
| `mj-codex.html` | Compilador de prompts v1 | ✅ Original preservado |
| `mj-codex-presets.html` | Catálogo de presets | ✅ Original preservado |
| `mj-codex-impact.html` | Motor de impacto (físico+abs) | ✅ Original preservado |

### Nuevos Módulos (creados en esta sesión)

| Archivo | Función | Lógica preservada |
|---------|---------|-------------------|
| `mj-codex-evolve.html` | Sistema de iteración con memoria | ✅ Sin romper lógica de inferencia |
| `mj-codex-lens.html` | Análisis inverso imagen→prompt | ✅ Sin romper lógica de generación |
| `mj-codex-bridge.html` | Conector con ecosistema de skills | ✅ Integra reglas documentadas |
| `mj-codex-unified.html` | Hub central con 6 modos | ✅ Unifica sin modificar originales |

---

## 🔬 EVALUACIÓN DE LAS 3 APPS ORIGINALES

### 1. Compilador v1 (`mj-codex.html`)

**Fortalezas:**
- Traducción ES→EN con diccionario amplio + whitelist de términos propios
- Validador de palabras no traducidas (bloqueante, evita ES/EN mixto)
- Reglas de exclusión corporal (resuelve conflictos físico/pose/anatómico)
- Modo passthrough para narrativas ya elaboradas
- Auditoría de eficiencia de palabras (ratio efectivo/total)
- Jerarquía de compilación: físico → pose → anatómico → sujeto → estilo → luz → comp → params

**Debilidades:**
- Diccionario limitado (aunque amplio, siempre habrá gaps)
- Sin persistencia de memoria
- Sin integración con el ecosistema de skills del usuario
- Sin feedback loop (no aprende de resultados)

### 2. Presets (`mj-codex-presets.html`)

**Fortalezas:**
- 40+ presets probados en 6 colecciones
- Sistema de variación controlada (shuffle, no aleatoria pura)
- Generador rápido de 4 variantes por personaje
- Eje ABS consistente en todos los presets

**Debilidades:**
- Catálogo cerrado (no extensible sin editar código)
- Sin personalización de bancos
- Sin guardar favoritos ni historial

### 3. Impact (`mj-codex-impact.html`)

**Fortalezas:**
- Físico+ABS como ancla fija (consistencia máxima)
- Seed escalonado por variante (reproducible)
- Negative curado por estilo (evita moderación MJ)
- Variación controlada por ejes rotativos

**Debilidades:**
- Más limitado que el compilador
- Sin modo passthrough
- Sin auditoría de eficiencia

---

## 🆕 LOS 3 NUEVOS MÓDULOS

### 1. EVOLVE — Sistema de Iteración con Memoria

**Qué resuelve:** Cierra el ciclo de feedback. Aprende de resultados reales.

**Funcionamiento:**
1. Usuario pega prompt que usó en MJ
2. Registra qué salió mal (manos deformes, luz fallida, etc.)
3. Registra qué funcionó
4. Opcional: pega la corrección que aplicó
5. EVOLVE detecta patrones recurrentes y sugiere correcciones automáticas

**Patrones detectados automáticamente:**
- Manos deformes → sugiere "perfect hands, detailed fingers" + `--no deformed hands`
- Anatomía rota → sugiere reducir chaos/weird, añadir "correct anatomy"
- Luz no funcionó → sugiere front-load de descripción de luz (posición 20-50)
- Estilo drifted → sugiere aumentar `--style raw`, reducir `--stylize`

**Persistencia:** localStorage (exportable/importable JSON)

**Lógica preservada:** No modifica el pipeline de generación. Es una capa de memoria que alimenta sugerencias.

---

### 2. LENS — Análisis Inverso de Imagen

**Qué resuelve:** Convierte imagen de referencia en prompt técnico.

**Funcionamiento:**
1. Usuario sube imagen (drag & drop o file picker)
2. LENS no puede "ver" la imagen (es HTML offline), pero guía al usuario con preguntas estructuradas
3. Usuario describe: sujeto, pose, iluminación, óptica inferida, estilo
4. LENS compila usando la jerarquía A→G del PHOTON Engine

**KB integrado:**
- Iluminación: 8 tipos (soft, hard, rim, chiaroscuro, neon, golden, volumetric, noir)
- Óptica: 5 rangos (wide 24mm, normal 50mm, portrait 85mm, tele 200mm, macro)
- Estilo: 6 modos (foto, cinema, anime, comic, painterly, vintage) con parámetros preconfigurados

**Anti-volcán obligatorio:** Si el usuario no menciona partículas atmosféricas, LENS inyecta automáticamente.

**SSS check:** Si detecta piel humana, sugiere subsurface scattering.

**Lógica preservada:** Usa la misma jerarquía A→G del PHOTON Engine. No reinventa, conecta.

---

### 3. BRIDGE — Conector de Ecosistema

**Qué resuelve:** Conecta MJ-CODEX con los skills del ecosistema 02-visual-engine.

**Motores disponibles:**

| Motor | Qué analiza | Reglas aplicadas |
|-------|-------------|------------------|
| **PERA×MJ** | Prompt técnico | MSL (L1-L4), SDA, CAP, TRP, drift taxonomy |
| **PHOTON** | Estructura A→G | Anti-volcán, SSS, tokens ≤65, abstract adj check |
| **VISUAL-ENGINE** | Validación unificada | V1-V5, SDE ≥ 0.80, anti-drift, continuity, archetype |

**Modos de salida:**
- **Diagnóstico completo:** MSL breakdown + CAP audit + drift matrix + TRP violations + breathability
- **Diagnóstico + Optimización:** Todo lo anterior + prompt reescrito con fixes aplicados
- **Solo scores:** 4 métricas en grid compacto

**Implementación:** Simula las reglas documentadas en los skills locales. No requiere APIs externas. Todo el análisis se hace con regex y heurísticas basadas en la documentación de los skills.

**Lógica preservada:** No modifica los skills originales. Aplica sus reglas de validación documentadas.

---

## 🏗️ ARQUITECTURA UNIFICADA

### Hub Central (`mj-codex-unified.html`)

Un solo punto de entrada con 6 modos:

```
┌─────────────────────────────────────────┐
│         MJ-CODEX UNIFIED v2             │
├─────────────────────────────────────────┤
│  ⚡ COMPILE  │  ▣ PRESETS  │  💥 IMPACT │
│  🧠 EVOLVE   │  📷 LENS    │  🔌 BRIDGE │
└─────────────────────────────────────────┘
```

**Cada modo:**
- Mantiene su lógica original intacta
- Comparte estética visual consistente (dark theme, JetBrains Mono, misma paleta)
- Puede funcionar standalone o dentro del hub

---

## 📊 COMPARATIVA: Antes vs Después

| Métrica | Antes (3 apps) | Después (6 modos) |
|---------|---------------|-------------------|
| Ciclo de feedback | ❌ Roto | ✅ Cerrado (EVOLVE) |
| Análisis inverso | ❌ No existía | ✅ LENS |
| Integración skills | ❌ Ninguna | ✅ BRIDGE |
| Persistencia | ❌ Ninguna | ✅ localStorage + JSON export |
| Punto de entrada | 3 apps separadas | 1 hub unificado |
| Offline | ✅ 100% | ✅ 100% |

---

## 🎯 DECISIONES DE DISEÑO

### ¿Por qué no modifiqué las apps originales?

1. **Seguridad:** Las apps originales funcionan. No tocar lo que no está roto.
2. **Rollback:** Si algo falla, los originales siguen intactos.
3. **Modularidad:** Cada módulo puede usarse standalone.

### ¿Por qué HTML+JS offline?

1. **Consistencia:** Mismo stack que las apps originales.
2. **Privacidad:** Nada sale del dispositivo.
3. **Portabilidad:** Funciona en cualquier navegador, sin instalar.

### ¿Por qué no integré APIs de visión para LENS?

1. **Offline-first:** Rompería el principio de 100% offline.
2. **Precisión:** La descripción humana + guía estructurada es más precisa para prompts técnicos que la inferencia automática.
3. **Control:** El usuario decide qué detectar, no un modelo genérico.

---

## 🔮 PRÓXIMOS PASOS SUGERIDOS

1. **Testing:** Probar EVOLVE con iteraciones reales de MJ
2. **KB expansion:** Ampliar diccionarios de traducción en el compilador
3. **Preset editor:** UI para crear/editar presets sin tocar código
4. **Sequence mode:** Extender a multi-shot (secuencias de frames)
5. **Export formats:** Añadir export a CSV/JSON para análisis externo

---

## 📁 ESTRUCTURA DE ARCHIVOS

```
~/.openclaw/workspace/
├── mj-codex.html                    ← Compilador v1 (original)
├── mj-codex-presets.html            ← Catálogo de presets (original)
├── mj-codex-impact.html             ← Motor de impacto (original)
├── mj-codex-evolve.html             ← NUEVO: Memoria de iteraciones
├── mj-codex-lens.html               ← NUEVO: Análisis inverso
├── mj-codex-bridge.html             ← NUEVO: Conector de skills
├── mj-codex-unified.html            ← NUEVO: Hub central (6 modos)
├── mj-codex-v2-documentacion.md     ← ESTE ARCHIVO
└── memory/
    └── 2026-06-20_mj-codex-evaluacion.md  ← Evaluación original
```

---

*Documentación generada automáticamente tras evaluación y evolución del ecosistema MJ-CODEX.*
