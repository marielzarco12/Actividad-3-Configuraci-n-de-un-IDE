
## Plantilla A3 (.md)

# Actividad 3 — Configuración de un Entorno de Desarrollo Integrado (IDE)

**Alumno:** Zarco Lopez Ayelen Mariel 
**Grupo:** 2IRD-G1
**Fecha:** 19 de enero de 2026
**Unidad:** 1

## 1. IDE seleccionado
- IDE:Intellij
- Versión: 2025.2
- Sistema operativo: Windows

## 2. Justificación
- Criterio 1: Gracias a su capacidad de análisis avanzado y autocompletado inteligente, IntelliJ IDEA optimiza el flujo de trabajo del programador, garantizando una mayor precisión en el código y una reducción significativa de vulnerabilidades o errores sintácticos.
- Criterio 2:Dispone de una interfaz altamente intuitiva y configurable, permitiendo adaptar el entorno de trabajo a las necesidades específicas del usuario.
- Criterio 3:Integra capacidades avanzadas de análisis estático y dinámico en tiempo real, garantizando una evaluación continua de la calidad del código durante el proceso de desarrollo.

## 3. Requisitos previos
- Requisito 1:El sistema requiere un entorno operativo basado en arquitectura de 64 bits, siendo plenamente compatible con las plataformas Windows, macOS y GNU/Linux.
- Requisito 2:Memoria RAM se establece un requerimiento mínimo de 4 GB de capacidad, si bien se recomienda una dotación de 8 GB para garantizar un rendimiento óptimo y una respuesta fluida del entorno.
- Requisito 3:Almacenamiento en Disco es imperativo disponer de un espacio libre mínimo de 2 GB, destinado tanto a la instalación del entorno de desarrollo (IDE) como al alojamiento de los activos y archivos de proyecto.
- Permisos:
- Se requieren permisos de nivel administrador para la correcta ejecución del instalador y la configuración de las variables del sistema.
- El usuario debe contar con permisos de escritura y lectura en disco para la gestión de proyectos, almacenamiento de configuraciones y la integración de complementos.
- Es indispensable el acceso a Internet para la descarga inicial del software, la gestión de actualizaciones críticas y la resolución de dependencias externas.

## 4. Instalación (paso a paso)
1. Proceda con la descarga de la versión IntelliJ IDEA 2025.2, seleccionando el paquete de instalación compatible con su sistema operativo.
2. Localice el archivo descargado y ejecute el instalador para iniciar el proceso de configuración.
3. Lea y acepte el Acuerdo de Licencia y las condiciones de uso para continuar.
4. Especifique el directorio o carpeta local donde se alojarán los archivos del entorno de desarrollo (IDE). 
5. Determine las opciones de personalización, tales como la creación de accesos directos en el escritorio y la gestión de asociaciones de extensiones de archivo.
6. Inicie formalmente el proceso de transferencia de archivos y configuración de componentes.
7. Permanezca a la espera mientras el asistente concluye las tareas de instalación técnica.
8. Ejecute el software a través del acceso directo generado o mediante el menú de aplicaciones del sistema operativo.

### 4.1 Verificación
- ¿Cómo comprobé que funciona?
Se validó la operatividad del software mediante la creación y ejecución de un programa de prueba inicial. La ejecución se realizó satisfactoriamente a través de la interfaz de usuario, confirmando el flujo de trabajo previsto.
- Evidencia (captura o descripción):
![evidencia](./img/verificacion.png)


## 5. Configuración inicial
### 5.1 Ajustes básicos
- Defina la preferencia estética entre las interfaces clara u oscura, con el objetivo de optimizar la ergonomía visual según las condiciones de iluminación.

- Ajuste la familia y el cuerpo de la fuente en el editor para maximizar la legibilidad del código fuente.

- Incorpore módulos complementarios específicos para el lenguaje de programación o el flujo de trabajo requerido, potenciando la funcionalidad del entorno.


### 5.2 Extensiones / plugins

| Extensión/Plugin | Función |   Por qué    |
|---|---|---|
| Code With Me|Facilita la programación colaborativa y la edición simultánea en tiempo real. |Optimiza la sinergia en proyectos grupales y agiliza los procesos de mentoría o asistencia técnica. |
|Rainbow Brackets|Implementa una distinción cromática para estructuras de delimitación (paréntesis, llaves y corchetes).|Incrementa la legibilidad del código y reduce el tiempo de depuración en estructuras anidadas complejas.|
|SonarLint|Realiza un análisis estático del código para identificar vulnerabilidades, malas prácticas y deudas técnicas.|Realiza un análisis estático del código para identificar vulnerabilidades, malas prácticas y deudas técnicas.|
|Key Promoter X|Notifica y sugiere los comandos de teclado equivalentes a las acciones ejecutadas mediante la interfaz gráfica.|Acelera la curva de aprendizaje y mejora significativamente la eficiencia operativa del desarrollador.|

### 5.3 Herramientas adicionales (si aplica)
- Compilador/intérprete: N/A
- Prueba:N/A

## 6. Prueba final (mini-ejercicio)
```
public class verificacionAplicada {
    import javax.swing.JOptionPane;
    public static void main (String[] args) {


        double promedio= 0.0, calif1 = 0.0, calif2 = 0.0, calif3 = 0.0;

        calif1 = Double.parseDouble(JOptionPane.showInputDialog("Introduce la calificacion 1"));
        calif2 = Double.parseDouble(JOptionPane.showInputDialog("Introduce la calificacion 2"));
        calif3 = Double.parseDouble(JOptionPane.showInputDialog("Introduce la calificacion 3"));

        promedio = (calif1 + calif2 + calif3)/3;

        if(promedio >= 7.0) {
            JOptionPane.showMessageDialog(null, "Aprobado");

        }else{
            JOptionPane.showMessageDialog(null, "Aprobado");
        }

```

## 7. Conclusiones

La fase de instalación y configuración de IntelliJ IDEA 2025.2 se completó satisfactoriamente, cumpliendo con los estándares de operatividad previstos y sin presentar incidencias técnicas. Este entorno de desarrollo integrado (IDE) se consolida como una solución de alta eficiencia para la ingeniería de software, al centralizar capacidades críticas como la asistencia inteligente de código, mecanismos avanzados de depuración y una gestión integral de proyectos en una plataforma unificada.

Asimismo, el uso de IntelliJ IDEA potencia significativamente la curva de aprendizaje y el rendimiento del desarrollador, al mitigar la recurrencia de errores sintácticos y optimizar los ciclos de desarrollo. Por consiguiente, se ratifica como una herramienta idónea tanto para entornos académicos como para el ejercicio profesional en el ámbito del desarrollo de software.



