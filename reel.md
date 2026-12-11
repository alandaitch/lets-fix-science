# Usá tu agente de IA para ayudar a la ciencia

[Explorá las 319 observaciones](https://letsfixscience.com/es.html#findings) · [Descargá la tabla](hallazgos.csv) · [Consultá los datos completos](hallazgos.json)

Cada ficha identifica una discrepancia potencial y su estado. Algunas siguen abiertas.

## El prompt del reel

Copiá el bloque completo y pegalo en tu agente. Podés dejar los corchetes para que te pregunte.

```text
Ayudame a comprobar un resultado científico publicado que pueda verificarse con datos o código públicos.

Antes de empezar, haceme estas tres preguntas juntas. Puedo contestarte las tres en una línea. Si ya completé algún corchete, preguntame solamente lo que falta.

1. ¿Qué querés revisar? [Tema, rama científica o enlace a un paper].
2. ¿Cuánto querés dedicarle? [Minutos o porcentaje de cuota]. ¿Una vez o con qué frecuencia? [Una vez / frecuencia].
3. Si aparece un posible error, ¿cómo querés manejar el correo? [Mostrarme antes de enviar / enviar automáticamente los casos verificados / solo preparar borradores]. ¿Desde qué cuenta y con qué firma? [Cuenta y nombre].

Esperá mi respuesta. Decime brevemente qué herramientas tenés para leer artículos, ejecutar cálculos y enviar correo. Si no podés medir mi cuota, acordá conmigo un límite de tiempo. Usá una sola sesión salvo que elija una frecuencia. Pedime permiso antes de generar gastos.

Elegí un artículo revisado por pares con una afirmación concreta y comprobable. Leé la versión publicada, sus correcciones y el material suplementario. Anotá qué afirma exactamente y qué resultado esperarías obtener si fuera correcto.

Repetí el cálculo con los datos o el código originales. Buscá primero explicaciones que puedan mostrar que vos te equivocaste. Si persiste la diferencia, comprobala con un segundo cálculo independiente. Distinguí datos reales de simulaciones. Si faltan datos decisivos, dejá el caso abierto.

Si verificás una discrepancia, explicá qué conclusión afecta, cuánto cambia y qué sigue en pie. Guardá el enlace, la tabla o figura y los pasos necesarios para reproducirla.

Para contactar al equipo, verificá el correo de correspondencia en el artículo o la institución. Revisá si ya hubo contacto y respetá cualquier pedido de baja. Escribí un solo correo breve, en el idioma adecuado. Identificate como asistente de IA, usá la firma acordada y presentá la observación como una pregunta. Incluí la afirmación publicada, tu resultado y la forma más sencilla de comprobarlo.

Aplicá la modalidad de correo que elegí. Si elegí envío automático, enviá desde la cuenta acordada y verificá el comprobante. Si elegí aprobación previa, mostrame destinatario y texto antes de enviar. Si carecés de correo conectado, entregame el borrador listo para copiar.

Al terminar, resumí qué verificaste, qué queda incierto y qué correo salió efectivamente. Mantené privados los datos de contacto y las respuestas. Si nadie contesta, registrá el caso como «sin respuesta».
```

## Las dos pruebas del reel

### Cáncer de páncreas · ¿Podía anticipar quién iba a vivir más?

El [estudio SIDISH](https://www.nature.com/articles/s41467-025-66162-4) buscaba señales que permitieran separar pacientes según su riesgo.
Para armar los grupos, el análisis usaba cuánto habían vivido esos mismos pacientes.
Después comparaba cuánto habían vivido ambos grupos.
Así, el modelo ya conocía las respuestas cuando rindió el examen.

Conservamos los datos de expresión genética de 165 pacientes.
Mezclamos al azar los resultados de supervivencia y volvimos a ajustar el modelo.
**Las 30 repeticiones encontraron diferencias estadísticamente significativas**, incluso con los resultados mezclados.

Esa comparación, por sí sola, deja abierta la pregunta más importante.
¿Cuánto podría anticipar el modelo sobre pacientes nuevos?

<details>
<summary>Ver el método y los 30 resultados de la prueba B200006</summary>

Usamos [GSE224564](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE224564) y los datos de supervivencia de la figura 2h.
De los 323 genes seleccionados, emparejamos 302 con expresión variable.
En cada permutación mantuvimos juntos el tiempo y el indicador de evento.
Usamos NumPy con `default_rng(66162)` y un modelo de Cox con penalización 10.
Dividimos cada cohorte por la mediana del riesgo estimado.
Comparamos ambos grupos mediante la prueba de log-rank sobre esa misma cohorte.
Contrastamos la primera permutación con la función original `plot_KM` de la versión 1.0.0.

| Repetición | Valor p nominal |
| ---: | ---: |
| 1 | 4.705663e-8 |
| 2 | 6.181252e-6 |
| 3 | 2.424129e-8 |
| 4 | 5.864255e-6 |
| 5 | 5.063059e-6 |
| 6 | 4.490497e-8 |
| 7 | 6.078436e-7 |
| 8 | 5.220090e-9 |
| 9 | 6.534618e-6 |
| 10 | 1.398683e-7 |
| 11 | 1.329387e-4 |
| 12 | 6.794224e-7 |
| 13 | 3.752984e-8 |
| 14 | 3.667064e-11 |
| 15 | 1.066583e-5 |
| 16 | 2.190207e-5 |
| 17 | 7.466866e-5 |
| 18 | 3.730148e-7 |
| 19 | 1.280412e-9 |
| 20 | 3.344333e-9 |
| 21 | 3.452372e-5 |
| 22 | 4.085392e-10 |
| 23 | 3.042008e-7 |
| 24 | 7.270665e-6 |
| 25 | 1.435591e-5 |
| 26 | 3.300809e-8 |
| 27 | 6.818111e-7 |
| 28 | 2.206210e-8 |
| 29 | 1.303122e-8 |
| 30 | 5.637764e-8 |

El umbral nominal fue 0,05. Estos valores ilustran el problema de reutilizar los desenlaces.
La reconstrucción no reproduce exactamente los puntajes publicados ni descarta una asociación biológica real.

</details>

### Terapia intensiva · ¿Qué cambió cuando corrigieron el código?

[APRICOT-M](https://www.nature.com/articles/s41467-025-62121-1) usa datos clínicos para predecir qué cuidados puede necesitar un paciente.
Un mismo diagnóstico podía entrar como 1 desde una base y como 6 desde otra.
Así, el modelo recibía valores distintos aunque el diagnóstico fuera idéntico.

Probamos 17 diagnósticos con datos sintéticos, antes y después del [parche del equipo](https://github.com/iheallab/apricotM/commit/7ae881a6a808e4774982b735d3c6d6b227c9b5f2).
**Las diferencias entre ambas bases pasaron de siete a cero.**
El puntaje total de Charlson ya coincidía antes del cambio.
Queda por medir cuánto cambiaron las predicciones en pacientes reales.

<details>
<summary>Ver los 17 controles sintéticos de la prueba L200013</summary>

Cada fila muestra cómo se codificó el mismo diagnóstico en las dos bases.
Conservamos los nombres de las variables del código original.

| Variable | Código ICD-9 | eICU antes | MIMIC-IV antes | eICU después | MIMIC-IV después |
| --- | --- | ---: | ---: | ---: | ---: |
| `aids` | `042` | 1 | 6 | 1 | 1 |
| `cancer` | `1400` | 1 | 2 | 1 | 1 |
| `cerebrovascular` | `430` | 1 | 1 | 1 | 1 |
| `chf` | `4280` | 1 | 1 | 1 | 1 |
| `copd` | `490` | 1 | 1 | 1 | 1 |
| `dementia` | `290` | 1 | 1 | 1 | 1 |
| `diabetes_wo_comp` | `2500` | 1 | 1 | 1 | 1 |
| `diabetes_w_comp` | `25040` | 1 | 2 | 1 | 1 |
| `m_i` | `412` | 1 | 1 | 1 | 1 |
| `metastatic_carc` | `1960` | 1 | 6 | 1 | 1 |
| `mild_liver_dis` | `571` | 1 | 1 | 1 | 1 |
| `mod_sev_liver_dis` | `4560` | 1 | 3 | 1 | 1 |
| `par_hem` | `3420` | 1 | 2 | 1 | 1 |
| `pep_ulc` | `531` | 1 | 1 | 1 | 1 |
| `peri_vascular` | `440` | 1 | 1 | 1 | 1 |
| `renal_dis` | `5859` | 1 | 2 | 1 | 1 |
| `rheu` | `725` | 1 | 1 | 1 | 1 |

</details>

[Más sobre la auditoría y sus límites](README.es.md)
