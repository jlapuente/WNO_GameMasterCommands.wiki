# Guía de comandos

En esta sección se detallan los comandos disponibles, su uso y los parámetros requeridos.

## Comando: `/RevisionMedica`

- **Descripción**: Este comando permite a los jugadores revisar el estado de salud del personaje al que está mirando.
- **Uso**: `/RevisionMedica <tipo> <autome>`
- **Parámetros**:
  - `<tipo>`: El tipo de revisión médica a realizar, las opciones son `heridas` o `enfermedades`
  - `<autome>`: Si queremos que el comando realice los /me por nosotros. Útil si no tenemos buen transfondo médico y no sabemos que rolear. Las opciones son `true` o `false`
  
- **Ejemplo**:
    ```bash
    /RevisionMedica heridas false
    /RevisionMedica enfermedades true
    ```

---
