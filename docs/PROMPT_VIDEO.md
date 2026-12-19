# Prompt JSON para replicar el video de Karin Triage

Prompt de alto nivel para reproducir el video demo del proyecto (2:32). Resume
la estructura, el estilo visual, la narración y el sonido documentados en
[`GUION_VIDEO.md`](GUION_VIDEO.md), [`video/narracion.json`](video/narracion.json)
y [`video/montaje/escenas.html`](video/montaje/escenas.html). Es una guía a
grandes rasgos: los tiempos exactos, las marcas de efectos y el montaje fino
viven en esos archivos.

```json
{
  "proyecto": "Karin Triage",
  "objetivo": "Video demo de un pre-clasificador de denuncias de Ley Karin (Ley 21.643) para funcionarios de la Dirección del Trabajo. Mensaje central: el agente propone; una persona decide.",
  "estructura_pauta": ["problema", "demo en vivo", "cómo lo construyeron", "cierre"],
  "formato": {
    "duracion_objetivo": "2:32 (máximo 3:00)",
    "resolucion": "1920x1080",
    "fps": 30,
    "idioma": "español de Chile",
    "salida": "MP4 H.264 + versión liviana"
  },
  "estilo_visual": {
    "tono": "institucional, sobrio, tecnológico; motion graphics limpios con tipografía grande y cifras protagonistas",
    "paleta": {
      "noche": "#070b1c",
      "navy": "#25306b",
      "cobalt": "#193a97",
      "azul": "#005dff",
      "azul_claro": "#4d8dff",
      "rojo_enfasis": "#ff1d3d",
      "niebla": "#edf0f5",
      "blanco": "#ffffff"
    },
    "tipografia": {
      "texto": "Inter",
      "codigo_y_datos": "JetBrains Mono"
    },
    "recursos": [
      "fondos oscuros (noche/navy) para escenas narrativas",
      "contadores animados para cifras",
      "rojo solo para énfasis crítico (plazos, 'NO es neutro', metas)",
      "tomas reales de la app publicada, con zoom y resaltado sobre el elemento que narra la voz",
      "logo institucional en el cierre"
    ],
    "construccion": "escenas en HTML/CSS animado, renderizadas a cuadros con Playwright y ensambladas con las tomas de pantalla"
  },
  "escenas": [
    {
      "id": "1",
      "bloque": "problema",
      "duracion_s": 20.8,
      "visual": "Contador que sube a 92.643 ingresos en 23 meses; luego 4.300 al mes; reloj con plazos de 2 días hábiles (resguardo) y 30 días (investigación).",
      "narracion": "En veintitrés meses de Ley Karin, la Dirección del Trabajo recibió… noventa y dos mil seiscientos cuarenta y tres ingresos. Más de cuatro mil trescientos… al mes. Y cada uno se clasifica a mano, contra el reloj: dos días hábiles para pedir medidas de resguardo. Treinta… para investigar."
    },
    {
      "id": "1b",
      "bloque": "problema",
      "duracion_s": 9.7,
      "visual": "Frase de impacto 'El atraso NO es neutro' con 'NO' en rojo; coincide con el primer drop de la música.",
      "narracion": "Si la Inspección no se pronuncia a tiempo sobre un informe interno, valen las conclusiones del empleador. El atraso no es neutro."
    },
    {
      "id": "2",
      "bloque": "transicion",
      "duracion_s": 6.9,
      "visual": "Presentación del nombre 'Karin Triage' y el lema 'El agente propone. Una persona decide.'",
      "narracion": "Presentamos… Karin Triage. El agente propone. Una persona decide."
    },
    {
      "id": "3",
      "bloque": "demo_en_vivo",
      "duracion_s": 24.4,
      "visual": "Toma real: ingreso de una denuncia ficticia nueva; propuesta 'Procede investigación por acoso laboral', urgencia de resguardo y 3/3 citas verificadas resaltadas.",
      "narracion": "Llega una denuncia que el sistema nunca ha visto. Karin Triage seudonimiza el relato, aplica las reglas de la ley y le pide a Claude una propuesta. En segundos: procede investigar, por acoso laboral. Cada afirmación se apoya en una cita literal, verificada carácter por carácter contra el texto. Y como hubo contacto físico y una amenaza, el caso sube a urgencia de resguardo."
    },
    {
      "id": "4",
      "bloque": "demo_en_vivo",
      "duracion_s": 23.9,
      "visual": "Toma real del caso sintético SINT-0002 (acoso sexual con petición de mediación); se destacan la propuesta de investigar y la regla dura registrada en reglas_aplicadas.",
      "narracion": "Ahora, el caso difícil: acoso sexual, y la persona pide conversar y llegar a un acuerdo. Pero la ley es clara: el acoso sexual no va a mediación. El agente propone investigar. Y si se equivocara, una regla escrita en código corrige la decisión y deja constancia. Lo que no se puede equivocar, no se le pregunta al modelo."
    },
    {
      "id": "5",
      "bloque": "demo_en_vivo",
      "duracion_s": 19.1,
      "visual": "Toma real: clic en 'Confirmar propuesta' y aviso 'pasó a Revisados'; luego SINT-0004 (funcionario municipal) resuelto sin IA, costo cero.",
      "narracion": "La última palabra es siempre humana: confirmar, corregir o descartar. Un descarte exige motivo, cita y la firma de un supervisor. Y lo que la ley resuelve sola, como la denuncia de un funcionario municipal, ni siquiera llega al modelo. Costo… cero."
    },
    {
      "id": "6",
      "bloque": "como_lo_construimos",
      "duracion_s": 27.7,
      "visual": "Diagrama de tres capas apiladas en orden (13 reglas duras en código → seudonimización → 2 llamadas a Claude con salida validada); gráfico v2 → v3: citas verificadas 86 % → 100 %, costo −25 %.",
      "narracion": "¿Cómo lo construimos? Tres capas, en este orden. Trece reglas duras en código, cada una con su prueba. Seudonimización antes de cualquier llamada. Y dos llamadas a Claude, con salida validada y la ley citada al pie de la letra. Medimos cada versión del prompt: de la versión dos a la tres, las citas verificadas pasaron de ochenta y seis… a cien por ciento, y el costo bajó un veinticinco por ciento."
    },
    {
      "id": "6b",
      "bloque": "como_lo_construimos",
      "duracion_s": 8.9,
      "visual": "Dos tarjetas con un '0' grande en rojo: 'casos de acoso sexual a mediación' y 'falsos descartes'.",
      "narracion": "Y dos metas que no se negocian: cero casos de acoso sexual a mediación. Cero falsos descartes."
    },
    {
      "id": "7",
      "bloque": "cierre",
      "duracion_s": 10.4,
      "visual": "Logo, nombre del producto y lema final sobre fondo noche.",
      "narracion": "Karin Triage. Ningún caso se resuelve solo. El agente propone… una persona decide."
    }
  ],
  "voz": {
    "proveedor": "ElevenLabs",
    "voz": "Catalina - Español Chileno",
    "modelo": "eleven_v4",
    "direccion": "etiquetas entre corchetes que no se pronuncian ([confident], [emphatic], [serious], [excited], [warm], [firm]); MAYÚSCULAS para énfasis; puntos suspensivos para pausas",
    "fuente_texto": "docs/video/narracion.json"
  },
  "sonido": {
    "musica": "pista electrónica generada con ElevenLabs Music; primer drop alineado a 'El atraso NO es neutro'; ducking bajo la voz",
    "efectos": "unos 115 SFX generados con ElevenLabs (whoosh, pop, impacto, ding, ticks, tecleo, clics), sincronizados con la aparición o salida de cada elemento; ducking bajo la voz",
    "mezcla": {
      "loudness_integrado": "-15 LUFS",
      "true_peak": "-1.3 dBTP",
      "recortes": "ninguno"
    }
  },
  "demo_en_vivo": {
    "origen": "app publicada, con una tanda nueva y un caso ingresado en el momento",
    "grabacion": "script Playwright (docs/video/grabar_demo.py) que nunca escribe contraseñas; la sesión la inicia una persona del equipo",
    "regla": "la propuesta que se muestra es la respuesta real del modelo; la narración no afirma correcciones que no ocurrieron"
  },
  "restricciones": [
    "solo datos sintéticos o ficticios; ningún dato personal real en pantalla",
    "cifras solo del informe DT con corte al 30 de junio de 2026 y de MEJORA_PROMPTS.md",
    "no afirmar ahorro de tiempo: se mide en el piloto",
    "ningún caso se presenta como resuelto por el sistema; siempre decide una persona",
    "sin claves ni tokens visibles en las tomas"
  ]
}
```
