# HospitalCare · Diseño del pipeline de datos

**Objetivo:** que los responsables de los cuatro hospitales puedan ver dónde se está saturando la capacidad, anticipar la demanda del siguiente turno y decidir con tiempo qué recursos redistribuir. El sistema genera indicadores, previsiones y alertas operativas. **No toma decisiones clínicas ni modifica turnos o camas por su cuenta.**

## 1. Problema de negocio y tres indicadores

Los datos llegan desde sistemas distintos y no siempre están actualizados. La dirección ve las colas y la ocupación cuando ya hay poca capacidad para reaccionar. Una vista común por hospital, unidad y turno permite distinguir un pico real de un retraso en los datos y priorizar el apoyo donde haga falta.

| KPI | Cómo se calcula | Qué permite comprobar |
|---|---|---|
| Espera en urgencias (p90) | Percentil 90 de minutos entre llegada y primera atención, por hospital, turno y nivel de triaje. Contabilizar por separado las salidas sin ser atendido. | Si bajan las esperas largas, no solo el promedio. |
| Tiempo en saturación de camas | Minutos por encima del umbral operativo acordado ÷ minutos con datos válidos. La ocupación es camas ocupadas ÷ camas habilitadas; una cama cerrada no cuenta como capacidad. | Si la falta de capacidad se sostiene menos tiempo. |
| Horas extra de refuerzo | Horas extraordinarias de refuerzo por cada 100 llegadas a urgencias, por hospital y turno. | Si se cubre la demanda con menos refuerzos de última hora, sin empeorar las esperas. |

Los responsables reciben, por ejemplo, un aviso si la ocupación sube y las llegadas previstas superan la capacidad que queda en el siguiente turno. El aviso muestra hospital, unidad, demanda esperada, camas habilitadas y personal planificado. El responsable decide si revisar la cobertura del turno o coordinar capacidad con otro centro.

## 2. Qué se procesa en cada momento

- **Flujo continuo o micro-lotes frecuentes:** llegadas, triaje y primera atención en urgencias; ingresos, movimientos y altas del HIS; cambios de estado de camas. Sirven para detectar saturación ahora. Si un sistema no emite eventos, su adaptador consulta cambios desde la última marca de procesamiento. El estado muestra cuándo fue actualizado.
- **Lote diario:** turnos planificados, resumen de actividad y demoras de laboratorio, demanda histórica y calendario. Si el plan de turnos cambia durante el día y la fuente lo permite, se carga también esa actualización.
- **Integración de los cuatro centros:** un adaptador por sistema traduce a un contrato común: `hospital_id`, `unidad_id`, `evento_id`, `tipo`, `ocurrido_en`, `recibido_en` y la clave del episodio o de la cama cuando aplique. Un catálogo mapea los códigos locales; las fechas se almacenan en UTC y los turnos se calculan en hora local. Se valida antes de publicar. Las claves de origen llevan el hospital y el sistema para evitar cruces falsos.

## 3. Modelo de datos y privacidad

| Tabla | Granularidad y claves | Qué aporta |
|---|---|---|
| Hospital y unidad | Una fila por hospital y unidad; clave `hospital_id, unidad_id`. | Relacionar episodios, camas y recursos sin confundir códigos entre centros. |
| Episodio | Un episodio por `hospital_id, episodio_token`; unidad, apertura y cierre. | Agrupar eventos sin exponer el identificador de paciente. |
| Eventos asistenciales | Un evento por `hospital_id, sistema_origen, evento_id`; referencia al episodio, tipo y hora. | Reconstruir ingresos, movimientos, altas, demanda y esperas. |
| Estado de camas | Un cambio por cama y hora; estado, unidad e indicador de cama habilitada. | Reconstruir camas habilitadas, ocupadas y libres en cada corte. |
| Recursos por turno | Una fila por hospital, unidad, turno y tipo de recurso; horas planificadas, disponibles y extraordinarias. | Comparar capacidad y demanda sin guardar nombres de empleados en analítica. |
| Ocupación por intervalo | Una fila por hospital, unidad e intervalo; habilitadas, ocupadas, ratio, frescura y calidad. | Alimentar el cuadro de mando y la previsión. |
| Previsión y alerta | Hospital, unidad, horizonte, hora de cálculo, versión de modelo o regla, estado y resolución operativa. | Auditar lo que se sabía, lo que se anticipó y qué hizo el responsable. |

El adaptador elimina nombres, documentos y texto clínico libre **antes** de guardar datos en la plataforma. Los identificadores de episodio se sustituyen por tokens estables dentro de cada hospital, sin intentar vincular pacientes entre centros. Claves de pseudonimización separadas; cifrado, acceso por rol y hospital y registro de accesos. El cuadro de mando ofrece agregados. La retención de datos y copias se ajusta a la política aprobada por el hospital.

