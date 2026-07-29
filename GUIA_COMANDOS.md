# GUÍA DE COMANDOS DEL LABORATORIO

Esta guía documenta todos los comandos ejecutados durante el laboratorio de Identidad Descentralizada (DID), en el orden exacto en que fueron utilizados.

---

## 1. Inicialización del proyecto npm

### Nombre
Inicializar proyecto npm

### Comando
```bash
npm init -y
```

### ¿Qué hace?
Crea un archivo `package.json` con valores predeterminados. La bandera `-y` acepta todas las configuraciones por defecto sin preguntar.

### ¿Por qué se ejecutó?
Para inicializar el proyecto Node.js que alojará todos los scripts y dependencias del laboratorio.

### Resultado esperado
Archivo `package.json` creado con configuración básica.

### Posibles errores
- No se encontró npm en el PATH
- Permisos insuficientes para escribir en el directorio

### Cómo solucionarlos
- Verificar que Node.js y npm estén instalados: `node --version && npm --version`
- Ejecutar el comando con permisos de administrador si es necesario

---

## 2. Configurar tipo de módulo

### Nombre
Establecer tipo ES module

### Comando
```bash
npm pkg set type=module
```

### ¿Qué hace?
Modifica el `package.json` para establecer `"type": "module"`, habilitando el uso de sintaxis `import/export` en los scripts.

### ¿Por qué se ejecutó?
Los scripts del laboratorio usan sintaxis ES modules (`import { ... } from '...'`), que requiere esta configuración.

### Resultado esperado
El `package.json` ahora tiene `"type": "module"`.

### Posibles errores
- Versión de npm incompatible

### Cómo solucionarlos
- Actualizar npm: `npm install -g npm@latest`

---

## 3. Instalación de dependencias

### Nombre
Instalar paquetes DID y JWT

### Comando
```bash
npm install did-jwt ethr-did did-resolver ethr-did-resolver ethers@6
```

### ¿Qué hace?
Instala las siguientes dependencias:
- `did-jwt`: Para crear y verificar JWTs firmados con claves DID
- `ethr-did`: Para implementar el método DID ethr (Ethereum)
- `did-resolver`: Para resolver DIDs a DID Documents
- `ethr-did-resolver`: Resolver específico para el método ethr
- `ethers@6`: Librería para interactuar con Ethereum (versión 6)

### ¿Por qué se ejecutó?
Estas son las dependencias core necesarias para generar DIDs, emitir credenciales y verificar firmas.

### Resultado esperado
Paquetes instalados en `node_modules/` y registrados en `package.json`.

### Posibles errores
- Error de conexión a internet
- Espacio en disco insuficiente
- Conflicto de versiones

### Cómo solucionarlos
- Verificar conexión a internet
- Liberar espacio en disco
- Usar `npm install --legacy-peer-deps` si hay conflictos

---

## 4. Auditoría de seguridad

### Nombre
Verificar vulnerabilidades

### Comando
```bash
npm audit
```

### ¿Qué hace?
Analiza las dependencias instaladas y reporta vulnerabilidades de seguridad conocidas.

### ¿Por qué se ejecutó?
El laboratorio solicita registrar cuántas vulnerabilidades reportó `npm audit`.

### Resultado esperado
```
found 0 vulnerabilities
```

### Posibles errores
- No se encontraron vulnerabilidades (resultado esperado)

### Cómo solucionarlos
- Si hubiera vulnerabilidades: `npm audit fix` para corrección automática

---

## 5. Ejecutar script de generación de DID

### Nombre
Generar identidad descentralizada

### Comando
```bash
node 01-generar-did.js
```

### ¿Qué hace?
Genera un par de claves aleatorio, crea un DID `did:ethr` y guarda la identidad en `mi-identidad.json`.

### ¿Por qué se ejecutó?
Es el primer paso del laboratorio: crear la identidad descentralizada que se usará durante todo el procedimiento.

### Resultado esperado
- Frase semilla generada
- Clave privada generada
- Dirección Ethereum derivada
- DID generado
- Archivo `mi-identidad.json` creado

### Posibles errores
- Error de importación de módulos
- Versión de ethers incompatible

### Cómo solucionarlos
- Verificar que `type: "module"` está en `package.json`
- Verificar que ethers@6 está instalado

---

## 6. Ejecutar script de resolución de DID

### Nombre
Resolver DID Document

### Comando
```bash
node 02-resolver-did.js
```

### ¿Qué hace?
Lee la identidad de `mi-identidad.json` y construye el DID Document de forma determinista.

### ¿Por qué se ejecutó?
Para demostrar cómo se resuelve un DID a su documento asociado sin consultar la blockchain.

### Resultado esperado
- DID Document completo en formato JSON
- Verificación de que la clave privada NO aparece en el documento

### Posibles errores
- Archivo `mi-identidad.json` no encontrado
- Error de parseo JSON

### Cómo solucionarlos
- Ejecutar primero `node 01-generar-did.js`
- Verificar formato del archivo JSON

---

## 7. Ejecutar script de emisión de credencial

### Nombre
Emitir credencial verificable JWT

### Comando
```bash
node 03-emitir-credencial.js
```

