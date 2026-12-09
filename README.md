# Dashboard de costos y operación de workflows en AIDP

El [notebook de AIDP](dashboard_costos_aidp.ipynb) calcula y guarda estimaciones de costos por ejecución. El dashboard interactivo permite comparar periodos semanales y mensuales y filtrar por workflow, compute y tipo de disparo. Incluye indicadores de costo, ejecuciones exitosas, fallos, reintentos y duración.

## Requisitos

- Un compute de AIDP con notebooks Python, una sesión activa de Spark disponible como `spark`, PySpark e IPython.
- Permisos de lectura sobre las fuentes de observabilidad y permisos para crear, consultar e insertar mediante `MERGE` en la tabla Delta de costos.
- Un visor que permita ejecutar JavaScript en la salida del notebook, o un navegador para abrir la exportación HTML.

## Configuración y ejecución

1. Importa `dashboard_costos_aidp.ipynb` en AIDP y asígnale un compute activo.
2. En la sección **Configuración del análisis**, ajusta `WORKSPACE_KEY`, `WORKSPACE_NOMBRE`, `ZONA_HORARIA` y `PRECIO_AIDPU_USD` al entorno de destino. Revisa también los límites de detalle y los umbrales de duración y antigüedad.
3. Ajusta las rutas en `TABLAS`. La fuente `jobs` es obligatoria. La fuente `clusters` aporta los perfiles de capacidad para estimar costos. `tasks`, `metrics` y `logs` complementan la trazabilidad, las métricas y los registros según su disponibilidad. Los logs se vinculan cuando `id_proceso` contiene el identificador real de la ejecución de tarea.
4. Revisa el destino Delta `default.observability.aidp_job_run_costs`. Si utilizas otra ruta, actualiza las referencias en la sección **Lectura y preparación de datos**, incluida la consulta de control al final de la celda.
5. Actualiza las fuentes de observabilidad tras finalizar los workflows y ejecuta **Run all**. Revisa el conteo **Costos guardados**, la cobertura de las fuentes y las ejecuciones sin estimación.
6. Si el visor limita la salida interactiva, activa `EXPORTAR_HTML` en la última celda y ejecútala para generar `Dashboard_costos_workflows_AIDP.html`. Abre el archivo en un navegador. El HTML incorpora datos del entorno, por lo que debe manejarse igual que las fuentes que lo alimentan.

## Persistencia y alcance del cálculo

La sección 2 consulta las fuentes de observabilidad en modo lectura, crea la tabla Delta de costos si hace falta e inserta los registros nuevos mediante `MERGE`. La clave es `workspace_key` más `job_run_key`. El cálculo de una ejecución ya registrada se conserva al volver a ejecutar el notebook, incluso si cambia la tarifa o aparece información adicional.

El costo estimado en USD multiplica la capacidad de referencia en AIDPU/h por la duración en horas y la tarifa por AIDPU. La capacidad usa el perfil observado del compute, con el mínimo de workers configurado. El cálculo carece de un historial de autoscaling y de un reparto del costo entre ejecuciones solapadas. Las ejecuciones sin duración válida, sin perfil compatible o con varios computes pueden quedar sin estimación. Usa los resultados para análisis operativo. Para conciliación financiera, consulta la facturación del entorno.

## Mantenimiento

Guarda el notebook sin salidas de ejecución antes de abrir un pull request. En el entorno de AIDP, verifica que puedas leer la fuente principal, que puedas escribir en la tabla de destino y que los filtros del dashboard respondan al cambiar de periodo. Comparte los HTML y CSV generados únicamente por los canales autorizados para los datos del entorno.
