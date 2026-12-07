# Skills de Daniel — copia maestra

Repositorio **privado** con la copia maestra de los skills que Daniel usa con Claude.
Claude usa la versión guardada en la configuración de Claude; este repositorio es
el respaldo con **historial de versiones**: cada cambio queda como un commit y se
puede volver a cualquier versión anterior.

## Estructura

```
skills-daniel/
├── README.md          ← este archivo: reglas y forma de trabajar
├── INVENTARIO.md      ← lista de todos los skills, estado y última actualización
├── CHANGELOG.md       ← registro de cambios, del más reciente al más antiguo
└── skills/
    └── <nombre-del-skill>/
        └── SKILL.md   ← el skill tal como está guardado en Claude
```

## Reglas

1. **Un skill = un proceso.** Si un skill crece demasiado o mezcla procesos, se divide.
2. **Nombre: acción + qué + empresa**, en minúsculas y con guiones.
   Ejemplos: `cotizar-controls-geomec`, `propuesta-tecnica-geomec`, `post-linkedin-personal`.
   (`cotizar-equipos-controls` mantiene su nombre original para no duplicarlo en Claude.)
3. **La descripción decide cuándo se activa.** Debe decir cuándo usarlo, con las frases
   que Daniel realmente dice.
4. **Procedimiento adentro, datos afuera.** Precios, clientes, tipos de cambio y
   cotizaciones viven en Excel, Notion o archivos; el skill dice dónde leerlos.
   Los datos estables que sí van en el skill se marcan como
   **"Datos vigentes (actualizado: mes-año)"**.
5. **Nunca en un skill:** contraseñas, claves, datos bancarios completos ni
   información confidencial de clientes.

## Cómo actualizar un skill

1. Usar el skill en un caso real y anotar lo que falló o faltó.
2. Pedirle a Claude el cambio ("agrega esto al skill…").
3. Revisar la tarjeta que muestra Claude y guardarla en Claude.
4. Actualizar `skills/<nombre>/SKILL.md` aquí con la misma versión, anotar el cambio
   en `CHANGELOG.md`, actualizar la fecha en `INVENTARIO.md` y hacer commit.
5. Probar el skill con un caso real.

Revisión mensual: repasar `INVENTARIO.md`, marcar como "Archivado" lo que no se usa
y revisar los datos fechados.
