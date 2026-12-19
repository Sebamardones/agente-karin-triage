# JSON prompt · Interfaz gráfica de Karin Triage

Prompt estructurado, a grandes rasgos, para que un modelo o un equipo de diseño
replique la interfaz web de la plataforma. Se derivó de las plantillas Jinja
(`backend/src/karin_triage/api/plantillas/`) y de la hoja de estilos
(`backend/src/karin_triage/api/estaticos/estilo.css`). Describe la apariencia y
el comportamiento visible, no la lógica del backend.

Uso: pega el bloque JSON completo como instrucción. Los textos de interfaz van en
español de Chile, con tuteo.

```json
{
  "proyecto": {
    "nombre": "Karin Triage",
    "descripcion": "Pre-clasificador de denuncias de Ley Karin (Ley 21.643) para inspectores y supervisores. La IA propone una pre-clasificación con citas literales; una persona revisa y decide.",
    "lema": "El agente propone, una persona decide.",
    "naturaleza": "Prototipo académico (UAI, Grupo 7). Opera solo con datos sintéticos. No es un servicio oficial.",
    "idioma_ui": "es-CL, tuteo, registro semiformal"
  },

  "stack_sugerido": {
    "render": "HTML renderizado en servidor (plantillas tipo Jinja)",
    "interactividad": "htmx para refrescos parciales cada 5 s + un JS pequeño para atajos, menú y animaciones",
    "css": "Un solo archivo CSS con variables en :root; sin frameworks",
    "tipografia": "Inter (Google Fonts) con pesos 500 (texto), 700 (énfasis) y 900 (títulos)",
    "iconos": "Sprite SVG propio de trazo (estilo línea, stroke 2–2,5)"
  },

  "sistema_visual": {
    "paleta": {
      "navy": "#25306b",
      "cobalt": "#193a97",
      "signal_blue": "#005dff",
      "emblem_blue": "#006bb9",
      "emblem_red": "#ff1d3d",
      "mist": "#edf0f5",
      "ice": "#cfe2ff",
      "pale_sky": "#c2f6ff",
      "powder": "#aad0eb",
      "periwinkle": "#a7b5e5",
      "blush": "#fdd1d5",
      "white": "#ffffff"
    },
    "tokens_de_uso": {
      "fondo_pagina": "mist",
      "fondo_superficie": "white",
      "texto": "navy",
      "texto_secundario": "cobalt",
      "acento_y_enlaces": "signal_blue",
      "tarjeta_suave": "ice",
      "separador": "periwinkle",
      "urgencia_fondo": "blush",
      "icono_de_alerta": "emblem_red"
    },
    "forma": {
      "radio_capsula": "999px (botones, chips, pestañas)",
      "radio_caja": "18px (paneles, tarjetas, bloques)",
      "radio_control": "12px (inputs, avisos)",
      "radio_chico": "8px",
      "sombras": "ninguna; la jerarquía se logra con color de fondo y bordes de 2px"
    },
    "espaciado": "Escala 4 · 8 · 12 · 16 · 24 · 32 · 48 px",
    "grilla": "Ancho máximo 96rem, margen lateral 24px; encabezado, contenido y pie comparten ese ancho",
    "tipografia_escala": {
      "base": "16px / 24px, peso 500",
      "antetitulo_y_carril": "13px, peso 900, MAYÚSCULAS, tracking 0.02em, color cobalt",
      "titulo_bandeja": "28px / 34px, peso 900",
      "veredicto": "30px / 36px, peso 900",
      "chip": "12px, peso 900, MAYÚSCULAS, tracking 0.04em",
      "relato": "17px / 28px"
    },
    "movimiento": {
      "curva_entrada": "cubic-bezier(0.2, 0, 0, 1)",
      "curva_salida": "cubic-bezier(0.4, 0, 1, 1)",
      "duraciones": "150–380 ms; entradas en cascada con retrasos de 30–90 ms",
      "reduccion": "Todo se anula con prefers-reduced-motion; sin JS se ve el estado final"
    },
    "accesibilidad": [
      "Contraste AA o superior (navy sobre white 12,25:1)",
      "Foco visible: contorno 3px signal_blue, offset 2px (blanco sobre fondos oscuros)",
      "Enlace 'Saltar al contenido'",
      "Objetivos táctiles de 44px mínimo",
      "Regiones aria-live para avisos y estado de carga",
      "Textos alternativos descriptivos en todas las ilustraciones"
    ]
  },

  "componentes_globales": {
    "franja_prototipo": "Banda superior delgada en mist, texto 14px peso 700 centrado: 'Prototipo académico UAI · no es un servicio de la Dirección del Trabajo · Datos sintéticos'.",
    "encabezado": {
      "fondo": "degradado lineal hacia arriba-derecha de navy a cobalt; texto blanco",
      "izquierda": "Logo institucional (placeholder) + 'Karin Triage' en peso 900 + bajada 'El agente propone, una persona decide' (se oculta bajo 90rem)",
      "menu": ["Bandeja", "Ingreso de caso (solo inspector)", "Cómo usar", "Proyecto ▾ (Ficha de negocio, Arquitectura, Código fuente)", "Normativa ▾ (Ley 21.643, Informe DT)"],
      "derecha": "Nombre de la persona · Rol, y enlace 'Salir'",
      "movil": "Botón 'Menú' con icono hamburguesa que despliega el nav"
    },
    "pie": {
      "fondo": "navy",
      "estructura": "Grilla de 4 columnas: marca (logo + nombre + 'Pre-clasificación asistida de denuncias · Ley 21.643' + lema en pale_sky) · Plataforma · Proyecto · Normativa",
      "titulos_de_columna": "12px, peso 900, mayúsculas, color periwinkle",
      "franja_legal": "Línea superior translúcida y texto centrado de 13px con el aviso académico"
    },
    "boton_primario": "Cápsula, fondo signal_blue, texto blanco peso 700, alto mínimo 44px, padding 8×22px, icono a la izquierda; hover cobalt",
    "boton_secundario": "Cápsula, fondo blanco, borde y texto signal_blue; hover fondo ice y texto navy",
    "boton_chico": "Alto 36px, texto 14px",
    "inputs": "Borde 2px periwinkle, radio 12px, fondo blanco, label en peso 700 encima del control",
    "opciones_radio": "Grupo de opciones tipo 'pastilla' seleccionable",
    "chips": {
      "base": "Cápsula pequeña, mayúsculas, peso 900, fondo mist, icono opcional",
      "variantes": {
        "urgente": "blush",
        "investigar": "ice",
        "mediacion": "pale_sky",
        "reconducir": "powder",
        "verificada": "pale_sky",
        "neutro": "mist"
      }
    },
    "avisos": "Cajas de radio 12px; las de urgencia, corrección por regla y alerta RD-10 van en blush con icono emblem_red",
    "toasts": "Contenedor de avisos con role=status"
  },

  "pantallas": [
    {
      "id": "landing_login",
      "ruta": "/entrar",
      "proposito": "Presentar el sistema con tono humano e ingresar con usuario y contraseña.",
      "secciones": [
        {
          "nombre": "Hero",
          "layout": "Grilla de 3 zonas: texto | ilustración recortada | tarjeta de ingreso",
          "contenido": {
            "antetitulo": "Pre-clasificación asistida · Ley Karin (Ley 21.643)",
            "titular": "Detrás de cada denuncia hay una persona. (la palabra 'persona' lleva un trazo SVG dibujado a mano debajo, que se anima)",
            "bajada": "Explica que la IA propone con citas literales y tú decides.",
            "ilustracion": "Dos mujeres en ropa de oficina que se abrazan (figura recortada con máscara PNG, mancha de color detrás, leve parallax y flotación)",
            "tarjeta_ingreso": "Título 'Ingresa al sistema', campos Usuario y Contraseña, botón 'Entrar', microcopy con candado"
          },
          "cifras": "Tres cifras grandes con contador animado (92.643 ingresos en 23 meses · 4.305 al mes · 35 % clasificados como Ley Karin) y una línea de fuente"
        },
        {
          "nombre": "Tolerancia cero",
          "layout": "Ilustración izquierda | texto | ilustración derecha (dos trabajadores con polera roja y mano en alto)",
          "contenido": "Titular 'Tolerancia cero no es un eslogan: es un plazo.' ('cero' subrayado en rojo). Tres tarjetas de plazo: 2 días hábiles, 30 días, 30 días, cada una con cifra grande y artículo del Código del Trabajo. Remate: 'El atraso administrativo no es neutro.'"
        },
        {
          "nombre": "Cómo funciona",
          "contenido": "Titular 'El agente propone. Una persona decide.' Cuatro pasos numerados con icono (Ingresa la denuncia → Se protege la identidad → Reglas y propuesta → Una persona decide) y tres garantías (Citas literales o nada · La urgencia solo sube · Nadie se descarta por falta de prueba)."
        },
        {
          "nombre": "Acompañamiento",
          "layout": "Ilustración de dos funcionarios con chaqueta azul | texto",
          "contenido": "Titular 'Tú decides. El agente te ayuda a llegar antes.' y botón 'Volver al ingreso' que hace scroll a la tarjeta de login."
        }
      ],
      "animaciones": "Letras y palabras del titular entran escalonadas; bloques con data-revelar aparecen al hacer scroll; contadores numéricos; parallax suave en figuras"
    },
    {
      "id": "bandeja",
      "ruta": "/",
      "proposito": "Puesto de trabajo maestro-detalle: cola de casos a la izquierda y caso abierto a la derecha.",
      "layout": "Grilla de 2 columnas: cola de 20–26rem (sticky, scroll propio, fondo blanco, radio 18px) + panel flexible (fondo blanco, padding 32px). Bajo 64rem pasa a una columna y el panel muestra 'Volver a la cola'.",
      "columna_cola": {
        "encabezado": "Antetítulo 'Bandeja de revisión humana' + H1 'Casos por revisar' (inspector) o 'Validación de supervisor' (supervisor)",
        "acciones_inspector": "Botón secundario 'Ingreso de caso' + desplegable 'Más acciones' (Crear tanda nueva, Cargar casos de referencia)",
        "resumen": "Cifra protagonista 'N pendientes de revisión' + lista con iconos: revisiones hoy · propuestas confirmadas sin cambios (X de Y) · resueltos por reglas sin IA · total guardados",
        "pestanas": "Cápsulas con icono y contador: Por revisar · Esperando validación · Revisados · Cerrados · Anteriores (solo si hay). La activa va en navy con texto blanco.",
        "barra_carga": "Cuando hay una carga en curso: texto de progreso + barra determinada o indeterminada",
        "carriles": "Primero 'URGENCIA DE RESGUARDO · n' con icono rojo, luego 'RESTO DE LA BANDEJA · n'",
        "tarjeta_caso": {
          "estilo": "Bloque blanco, borde 2px ice, radio 18px; urgente con borde blush; seleccionada con borde signal_blue y fondo mist",
          "contenido": "Fila 1: folio en peso 900 | reloj + tiempo relativo. Fila 2: chips (Resguardo, decisión propuesta coloreada, 'Sin IA · RD-xx', etiqueta 'Nuevo'). Fila 3: tipo de conducta. Fila 4: extracto entre comillas angulares «…». Fila 5: estado de revisión.",
          "salida": "Al decidir, la tarjeta se desliza a la izquierda y colapsa"
        },
        "vacio": "Mensaje 'No hay casos en esta bandeja' con nota contextual según la pestaña",
        "pie_de_cola": "Nota 'Se actualiza sola cada 5 segundos · Atajos de teclado'"
      },
      "panel_vacio": "Antetítulo con la bandeja, H2 'Elige un caso de la cola' o 'Bandeja al día', y ayuda con teclas j / k / ?",
      "dialogos": [
        "Guía 'Cómo usar' con 3 pasos ilustrados por icono, distinta para inspector y supervisor, botón 'Comenzar'",
        "Atajos de teclado: j/k navegar, c confirmar, e corregir, d descartar, ? ayuda"
      ]
    },
    {
      "id": "detalle_caso",
      "ruta": "/casos/{id} (se carga dentro del panel)",
      "proposito": "Mostrar la propuesta del agente con su fundamento y registrar la decisión humana.",
      "bloques_en_orden": [
        "Si hay urgencia: cinta gráfica de contingencia a todo el ancho arriba",
        "Antetítulo: folio · ingresó hace X",
        "Línea de datos del ingreso con iconos: tipo de ingreso · fecha · empleador (seudonimizado) · sector",
        "Veredicto H2 grande: rótulo pequeño 'El agente propone' con icono IA, decisión (p. ej. 'Investigar') + 'por acoso laboral' en cobalt. Sin propuesta: 'Requiere revisión manual'.",
        "Fila de chips: Urgencia de resguardo · Confianza 0,82 · Citas del relato verificadas: 3 de 3 · Vulneración de DDFF · Motivo de descarte",
        "Aviso de urgencia en blush, si aplica",
        "Aviso 'Una regla dura corrigió al modelo' (blush, icono escudo), si aplica",
        {
          "panel_columnas": "Grilla 3fr | 2fr",
          "izquierda": "H3 'Relato seudonimizado' + caja mist con el texto (17px/28px). Las citas se resaltan con <mark> fondo ice, subrayado interior signal_blue y número en superíndice; al pasar sobre una cita de la lista se activa en periwinkle. Debajo, lista numerada 'Citas' (del relato y normativas), las no verificadas marcadas.",
          "derecha": "H3 'Recorrido del caso': línea de tiempo vertical con puntos (azul ok, rojo aviso, navy detenido, hueco pendiente, latido si está activo) y detalle de cada etapa. Luego 'Reglas duras aplicadas' como etiquetas RD-xx y un <details> abierto 'Por qué lo propone' con la justificación y supuestos."
        },
        {
          "seccion_decision": "Caja mist, H3 'Tu decisión' (o 'Tu validación' para supervisor)",
          "estado": "Estado actual + historial de revisiones por nivel (se refresca cada 5 s)",
          "inspector": "Botones: 'Confirmar propuesta' (primario) · 'Corregir' · 'Descartar'. Cada uno abre un formulario blanco que aparece con animación.",
          "form_corregir": "Opciones de decisión en pastillas + comentario + 'Registrar corrección'. Si la conducta es acoso sexual, alerta RD-10 en blush.",
          "form_descartar": "Nota de que lo valida un supervisor distinto; motivo del catálogo en pastillas; textarea 'Cita literal que respalda el descarte' con botón 'Usar el texto seleccionado' (toma la selección del relato); comentario obligatorio; botón 'Enviar a supervisor'.",
          "supervisor": "Comparación en dos tarjetas blancas lado a lado: 'El agente propuso' vs '<inspector> decidió' (con comentario y cita). Comentario de validación + 'Validar decisión' · 'Decidir distinto' · 'Descartar'."
        }
      ],
      "animaciones": "Los hijos del panel entran en cascada (subir 360 ms, retrasos de 30 ms); chips y pasos del recorrido también escalonados"
    },
    {
      "id": "ingreso_caso",
      "ruta": "/ingresos/nuevo",
      "proposito": "Registrar una denuncia sintética.",
      "layout": "Columna única de máx. 52rem sobre fondo de página",
      "contenido": [
        "Botón 'Volver a la bandeja', antetítulo 'Recepción de denuncias · Ley 21.643', H1 'Ingreso de caso' y bajada explicativa",
        "Bloque mist 'Datos del ingreso': folio deshabilitado ('Se asigna al registrar'), fecha, tipo de ingreso en pastillas",
        "Bloque mist 'Empleador denunciado': razón social, sector en pastillas, nota sobre derivación del sector público",
        "Bloque mist 'Relato de los hechos': textarea de 10 filas con contador '0 de 6000 caracteres' y botón 'Usar un relato de ejemplo'",
        "Casilla obligatoria: declaración de que no hay datos de personas reales",
        "Botón primario 'Registrar ingreso' + barra de progreso indeterminada al enviar"
      ]
    },
    {
      "id": "seguimiento",
      "ruta": "/ingresos/{folio}",
      "proposito": "Mostrar el avance del procesamiento hasta que la propuesta esté lista.",
      "contenido": "Antetítulo con folio, H1 'Procesando el ingreso', bajada, el mismo componente de recorrido vertical con la etapa activa latiendo, y botón 'Volver a la bandeja'. Se redirige solo al terminar."
    }
  ],

  "comportamiento": {
    "refresco": "La cola y el estado del caso se recargan cada 5 s solo si la pestaña está visible",
    "navegacion": "Abrir un caso reemplaza el panel sin recargar la página y actualiza la URL",
    "atajos": "j/k, c, e, d, ?",
    "roles": "Inspector ve ingreso de caso y acciones de primera revisión; supervisor ve la bandeja de validación y la comparación",
    "responsive": "Bajo 64rem: una columna, menú colapsado; bajo 40rem: tipografía y espacios compactos"
  },

  "principios_de_contenido": [
    "Siempre visible que la IA propone y una persona decide; ningún botón cierra un caso por sí solo",
    "Toda propuesta muestra sus citas literales y las reglas aplicadas",
    "La urgencia se comunica con blush + emblem_red, nunca solo con color: siempre con icono y texto",
    "Solo datos sintéticos en ejemplos y placeholders",
    "El logo institucional es un placeholder; la franja de prototipo académico es obligatoria"
  ],

  "entregable_esperado": "Plantillas HTML para las 5 pantallas, un estilo.css con los tokens indicados, un sprite de iconos SVG y un interaccion.js mínimo. Sin frameworks de UI."
}
```
