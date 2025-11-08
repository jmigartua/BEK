## Chat Logging SOP (app-hub)

**Purpose**
Maintain a per-session Markdown log (`chat-log.qmd`) detailing every request and summary for the App Hub project.

### Workflow
1. **Ensure log exists**
   - Check for `chat-log.qmd` in this folder. If missing, create it with `# Chat Log`. Never delete prior entries.

2. **Capture incoming requirements**
   - Immediately append to `chat-log.qmd`:
     - `## <timestamp>` in UTC (`YYYY-MM-DD HH:MM:SSZ`) with the Madrid time in parentheses (example: `## 2025-11-04 09:21:55Z (10:21:55 CET)`).
     - `**Requirement**` followed by the user request.

3. **Document completion**
   - Before you send the last reply, structure it with a `Finished working` heading and the final Markdown summary beneath it.
   - After the message is sent, copy/paste that exact `Finished working` section **verbatim** (no rewording, no extra or missing characters, identical punctuation, spacing, emphasis, and links) under `**Summary**` for the same heading in `chat-log.qmd`. If the summary renders images or other media, transcribe the exact Markdown you showed in chat.

4. **Formatting standards**
   - Use Markdown only; include blank lines between blocks.
   - Bullet lists are welcome when they mirror the response.
   - Maintain chronological order.

5. **Scope & reuse**
   - Log only App Hub work here. For other projects, use their own subfolder under `chats/`.

6. **Session reminder**
   - At the start of each chat, open this file, acknowledge the instructions, and follow them for the session.
   - Use UTC timestamps consistently.

### What “verbatim” means
- Copy the final response text exactly as sent (including headings like `Finished working`, bullet structure, italics, code spans, punctuation, spacing, emoji, etc.).
- Do **not** paraphrase, translate, or tidy up spacing; the log must match the chat output byte-for-byte.

### Example log entry
````markdown
## 2025-11-05 10:13:59Z (11:14:04 CET)

**Requirement** recreate the website in the new project and use the local applicants.csv

**Summary**
Finished working
Landing & Config
- _quarto.yml (lines 9-40) renombré el sitio para DOCENTIAZ, dejé sólo Inicio/Dashboard en la barra y rehice el pie con enlaces internos válidos.
- index.qmd:45-155,604-636 reescribí hero, mensaje comercial, carrusel (imágenes remotas) y la cuadrícula de accesos rápidos hacia dashboard, CSV y bitácora.

Dashboard & Tarjetas
- physics-lab/index.qmd (lines 1-85) apunté los listings a applicants/*, añadí pestañas por idioma ( Castellano / Euskara ) y nuevos campos filtrables (asignatura, plan, centro).
- physics-lab/_templates/applicant-card.ejs (lines 1-105) adapté la tarjeta para usar metadatos de solicitantes (filtros por idioma, badges de asignatura/plan, ordinal numérico).
- physics-lab/_partials/title-block.html (lines 1-52) actualicé el banner de detalle con copy DOCENTIAZ, enlace de retorno y badges para expediente/DNI/idioma/email.
- physics-lab/styles.css (lines 128-140) añadí estilo al ordinal y mantuve la estética original; copié assets/uned-ehu_logo.jpg y styles/custom*.scss para conservar el look & feel.

Datos & Dossiers
- aplicants.csv (lines 9-10) separé la fila fusionada para que el CSV sea legible por pandas/Quarto.
- physics-lab/applicants/*/index.qmd generé 9 fichas (p.ej. 01_prieto-sobrino-ailette/index.qmd (lines 1-70) ) con front matter normalizado, secciones de resumen/asignatura/centro/contacto y valores de reserva cuando faltan datos.

Pruebas
- quarto render

Siguientes pasos sugeridos

1. Revisar _site/index.html en un navegador para validar la salida final.
````