### ¿Qué hace?
Crea una credencial verificable firmada digitalmente con información de identidad.

### ¿Por qué se ejecutó?
Para demostrar cómo se emite una VC y observar que el payload es legible sin clave.

### Resultado esperado
- JWT generado
- Archivos `credencial.jwt` y `emisor.json` creados
- Payload decodificado mostrando todos los campos

### Posibles errores
- Error en la firma JWT
- Problemas con el algoritmo ES256K-R

### Cómo solucionarlos
- Verificar que `did-jwt` está correctamente instalado
- Revisar la longitud de la clave privada

---

## 8. Ejecutar script de verificación

### Nombre
Verificar credencial y detectar manipulación

### Comando
```bash
node 04-verificar.js
```

### ¿Qué hace?
Verifica una credencial original y una alterada, demostrando que la manipulación es detectada.

### ¿Por qué se ejecutó?
Para demostrar la integridad criptográfica de las credenciales verificables.

### Resultado esperado
- Verificación 1: VÁLIDA
- Verificación 2: RECHAZADA con mensaje `invalid_signature`

### Posibles errores
- Error en la resolución del DID del emisor
- Problemas con la verificación de firma

### Cómo solucionarlos
- Verificar que el archivo `credencial.jwt` existe
- Asegurar que el resolver offline funciona correctamente

---

## 9. Ejecutar script de divulgación selectiva

### Nombre
Implementar divulgación selectiva SD-JWT

### Comando
```bash
node 05-divulgacion-selectiva.js
```

### ¿Qué hace?
Implementa un esquema de divulgación selectiva donde solo se revela `mayorDeEdad`.

### ¿Por qué se ejecutó?
Para resolver el problema del caso guía: verificar la edad sin revelar información personal innecesaria.

### Resultado esperado
- Digests generados para cada claim
- SD-JWT sin valores visibles
- Verificación exitosa de la disclosure
- Lista de claims ocultos

### Posibles errores
- Error en la generación de salts
- Problemas con el hash SHA-256

### Cómo solucionarlos
- Verificar que `crypto` está disponible (módulo nativo de Node.js)
- Revisar la longitud de los salts

---

## 10. Ejecutar script de análisis de correlación

### Nombre
Analizar correlación de identificadores

### Comando
```bash
node 06-correlacion.js
```

### ¿Qué hace?
Compara dos escenarios: mismo DID vs DID pairwise para múltiples verificadores.

### ¿Por qué se ejecutó?
Para demostrar el riesgo de correlación y cómo los DID pairwise mejoran la privacidad.

### Resultado esperado
- Escenario A: 1 identificador correlacionable
- Escenario B: 5 identificadores no correlacionables

### Posibles errores
- Error en la generación de wallets
- Problemas con la manipulación de arrays

### Cómo solucionarlos
- Verificar que ethers está correctamente importado
- Revisar la lógica de generación de DID pairwise

---

## 11. Crear ancla de sesión

### Nombre
Generar archivo de sesión

### Comando
```bash
echo "SESION: $(date '+%Y%m%d_%H%M%S') | NODE: $(node --version) | HOST: $(hostname) | USUARIO: $(whoami) | PID: $$" | tee sesion.txt
```

### ¿Qué hace?
Crea un archivo `sesion.txt` con información de la sesión actual: fecha, versión de Node.js, nombre del host, usuario y PID.

### ¿Por qué se ejecutó?
El laboratorio requiere un ancla de sesión como prueba de ejecución real.

### Resultado esperado
- Archivo `sesion.txt` creado
- Contenido impreso en terminal

### Posibles errores
- Comando `date` no disponible en Windows (usar `Get-Date` en PowerShell)
- Comando `hostname` no disponible

### Cómo solucionarlos
- En Windows, usar PowerShell con `Get-Date -Format "yyyyMMdd_HHmmss"`
- Verificar que `tee` está disponible o usar redirección

---

## Resumen de archivos generados

| Archivo | Descripción |
|---------|-------------|
| `package.json` | Configuración del proyecto |
| `mi-identidad.json` | Identidad DID generada |
| `credencial.jwt` | Credencial verificable JWT |
| `emisor.json` | Información del emisor |
| `sesion.txt` | Ancla de sesión |
| `01-generar-did.js` | Script de generación de DID |
| `02-resolver-did.js` | Script de resolución de DID |
| `03-emitir-credencial.js` | Script de emisión de credencial |
| `04-verificar.js` | Script de verificación |
| `05-divulgacion-selectiva.js` | Script de divulgación selectiva |
| `06-correlacion.js` | Script de análisis de correlación |
| `REPORTE.md` | Reporte completo del laboratorio |
| `GUIA_COMANDOS.md` | Esta guía de comandos |

---

## Notas técnicas

### Versión de Node.js utilizada
```
v22.16.0
```

### Sistema operativo
```
Windows (Plataforma: win32)
```

### Dependencias instaladas
- `did-jwt`
- `ethr-did`
- `did-resolver`
- `ethr-did-resolver`
- `ethers@6`

### Vulnerabilidades reportadas
0 vulnerabilidades (según `npm audit`)