## 4. Predicción y decisión operativa

- **Objetivo principal:** número de llegadas a urgencias por hospital y hora, para las próximas 8 horas. **Estimación auxiliar:** camas ocupadas al cierre del próximo turno; partir del estado actual y sumar ingresos y traslados entrantes esperados, restando altas y traslados salientes esperados. Las tasas pueden comenzar como perfiles históricos por turno y actualizarse con el histórico disponible. La proyección se muestra junto a la capacidad prevista; no se recorta a la capacidad si eso ocultaría presión.
- **Variables en el instante de predicción:** llegadas y movimientos recientes, ocupación actual, perfil histórico por hora y día de semana, festivos, capacidad de camas y personal planificados. No se usan altas efectivas ni cargas del laboratorio que aún no se conocen al emitir la predicción.
- **Modelo inicial:** mediana histórica por hospital, día de semana y hora, con un respaldo por hospital y franja si faltan observaciones. Es barato, fácil de explicar y sirve como referencia. Si hace falta mejorar precisión, probar una regresión para recuentos con esas variables y conservarla solo si mejora la evaluación. Validar hacia delante en el tiempo con MAE de llegadas, error de ocupación y acierto/anticipación de las alertas; separar resultados por centro y turno.
- **Integración:** recomputar al cambiar de intervalo, usando las tablas analíticas y el estado reciente. Guardar instante de emisión, horizonte, entrada de referencia, valor esperado, versión y estado de calidad. La regla combina capacidad y presión **observada** o **prevista** y distingue ambos tipos de alerta.
- **Acción:** avisar al responsable de planificación con el motivo, el horizonte y el margen de capacidad. Agrupar alertas de la misma unidad y evitar avisos repetidos hasta que cambie el riesgo. Registrar si se revisa el aviso, qué acción se decide y cuándo termina el episodio de saturación.

## 5. Automatización y fiabilidad

| Control | Cómo funciona |
|---|---|
| Actualización | El consumidor procesa cada cambio, vuelve a calcular solo los intervalos afectados y publica el último corte válido. Un planificador ejecuta las cargas diarias y el cálculo de previsiones. |
| Datos incompletos | Validar esquema, claves, códigos maestros, frescura y campos obligatorios. Un denominador de cero se muestra como «no disponible», no como 0 % de ocupación. Una fuente atrasada se marca en el panel y no dispara alertas nuevas que dependan de ella. |
| Recuperación | Guardar el original minimizado y el punto de lectura. Reintentar fallos transitorios; poner datos inválidos en cuarentena con motivo y reprocesarlos tras corregirlos. Las escrituras son idempotentes: releer un evento no suma otro ingreso ni emite otra alerta. |
| Eventos tardíos y reconciliación | Ordenar por hora del evento; reconstruir el intervalo cuando llegue una corrección. Gestión de camas es la referencia del estado de cada cama. El HIS se utiliza para reconstruir episodios y detectar discrepancias, no para contar dos veces al mismo ocupante. |
| Monitorización y trazabilidad | Medir retraso desde origen a panel, frescura por fuente, volumen de rechazados, descuadres y error de previsión. Conservar IDs de origen, versión de reglas/modelo, hora de cálculo y estado de cada alerta; el personal de guardia recibe avisos de proceso si se incumplen límites acordados. |

## 6. Arquitectura: de cada fuente a la decisión

**Cómo leerlo:** flecha continua = datos o resultados; flecha discontinua = control, error o reproceso. Los adaptadores y los dos flujos pueden compartir un único servicio de procesamiento y una única base con zonas separadas. No se requiere una plataforma distinta por cada caja.

