## GitFlow

Para el trabajo a realizar en la asignatura, utilizaremos el flujo GitFlow, con el cual lograremos el cometido de implementación de las historias de usuario concernientes a los sprints de desarrollo para lograr construir Vinilos

### Ramas
---
  
| Nombre de la Rama | Propósito                     |
| ----------------- | ----------------------------- |
| main            | Versión final del código lista para producción |
| release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
| develop | Integración de todas las ramas |
| feature/nombre-personalizado | Rama temporal de trabajo para una historia de usuario puntual, se debe empezar por feature y seguido de un nombre personalidad según como elija el desarrollador. |

### Flujo
---

![image](https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/a5b17f65-2f9c-482d-9ba4-3510d73a082e)

#### Acuerdos

| Acción                    | Quién          | Cuándo          | Dónde         |
| ------------------------- | -------------- | --------------- | --------------|
| Clonación del Repositorio | Todos | Antes de empezar| Local |
| Hacer PULL de develop | Programador encargado | Mientras se implementa una HU y se cierra otro PR en el proceso | Local |
| Push al repositorio | Todos | Cada vez que se realice un commit o que se agreguen funcionalidades que sean generales para el equipo | Local |
| Pull del Repositorio | Todos | Cada vez que un miembro del equipo realiza integraciones a la rama develop | Local         |
| Solicitud del Pull-request (PR) de una feature a develop| Programador encargado | Cuando se considera que el objetivo de la funcionalidad fue realizado y se verificó la correcta ejecución y cobertura de los tests, el proceso de integración debe hacerse siguiendo la modalidad “squash and merge” | Repositorio remoto |
| Si se acepta el pull-request se integra en la rama develop | Programador encargado | Al finalizar la revisión de pares y la HU cumple con los criterios | Repositorio remoto |
| Crear solicitud de cambios | Compañero | Si se requieren correcciones en el PR | Local |
| Subir corrección | Programador encargado | Si se creó una solicitud de cambio | Local |
| PR develop a release | Todos | Al finalizar las funcionalidades de la iteración, para realizar el paso a release, se requiere que la totalidad de pruebas se realice en diferentes versiones de dispositivos y APIs de Android | Remoto |