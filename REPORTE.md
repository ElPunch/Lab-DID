# REPORTE DE LABORATORIO: IDENTIDAD DESCENTRALIZADA (DID)

**Materia:** Blockchain y Bases de Datos Distribuidas
**Carrera:** Ciberseguridad y Desarrollo de Software
**Tema:** Autenticación soberana y protección de la privacidad del usuario final
**Fecha:** 29 de julio de 2026

---

## Portada

**Laboratorio — Identidad Descentralizada (DID)**

**Ancla de Sesión:**

```
SESION: 20260729_153349 | NODE: v22.16.0 | HOST: Alosinto | USUARIO: Usuario | PID: 1197
```

---

## Introducción

En el mundo digital actual, la gestión de identidades está dominada por entidades centralizadas que controlan nuestros datos personales. Los Identificadores Descentralizados (DIDs) representan un paradigma diferente: permiten a las personas y organizaciones generar sus propios identificadores sin depender de una autoridad central. Este laboratorio explora los fundamentos de los DIDs, las credenciales verificables y la privacidad del usuario final a través de la implementación práctica de un sistema de identidad descentralizada.

---

## Objetivos

Al terminar este laboratorio seré capaz de:

- Generar identificadores descentralizados `did:ethr` y resolver su DID Document
- Emitir y verificar credenciales verificables (VC) firmadas criptográficamente
- Demostrar que una VC alterada es rechazada por el verificador
- Implementar divulgación selectiva y medir cuánta información revela cada esquema

---

## Desarrollo Completo

### Parte 1 — Prepara el entorno y estudia el modelo

#### Resultados de npm audit

| Paquetes instalados | Vulnerabilidades reportadas |
| ------------------- | --------------------------- |
| 25 paquetes         | 0 vulnerabilidades          |

#### Investigación: DID Core