```mermaid
flowchart TB
    subgraph S["1 · Sistemas de los cuatro hospitales"]
        HIS["HIS: ingresos, movimientos y altas"]
        URG["Urgencias: llegadas, triaje y primera atención"]
        BED["Gestión de camas: estados y capacidad"]
        RH["RR. HH.: turnos, cobertura y refuerzos"]
        LAB["Laboratorio: actividad y demoras"]
        HIST["Histórico hospitalario: demanda"]
        CAL["Calendario: festivos y estacionalidad"]
    end
    subgraph I["2 · Ingesta y conservación"]
        EVT["Adaptador de eventos: mapear centro y claves"]
        BAT["Adaptador batch: cargar y mapear cortes diarios"]
        RAW[("Raw: eventos y cortes minimizados, con origen y hora")]
    end
    HIS -->|"episodios y cambios"| EVT
    URG -->|"llegadas y atención"| EVT
    BED -->|"cambios de cama"| EVT
    RH -->|"horas por unidad y turno"| BAT
    LAB -->|"actividad y tiempos por centro"| BAT
    HIST -->|"series históricas de demanda"| BAT
    CAL -->|"fecha y tipo de día"| BAT
    EVT -->|"eventos sin datos identificativos directos"| RAW
    BAT -->|"cortes de datos minimizados"| RAW

    subgraph T["3 · Validación, integración y cálculo"]
        QA{"¿Esquema, claves y frescura válidos?"}
        QUAR[("Cuarentena: dato inválido y motivo")]
        INT["Integración: códigos comunes, deduplicación y correcciones"]
        CLEAN[("Datos integrados: episodios, camas y recursos")]
        OCC[("Modelo de ocupación: camas y esperas por unidad e intervalo")]
        FEAT[("Serie de demanda y capacidad planificada")]
    end
    RAW -->|"eventos o lotes a validar"| QA
    QA -->|"OK: datos válidos"| INT
    QA -.->|"KO: errores de entrada"| QUAR
    QUAR -.->|"corregir y reprocesar"| QA
    INT -->|"hechos y cortes reconciliados"| CLEAN
    CLEAN -->|"cambios de camas y urgencias"| OCC
    CLEAN -->|"histórico, turnos y festivos"| FEAT

    subgraph D["4 · Predicción, alertas y consumo"]
        PRED["Previsión: llegadas y ocupación del siguiente turno"]
        RULE["Reglas: riesgo observado o previsto"]
        OUT[("Registro: previsiones, alertas y actuaciones")]
        DASH["Panel: ocupación, esperas, previsión y frescura"]
        PLAN["Responsable: revisa la alerta y decide el ajuste"]
    end
    FEAT -->|"series y capacidad prevista"| PRED
    OCC -->|"estado actual y demanda reciente"| PRED
    OCC -->|"ocupación y esperas observadas"| RULE
    PRED -->|"demanda prevista frente a capacidad"| RULE
    PRED -->|"estimación, horizonte y versión"| OUT
    RULE -->|"alerta por unidad con motivo"| OUT
    OCC -->|"indicadores y hora del último corte"| DASH
    OUT -->|"previsiones y alertas con estado"| DASH
    OUT -->|"avisos priorizados"| PLAN
    PLAN -->|"acción y hora de resolución"| OUT

    subgraph C["5 · Operación del pipeline"]
        ORQ["Orquestación: lotes, previsión y reintentos"]
        MON["Monitorización: demora, calidad, frescura y errores"]
    end
    ORQ -.->|"planifica cargas"| BAT
    ORQ -.->|"ejecuta cada ventana"| PRED
    EVT -.->|"retraso de lectura"| MON
    QA -.->|"rechazos y fuentes atrasadas"| MON
    OUT -.->|"alertas y resultados observados"| MON
```

El camino **continuo** va de cambios hospitalarios a ocupación y avisos. El camino **batch** añade recursos planificados y contexto histórico a la previsión. Ambos confluyen en las reglas y en el panel. El registro de actuaciones permite medir qué avisos se atendieron, con qué rapidez y si coincidieron con una mejora.

## 7. Cómo demostrar el impacto

1. **Establecer una línea base.** Medir los tres KPI del apartado 1 antes de activar avisos, con las mismas definiciones, ventanas, criterios de calidad y segmentación por hospital y turno.
2. **Probar primero sin avisar.** Guardar previsiones y alertas en modo de observación. Contrastar las previsiones con las llegadas reales y medir avisos útiles, falsos avisos y margen de anticipación. Ajustar los umbrales con responsables de planificación.
3. **Activar por fases.** Pilotar en un centro o unidades acordadas y comparar su cambio con centros o unidades semejantes que aún no lo usan, considerando demanda, festivos y cambios de plantilla. Si hay cambios simultáneos o grupos poco comparables, informar de esa limitación y no atribuir toda la diferencia al sistema.
4. **Rastrear cada resultado.** La espera sale de los eventos de urgencias; la saturación, de las series de camas; las horas extra, de RR. HH. El registro relaciona el aviso con la actuación. Mantener como indicadores de vigilancia las salidas sin atención y la cobertura de datos para no confundir menos registros con una mejora real.

---

**Alcance de la entrega:** diseño conceptual del caso, no despliegue. Los horizontes y umbrales son decisiones iniciales a acordar con planificación; no se aportan métricas de producción ni datos reales. El PDF original se conserva sin cambios.

**Comprobaciones de esta entrega:** siete apartados cubiertos; sintaxis Mermaid validada; los 23 componentes y 31 flujos etiquetados son coherentes y las siete fuentes llegan al panel y a la decisión operativa. No se han ejecutado pruebas de un sistema hospitalario real.
