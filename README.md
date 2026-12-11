# iusMetis

**Legal AI Hackathon by Lawgic · 11 de diciembre de 2026 · Armetis Legal**

Tu despacho arma la estructura legal de tu empresa. Después, la plataforma vigila tus documentos, prepara lo que sigue con los formatos del despacho y te avisa cuándo ya te toca tu propio abogado.

Nombre de trabajo durante el hackatón: Área Legal. Así aparece todavía en el código y en las pantallas.

## El problema

Una pyme no puede pagar un despacho todos los meses, para siempre. Cuando termina la iguala, nadie vigila sus papeles: las asambleas no se celebran, los contratos se renuevan solos, las marcas caducan y la ley cambia sin que nadie revise lo que ya firmó. Y cuando necesita otro contrato, el abogado vuelve a pedirle lo que ya le había entregado.

## La solución

- **Sube sus documentos y no captura nada.** Del acta constitutiva salen las asambleas que deben constar, año por año. Del poder, hasta cuánto puede firmar cada quien. Del título de marca, sus plazos.
- **Cruza un documento con otro y con la ley vigente.** Un contrato firmado por encima del poder. Una jornada de 48 horas frente a la reforma de 2026.
- **Prepara lo que sigue.** Documentos con los formatos del despacho, validados por código y enviados a revisión del abogado.
- **Mide cuándo ya toca abogado propio** y entrega el área funcionando.

## Cómo se construyó

En un día, con dos agentes de IA y un abogado.

- **Claude** escribió la estructura y el contenido jurídico: modelo de datos, 93 requisitos con fundamento cotejado contra los textos vigentes, reglas de vencimientos y de alertas, situaciones, paquetes de reglas para redactar y el conector para agentes. Está en `despacho/`.
- **Codex** programó la plataforma sobre esas reglas: portal, motores y pruebas. Está en `app/`.
- **Regla de oro:** la IA lee y redacta; el código decide, calcula y valida. Ningún plazo, riesgo ni validación se le pregunta a un modelo.

## Tecnología

React y Vinext sobre Cloudflare Workers, con D1 y R2. Puente en Python para el conector. Reglas en JSON con versión. Conector MCP para que el agente del cliente (Claude, ChatGPT u otro) trabaje bajo las reglas del despacho.

## Datos

Todo es ficticio: las empresas, las personas y sus documentos. No hay datos de clientes.

---

## Probar con los PDF ficticios

Abre `/?demo=1`, da de alta el perfil como persona moral con los documentos de ejemplo y elige un área: el tablero abre con Tlacuache Sónico, una empresa ficticia. En Decisiones se compara el precio del contrato con el poder y se simula una renegociación. El Word contiene la comparación, el texto de trabajo y las fuentes. Una consulta de prueba llega a la vista del despacho y su respuesta aparece en el caso.

En `/?demo=1#buzon`, carga los seis PDF, registra las lecturas de ejemplo y confírmalas. El radar, los riesgos, el calendario y el cronograma se calculan con esos registros. El expediente de demostración es independiente del de cada cliente.

## Ejecutar en local

Se necesitan Node 22.13 o posterior, pnpm 11.25.0 y Python 3.9 o posterior.

```sh
pnpm install --frozen-lockfile
python3 app/server.py
```

El archivo `.openai/hosting.json` trae un identificador de relleno: solo se usa al desplegar.

Abre http://127.0.0.1:8000. El comando inicia el portal en el puerto 5173 cuando hace falta, prepara las tablas locales y sirve las herramientas del conector en loopback. La identidad local de prueba solo funciona en desarrollo. En el Site publicado la autenticación la proporciona Sites.

El cliente MCP original del despacho puede ejecutar `python3 despacho/conector-ia/servidor.py --probar`. Después de procesar los PDF de ejemplo en el portal local, `python3 despacho/estructura/verificar-demo.py --borradores` ejecuta sus 45 comprobaciones en la API local. El cuestionario se responde desde el portal.

## Verificar el código

```sh
pnpm exec tsc --noEmit
node --test tests/domain.test.mjs tests/area-legal.test.mjs
node tests/integration.mjs
node tests/intake.integration.mjs
pnpm build
```

Las dos integraciones HTTP se ejecutan en serie con el servidor local en marcha. Crean empresas ficticias y restauran la identidad de prueba al terminar.

## Persistencia y código

La aplicación usa React y Vinext sobre Cloudflare Workers. D1 guarda registros y R2 almacena los PDF y su texto. Las migraciones SQL son incrementales. El despliegue privado y las bases locales usan datos independientes. Los catálogos, cálculos y pantallas están en `app/legal/`.