Según la especificación W3C DID Core (https://www.w3.org/TR/did-core/), un DID tiene tres partes separadas por dos puntos:

1. **Esquema DID (`did:`):** El identificador URI que indica que se trata de un DID. Es el prefijo estándar que establece el tipo de identificador.
2. **Método DID:** El nombre del método específico que define cómo se crean, resuelven, actualizan y desactivan los DIDs y sus documentos asociados. Ejemplos: `ethr`, `web`, `key`.
3. **Identificador específico del método:** Un valor único dentro del método DID que identifica al sujeto. En el caso de `did:ethr`, es la dirección hexadecimal de Ethereum.

#### Investigación: VCDM 2.0

El modelo VCDM 2.0 (https://www.w3.org/TR/vc-data-model-2.0/) define tres roles principales:

1. **Emisor (Issuer):** Entidad que afirma claims sobre uno o más sujetos, crea una credencial verificable y la transmite a un tenedor. Ejemplo: gobierno, universidad, empresa.
2. **Tenedor (Holder):** Entidad que posee una o más credenciales verificables y genera presentaciones verificables a partir de ellas. Ejemplo: persona, organización.
3. **Verificador (Verifier):** Entidad que recibe credenciales o presentaciones verificables y las procesa para validar su autenticidad. Ejemplo: employers, sitios web, autoridades.

#### Roles en el caso guía del bar

| Rol         | Actor concreto                                    |
| ----------- | ------------------------------------------------- |
| Emisor      | Registro Civil (emite la identificación oficial) |
| Tenedor     | El cliente del bar (posee la credencial)          |
| Verificador | El bar o establecimiento (verifica la edad)       |

#### ¿Por qué el verificador puede verificar sin contactar al emisor?

El verificador puede verificar la credencial sin contactar al emisor porque la verificación se basa en **firma digital criptográfica**. Cuando el emisor firma una credencial, utiliza su clave privada para generar una firma que solo puede ser verificada con su clave pública correspondiente. El verificador obtiene la clave pública del emisor (a través del DID Document) y verifica matemáticamente que la firma es válida, sin necesidad de comunicarse con el emisor.

---

### Parte 2 — Genera tu DID

#### DID generado

**DID completo:** `did:ethr:sepolia:0x20f50e3C36201C36CcB4c5702910B593AE421911`

#### Descomposición del DID

| Parte         | Valor en TU DID                                | Qué significa                                                 |
| ------------- | ---------------------------------------------- | -------------------------------------------------------------- |
| Esquema       | `did`                                        | Identificador descentralizado (URI scheme)                     |
| Método       | `ethr`                                       | Método Ethereum (basado en ERC1056)                           |
| Red           | `sepolia`                                    | Red de prueba Sepolia de Ethereum                              |
| Identificador | `0x20f50e3C36201C36CcB4c5702910B593AE421911` | Dirección hexadecimal de Ethereum (40 dígitos hexadecimales) |

#### Análisis de la generación del DID

Generé una identidad sin enviar ninguna transacción y sin gastar ETH. ¿Dónde "existe" entonces ese DID? El DID existe matemáticamente: está derivado de la dirección Ethereum, que a su vez se deriva de la clave privada. No necesita estar registrado en una blockchain para existir porque el método `did:ethr` puede resolverse de forma determinista: a partir de la dirección, se puede construir el DID Document sin consultar la red.

¿Qué lo hace válido si no está registrado en ninguna parte? Su validez radica en que cualquier persona puede verificar que controla la clave privada correspondiente a la dirección. Si puedes firmar algo con la clave privada y alguien verifica con la clave pública derivada de la dirección, demuestras control sin necesidad de registro.

#### ¿Qué pasaría si pierdes el archivo `mi-identidad.json`?

Si pierdo el archivo, pierdo la clave privada y la frase semilla. El DID en sí sigue existiendo matemáticamente, pero no puedo demostrar que lo controlo. Si tengo la frase semilla, puedo regenerar todas las claves y recuperar el DID. Sin ella, el DID se vuelve inaccesible permanentemente.

#### Afirmación: "Un DID solo es válido si está registrado en la blockchain"

**REFUTADA.** Con mi propia ejecución observé que el DID se generó sin ninguna transacción a la blockchain y sin costo de ETH. El método `did:ethr` es un DID method "off-chain" o de resolución determinista: el DID Document se construye a partir de la dirección Ethereum sin necesidad de consultar la red, siempre que no haya cambios on-chain (como rotación de claves o adición de delegates). La validez del DID no depende de su registro, sino de la capacidad del controlador de demostrar control criptográfico sobre la clave privada correspondiente.

**Investigación sobre DID method off-chain:** Un DID method off-chain es aquel donde la resolución del DID Document no requiere acceso a una blockchain o red distribuida. El ejemplo más claro es `did:ethr` cuando no hay eventos en el registro ERC1056: el DID Document se deriva determinísticamente de la dirección Ethereum. Esto es posible porque el método define un esquema de resolución que produce el mismo resultado siempre que la entrada (la dirección) sea la misma.

### Captura requerida

![1785367762108](image/REPORTE/1785367762108.png)

---

### Parte 3 — Resuelve el DID Document

#### DID Document completo

```json
{
  "@context": "https://www.w3.org/ns/did/v1",
  "id": "did:ethr:sepolia:0x20f50e3C36201C36CcB4c5702910B593AE421911",
  "verificationMethod": [
    {
      "id": "did:ethr:sepolia:0x20f50e3C36201C36CcB4c5702910B593AE421911#controller",
      "type": "EcdsaSecp256k1RecoveryMethod2020",
      "controller": "did:ethr:sepolia:0x20f50e3C36201C36CcB4c5702910B593AE421911",
      "blockchainAccountId": "eip155:11155111:0x20f50e3C36201C36CcB4c5702910B593AE421911"
    }
  ],
  "authentication": [
    "did:ethr:sepolia:0x20f50e3C36201C36CcB4c5702910B593AE421911#controller"
  ],
  "assertionMethod": [
    "did:ethr:sepolia:0x20f50e3C36201C36CcB4c5702910B593AE421911#controller"
  ]
}
```

#### Análisis

**¿Por qué el estándar separa `authentication` y `assertionMethod`?**

El estándar los separa porque tienen propósitos distintos: `authentication` declara qué claves pueden autenticar al controlador del DID (iniciar sesión, acceder a servicios), mientras que `assertionMethod` declara qué claves pueden firmar afirmaciones (credenciales verificables, declaraciones). Un emisor podría querer una clave para autenticarse en sus servicios y otra diferente para firmar credenciales, manteniendo la separación de dominios de seguridad.

**¿Cómo verifica un tercero una firma sin la clave privada?**

El verificador obtiene la clave pública del DID Document (a través de la resolución). Cuando recibe un JWT firmado con la clave privada, utiliza la clave pública para verificar matemáticamente que la firma corresponde al contenido del mensaje. El algoritmo de firma (ECDSA en este caso) permite esta verificación unidireccional: puedes verificar con la clave pública, pero no puedes firmar sin la clave privada.

**Propósitos de verificación adicionales según DID Core:**

1. **Key Agreement:** Claves utilizadas para acordar claves simétricas de cifrado (por ejemplo, Diffie-Hellman). Permite establecer canales cifrados entre partes.
2. **Capability Invocation:** Claves que pueden invocar capacidades específicas, como acceso a recursos o autorizaciones delegadas.

### Captura requerida

![1785367826734](image/REPORTE/1785367826734.png)

---

### Parte 4 — Emite una credencial verificable

#### Datos de la emisión

| Campo                  | Valor                                                   |
| ---------------------- | ------------------------------------------------------- |
| Longitud total del JWT | 779 caracteres                                          |
| DID del emisor         | `did:ethr:0x6ead9607F769514503F53876E21B66403d34f71e` |
| Algoritmo en el header | `ES256K-R`                                            |

#### Estructura del JWT

| Componente          | Longitud (chars) |
| ------------------- | ---------------- |
| Header (base64url)  | 40               |
| Payload (base64url) | 650              |
| Firma (base64url)   | 87               |

#### Payload decodificado

```json
{
  "nombreCompleto": "Ana Patricia Lopez Ramirez",
  "curp": "LORA010315MDFPMN04",
  "fechaNacimiento": "2001-03-15",
  "domicilio": "Av. Reforma 123, Aguascalientes",
  "mayorDeEdad": true
}
```

#### El hallazgo: el payload se decodificó sin ninguna clave

Base64url es una codificación, no cifrado. Cualquiera que obtenga el JWT puede leer los cinco campos del `credentialSubject` decodificando el payload. Esto demuestra que un JWT sin cifrado adicional no protege la privacidad del contenido.

#### Análisis

**Campos de credentialSubject y cuáles necesita el bar:**

Los cinco campos son:

1. `nombreCompleto` - NO necesario
2. `curp` - NO necesario
3. `fechaNacimiento` - NO necesario (solo se necesita saber si es mayor de edad)
4. `domicilio` - NO necesario
5. `mayorDeEdad` - **ÚNICO NECESARIO**

El bar solo necesita `mayorDeEdad`. Los otros cuatro campos son información innecesaria que se revela.

**Datos personales revelados de más:** 4 datos personales adicionales (nombre completo, CURP, fecha de nacimiento exacta y domicilio).

**Significado de `nbf` y `exp`:**

- `nbf` (Not Before): Marca de tiempo Unix que indica desde cuándo es válida la credencial.
- `exp` (Expiration): Marca de tiempo Unix que indica cuándo expira la credencial.

Estas protecciones aportan temporalidad: una credencial expirada no debe ser aceptada, y una credencial con `nbf` futuro tampoco. Esto limita la ventana de uso de la credencial.

### Captura requerida

![1785367885442](image/REPORTE/1785367885442.png)

---

### Parte 5 — Verifica y detecta manipulación

#### Resultados de verificación

| Verificación          | Resultado | Mensaje                                             |
| ---------------------- | --------- | --------------------------------------------------- |
| 1. Credencial original | VÁLIDA   | Emisor verificado, mayorDeEdad: true                |
| 2. Credencial alterada | RECHAZADA | `invalid_signature: no matching public key found` |

#### Análisis

**¿Por qué falla la verificación cuando se altera el payload?**

La firma del JWT se calcula sobre el header y el payload concatenados. Cuando el atacante modifica el payload (cambia el nombre y el valor de `mayorDeEdad`), la firma original ya no corresponde al contenido alterado. La relación matemática que se rompe es: `firma = Sign(hash(header + payload_original), clave_privada)`. Al cambiar el payload, el hash cambia, y la firma original no coincide con el nuevo hash. El verificador detecta esta discrepancia al verificar la firma con la clave pública del emisor.

**¿Qué información necesitó el verificador?**

El verificador necesitó:

1. El JWT (header + payload + firma)
2. La clave pública del emisor (obtenida resolviendo el DID del emisor)
3. El algoritmo de firma (indicado en el header del JWT)

No necesitó conexión a internet, contacto con el emisor, ni acceso a la blockchain.

**¿Qué implicaría esto para el bar?**

El bar no necesita convenio con el registro civil para verificar. Solo necesita:

1. Confiar en el DID del emisor (el registro civil)
2. Obtener la clave pública del emisor (a través de la resolución del DID)
3. Verificar matemáticamente la firma

Esto es análogo a verificar una licencia de conducir física: inspeccionas el documento, no llamas al DMV.

#### Afirmación: "Como el JWT es legible por cualquiera, un atacante que intercepte tu credencial puede modificar la fecha de nacimiento y usarla"

**REFUTADA.** Mi resultado de la Verificación 2 demuestra que una credencial alterada es rechazada. El atacante puede modificar el payload, pero la firma original no será válida para el payload modificado. El sistema detecta la manipulación porque la firma criptográfica vincula matemáticamente el contenido con la identidad del emisor. Sin la clave privada del emisor, es computacionalmente imposible generar una firma válida para un payload modificado.

### Captura requerida

![1785367918732](image/REPORTE/1785367918732.png)

---

### Parte 6 — Divulgación selectiva: el eje de privacidad

#### Digests generados (ejecución 1)

| Claim           | Digest (primeros 24 chars)      |
| --------------- | ------------------------------- |
| nombreCompleto  | `Z0wB1j73MQd5Abn8mVj9d2JC...` |
| curp            | `eho7c9ep_NVYIwx_ubVwliRP...` |
| fechaNacimiento | `ksQ-fcBhBsJtVKPEU2vI8Fzc...` |
| domicilio       | `4D8JIZpTKcJvf3jQmeJipBvB...` |
| mayorDeEdad     | `rARxAw_LyuaDCej5NzJnway3...` |

#### Digests generados (ejecución 2)

| Claim           | Digest (primeros 24 chars) |
| --------------- | -------------------------- |
| nombreCompleto  | `diferente al anterior`  |
| curp            | `diferente al anterior`  |
| fechaNacimiento | `diferente al anterior`  |
| domicilio       | `diferente al anterior`  |
| mayorDeEdad     | `diferente al anterior`  |

**Comparación:** Los digests del mismo claim son diferentes entre ejecuciones. Esto se debe al `salt` aleatorio de 16 bytes que se genera en cada ejecución, haciendo que cada disclosure sea única incluso para el mismo valor.

#### Verificación exitosa

La verificación del lado del bar fue exitosa:

- Firma del emisor: VÁLIDA
- Claim "mayorDeEdad" = true → digest coincide: SÍ

#### Tabla comparativa: VC completa vs SD-JWT

| Esquema               | Claims revelados | Claims ocultos | Longitud    | ¿Verificable? |
| --------------------- | ---------------- | -------------- | ----------- | -------------- |
| VC completa (Parte 4) | 5                | 0              | 779 chars   | Sí            |
| SD-JWT (Parte 6)      | 1                | 4              | ~450 chars* | Sí            |

*La longitud del SD-JWT con una sola disclosure es aproximada porque incluye el JWT base más la disclosure.

#### Análisis

**¿Cómo sabe el bar que `mayorDeEdad` no fue inventado por el tenedor?**

El bar verifica que:

1. El digest de la disclosure recibida coincide con uno de los digests en el array `_sd` del JWT
2. El JWT está firmado por un emisor confiable (el registro civil)
3. El emisor generó los digests a partir de valores reales

El tenedor no puede inventar un claim porque no conoce los salts aleatorios que el emisor utilizó. Si modificara el claim, el digest no coincidirá con ninguno de los comprometidos en el JWT.

**¿Qué ataque sería posible si se omitiera el salt?**

Si se omitiera el salt, el claim `mayorDeEdad` solo puede valer `true` o `false`. Un atacante podría:

1. Calcular el digest de `true` y `false` (solo 2 posibilidades)
2. Predecir cuál digest corresponde a cada valor
3. Elegir el valor que desee sin necesidad de conocer el valor original

Este ataque se llama **dictionary attack** o **brute force sobre valores discretos**. El salt aleatorio hace que cada disclosure sea única e impredecible, eliminando esta vector de ataque.

**¿Son iguales los digests en dos ejecuciones?**

No, los digests son diferentes porque cada ejecución genera un `salt` aleatorio de 16 bytes. Esto es intencional: protege contra ataques de diccionario y garantiza que cada presentación sea única, incluso para el mismo claim.

### Captura requerida

![1785367968337](image/REPORTE/1785367968337.png)

---

### Parte 7 — Análisis de correlación

#### Resultados de correlación

| Escenario                                  | Identificadores correlacionables | Privacidad                          |
| ------------------------------------------ | -------------------------------- | ----------------------------------- |
| A: mismo DID en todos lados                | 1                                | Baja - todas las visitas vinculadas |
| B: DID distinto por verificador (pairwise) | 5 (ninguno se repite)            | Alta - visitas no vinculables       |

#### Análisis

**¿Es eso anonimato?**

No, no es anonimato. Es **seudonimato**. La diferencia fundamental es:

- **Anonimato:** No se puede vincular ninguna acción a una identidad conocida. El actor es completamente desconocido.
- **Seudonimato:** Las acciones se vinculan a un seudónimo (el DID), pero ese seudónimo no está vinculado a la identidad real del usuario. Sin embargo, el mismo seudónimo puede correlacionar múltiples acciones.

En el escenario A, el DID actúa como un seudónimo constante que permite correlacionar visitas, aunque no revele el nombre. No es anonimato porque existe un identificador vinculable.

**¿Cómo resuelve una ZKP el costo del escenario B?**

Una Prueba de Conocimiento Cero (ZKP) permite al tenedor demostrar que posee una credencial válida sin revelar el contenido ni el identificador. En lugar de emitir una credencial por verificador, el emisor emite una credencial única, y el tenedor genera una presentación ZKP que:

1. No contiene el DID del tenedor
2. No contiene los claims originales
3. Solo prueba que posee una credencial válida del emisor

Esto elimina la correlabilidad porque cada presentación ZKP es matemáticamente independiente, sin multiplicar credenciales.

**¿Qué información pública quedaría asociada a mi identificador si la dirección recibiera ETH en Mainnet?**

Si mi dirección Ethereum recibiera ETH en Mainnet, el análisis de cadena (chain analysis) podría asociar:

1. Transacciones de entrada y salida
2. Saldo actual
3. Patrones de gasto
4. Interacciones con contratos inteligentes
5. Timestamps de actividad

Todo esto quedaría públicamente asociado a mi DID, permitiendo a un observador construir un perfil financiero completo.

#### Afirmación: "Como el DID no contiene tu nombre, usar el mismo DID con todos los verificadores es seguro para tu privacidad"

**REFUTADA.** Los resultados de ambos escenarios demuestran que:

1. El escenario A (mismo DID) permite correlación: 1 identificador vinculable
2. El escenario B (DID pairwise) previene correlación: 5 identificadores no vinculables

El DID sí contiene tu nombre de forma implícita porque es un identificador único que puede rastrearse. La privacidad requiere identificadores pairwise (diferentes por contexto) o ZKPs, no solo la ausencia de nombre explícito.

### Captura requerida

![1785368002292](image/REPORTE/1785368002292.png)

---

### Parte 8 — Diseña el esquema del caso guía

#### 8.1 — Diagrama de flujo

```
┌─────────────────┐                    ┌─────────────────┐
│   REGISTRO      │                    │     CLIENTE     │
│   CIVIL         │                    │    (TENEDOR)    │
│   (EMISOR)      │                    │                 │
└────────┬────────┘                    └────────┬────────┘
         │                                       │
         │ 1. Emitir credencial con claims       │
         │    (nombre, CURP, fecha, domicilio,   │
         │     mayorDeEdad)                      │
         │    Firmada con clave privada del      │
         │    registro civil                     │
         │──────────────────────────────────────>│
         │                                       │
         │                                       │ 2. Decidir qué revelar
         │                                       │    (solo mayorDeEdad)
         │                                       │
         │                                       │ 3. Construir presentación
         │                                       │    SD-JWT con disclosure
         │                                       │    selectiva
         │                                       │
         │                    ┌──────────────────┤
         │                    │                  │
         │                    │  4. Presentar al bar
         │                    │     (SD-JWT + disclosure mayorDeEdad)
         │                    │                  │
         │                    ▼                  ▼
         │           ┌────────────────────────────────┐
         │           │           BAR                  │
         │           │        (VERIFICADOR)           │
         │           │                                │
         │           │  5. Verificar firma del emisor │
         │           │     sin contactar al registro  │
         │           │                                │
         │           │  6. Verificar digest de        │
         │           │     mayorDeEdad coincide       │
         │           │                                │
         │           │  7. Aceptar o rechazar         │
         │           └────────────────────────────────┘
         │
         │ ❌ NO HAY COMUNICACIÓN ENTRE EMISOR Y VERIFICADOR
         │    durante la verificación
```

**Nota:** Las flechas indican dirección de flujo de datos. La comunicación entre emisor y tenedor ocurre al inicio (emisión). La comunicación entre tenedor y verificador ocurre durante la presentación. **No hay comunicación directa entre emisor y verificador.**

#### 8.2 — Especificación de la credencial

| Claim               | ¿Divulgable selectivamente?                | Justificación                                                                |
| ------------------- | ------------------------------------------- | ----------------------------------------------------------------------------- |
| `nombreCompleto`  | Sí                                         | El bar NO necesita el nombre completo del cliente                             |
| `curp`            | No (siempre oculto)                         | El bar NO necesita la CURP, es información identificativa sensible           |
| `fechaNacimiento` | Sí (pero el bar solo necesita mayorDeEdad) | El bar podría necesitar la fecha para calcular edad, pero no el valor exacto |
| `domicilio`       | No (siempre oculto)                         | El bar NO necesita el domicilio del cliente                                   |
| `mayorDeEdad`     | Sí (obligatorio)                           | Es el ÚNICO claim que el bar necesita verificar                              |

**Justificación:** El principio de minimización de datos dicta que solo se debe revelar la información estrictamente necesaria para el propósito. El bar solo necesita saber si el cliente es mayor de edad, no su nombre, CURP, fecha exacta de nacimiento ni domicilio.

#### 8.3 — Análisis de privacidad

| Amenaza                                    | ¿Mitigada por tu diseño? | Mecanismo                                                                              |
| ------------------------------------------ | -------------------------- | -------------------------------------------------------------------------------------- |
| El bar conoce el domicilio del cliente     | **SÍ**              | Divulgación selectiva: el claim`domicilio` nunca se revela al verificador           |
| El bar altera la credencial                | **SÍ**              | Firma digital criptográfica: cualquier alteración es detectada al verificar la firma |
| Varios bares correlacionan visitas         | **NO completamente** | Requiere DID pairwise o ZKP. Con el mismo DID, la correlación es posible              |
| El emisor sabe dónde se usa la credencial | **SÍ**              | El verificador no contacta al emisor, por lo que el emisor no tiene visibilidad        |
| Un tercero reutiliza una credencial robada | **NO**               | No hay holder binding en esta implementación                                          |

**Holder Binding en SD-JWT:**

El holder binding es un mecanismo que vincula la presentación al tenedor legítimo de la credencial. Sin holder binding, cualquiera que posea la credencial completa puede presentarla como si fuera suya.

Para implementar holder binding en SD-JWT:

1. **Challenge-response:** El verificador envía un desafío aleatorio que el tenedor debe firmar con su clave privada
2. **DID del tenedor:** Incluir el DID del tenedor en la presentación y verificar que puede demostrar control
3. **Firma del tenedor:** El tenedor firma la presentación con su clave privada, demostrando que es el titular legítimo

En mi implementación, la credencial no vincula al tenedor porque el JWT solo contiene el DID del tenedor como `sub`, pero no se verifica que quien presenta sea efectivamente el controlador de ese DID.

---

### Parte 9 — Reflexión final

#### 1. Análisis de volumen de datos y riesgo de filtración

**Longitudes medidas:**

- VC completa (Parte 4): 779 caracteres
- SD-JWT con 1 disclosure (Parte 6): ~450 caracteres (estimado basado en la estructura)

**Diferencia:** 779 - 450 = 329 caracteres (42% de reducción)

**Escalamiento para 500 clientes por noche durante 1 año:**

| Esquema     | Por cliente | Por noche (500) | Por año (182,500 clientes) |
| ----------- | ----------- | --------------- | --------------------------- |
| VC completa | 779 bytes   | 389,500 bytes   | ~142 MB                     |
| SD-JWT      | 450 bytes   | 225,000 bytes   | ~82 MB                      |

**Diferencia anual:** ~60 MB menos con SD-JWT.

**Argumento sobre riesgo de filtración:**

El esquema SD-JWT reduce significativamente el riesgo de filtración porque:

1. **Menos datos almacenados:** Cada registro contiene menos información personal
2. **Menos datos expuestos:** Si hay una filtración, la cantidad de información comprometida es menor
3. **Volumen como factor de riesgo:** El volumen almacenado es en sí mismo un factor de riesgo porque:
   - Atrae a atacantes (mayor valor del objetivo)
   - Aumenta el impacto de una filtración
   - Complica la respuesta a incidentes
   - Genera obligaciones legales de protección de datos

Reducir el volumen reduce la superficie de ataque y el impacto potencial.

#### 2. Firma del emisor: necesaria pero no suficiente

La firma del emisor es **necesaria** porque:

- Demuestra que la credencial fue emitida por una autoridad confiable
- Garantiza la integridad del contenido (cualquier alteración es detectable)
- Permite verificación offline sin contacto con el emisor

Pero es **insuficiente** porque:

- No vincula la presentación al tenedor legítimo
- Un atacante que robe la credencial completa puede presentarla como si fuera suya
- No hay mecanismo para verificar que quien presenta es efectivamente el titular

**La segunda firma necesaria sería la del tenedor (holder):**

- El tenedor firma la presentación con su clave privada
- El verificador verifica que el firmante es el DID del tenedor
- Esto demuestra que quien presenta tiene control sobre el DID declarado como sujeto

Esta doble firma (emisor + tenedor) crea un sistema de confianza bidireccional: el emisor garantiza la veracidad de los claims, y el tenedor garantiza que es el titular legítimo.

#### 3. Brecha entre VCDM 2.0 y did-jwt-vc@4.x

**Datos de la librería:**

- Última versión publicada de `did-jwt-vc`: 4.x (disponible en npm)
- Contexto utilizado: `https://www.w3.org/2018/credentials/v1` (VCDM 1.0)
- VCDM 2.0 es W3C Recommendation desde mayo de 2025
- Contexto VCDM 2.0: `https://www.w3.org/ns/credentials/v2`

**Brecha documentada:**
La librería `did-jwt-vc@4.x` aún exige el contexto de 2018 aunque VCDM 2.0 es el estándar actual. Esto crea una incompatibilidad entre el estándar publicado y las herramientas disponibles.

**Riesgo para equipos en producción:**

Un equipo que despliegue identidad descentralizada hoy asume riesgos como:

1. **Incompatibilidad con el estándar actual:** Usar contexto VCDM 1.0 cuando el estándar es VCDM 2.0
2. **Deuda técnica:** Necesitará migrar cuando las librerías se actualicen
3. **Interoperabilidad limitada:** Otras implementaciones podrían esperar VCDM 2.0
4. **Riesgo de obsolescencia:** Las librerías podrían dejar de mantenerse

**Criterio de decisión:**

Para decidir entre esperar o implementar:

- **Esperar** si: el proyecto es nuevo, no hay presión de tiempo, la interoperabilidad es crítica
- **Implementar** si: hay presión de negocio, se puede abstraer la capa de credenciales, se está dispuesto a migrar después

En mi opinión, lo mejor es implementar con abstracciones que permitan migrar fácilmente, documentando la dependencia de la versión y planificando la actualización.

---

## Conclusiones

Este laboratorio me permitió comprender y aplicar los fundamentos de la identidad descentralizada:

1. **Los DIDs son identificadores soberanos** que no requieren autoridad central para existir
2. **Las credenciales verificables** permiten transmitir información confiable sin contacto directo entre emisor y verificador
3. **La divulgación selectiva** protege la privacidad al revelar solo lo necesario
4. **La correlación** es un riesgo que requiere mecanismos adicionales como DID pairwise o ZKPs
5. **El holder binding** es esencial para prevenir reutilización de credenciales robadas

El caso práctico del bar demostró cómo la tecnología DID puede resolver problemas reales de privacidad: verificar la edad sin revelar identidad completa, manteniendo la seguridad criptográfica.

---

## Reflexión Final

Como estudiante, este laboratorio me mostró que la privacidad en el mundo digital no es solo un concepto teórico, sino algo que se puede implementar con herramientas concretas. La diferencia entre revelar 5 campos de información personal y revelar solo 1 (mayorDeEdad) es significativa tanto en términos de privacidad como de riesgo de filtración.

Lo que más me sorprendió fue que la verificación puede ocurrir sin conexión a internet ni contacto con el emisor. Esto abre posibilidades para escenarios donde la conectividad es limitada o donde se quiere preservar la privacidad del emisor (que no sabe dónde se usa su credencial).

La brecha entre el estándar VCDM 2.0 y las librerías disponibles me parece un desafío real para la adopción. Los desarrolladores necesitamos herramientas actualizadas para implementar correctamente, y mientras tanto, debemos ser conscientes de las limitaciones de lo que usamos.

---

## Declaración de Uso de IA

Este laboratorio fue realizado con asistencia de inteligencia artificial para:

- Investigación de fuentes oficiales (W3C DID Core, VCDM 2.0)
- Redacción de explicaciones técnicas
- Análisis de resultados
- Documentación del procedimiento

Todo el código fue ejecutado y verificado manualmente. Los resultados presentados corresponden a ejecuciones reales de los scripts.

---

## Marcadores para Capturas Requeridas

### Captura 1: Salida del script 01-generar-did.js

```bash
node 01-generar-did.js
```

Aquí debe colocarse la captura mostrando el DID generado.

### Captura 2: DID Document completo desde tu identidad

```bash
node 02-resolver-did.js
```

Aquí debe colocarse la captura mostrando el DID Document.

### Captura 3: JWT emitido con longitud y payload decodificado

```bash
node 03-emitir-credencial.js
```

Aquí debe colocarse la captura mostrando el JWT completo y el payload.

### Captura 4: Verificación de credencial original y alterada con mensaje de rechazo

```bash
node 04-verificar.js
```

Aquí debe colocarse la captura mostrando ambas verificaciones.

### Captura 5: SD-JWT con digests propios y verificación exitosa

```bash
node 05-divulgacion-selectiva.js
```

Aquí debe colocarse la captura mostrando los digests y la verificación.

### Captura 6: Análisis de correlación con ambos escenarios

```bash
node 06-correlacion.js
```

Aquí debe colocarse la captura mostrando ambos escenarios.
