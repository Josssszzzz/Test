
**Autor:** José Eduardo Cruz López  
**Fecha:** Enero 2026  
**Plataforma:** Hack The Box - Pro Labs  
**Clasificación:** Uso Educativo

---

## Información del Documento

| Campo                 | Valor                                          |
| --------------------- | ---------------------------------------------- |
| Versión               | 1.0                                            |
| Fecha de Inicio       | 16 de Enero de 2026                            |
| Fecha de Finalización | 18 de Enero de 2026                            |
| Metodología           | PTES, OWASP, MITRE ATT&CK                      |
| Alcance               | Infraestructura completa del laboratorio Dante |

---

## Resumen Ejecutivo

Este documento presenta los hallazgos del ejercicio de penetration testing realizado sobre el laboratorio Dante de Hack The Box. El objetivo fue evaluar la postura de seguridad de una infraestructura empresarial simulada compuesta por múltiples segmentos de red, controladores de dominio Active Directory y diversos sistemas operativos.

El ejercicio resultó en el compromiso total de la infraestructura, incluyendo ambos controladores de dominio y la obtención de privilegios administrativos en todos los sistemas evaluados. Los vectores de ataque principales incluyeron vulnerabilidades conocidas sin parchear, configuraciones inseguras de Kerberos y deficiencias en la segmentación de red.

### Hallazgos Críticos

|Severidad|Cantidad|Descripción General|
|---|---|---|
|Crítica|3|Vulnerabilidades que permiten compromiso inmediato sin autenticación|
|Alta|5|Configuraciones que permiten escalada de privilegios o movimiento lateral|
|Media|4|Exposición de información sensible o configuraciones subóptimas|
|Baja|2|Hallazgos informativos o de bajo impacto|

# DANTE PRO LAB 

### Métricas del Ejercicio

|Métrica|Valor|
|---|---|
|Hosts Comprometidos|14 de 14|
|Segmentos de Red Alcanzados|3 de 3|
|Dominios Comprometidos|2 de 2|
|Tiempo hasta Primer Acceso|45 minutos|
|Tiempo hasta Domain Admin|6 horas|
|Tiempo Total|8 horas|

---

## Alcance y Metodología

### Alcance Definido

El ejercicio incluyó todos los sistemas accesibles desde el punto de entrada proporcionado en la red 10.10.110.0/24, con autorización para realizar pruebas intrusivas incluyendo explotación activa de vulnerabilidades.

### Metodología Aplicada

El ejercicio siguió las fases estándar de penetration testing según PTES:

```mermaid
flowchart LR
    A[Reconocimiento] --> B[Escaneo]
    B --> C[Enumeración]
    C --> D[Explotación]
    D --> E[Post-Explotación]
    E --> F[Documentación]
    
    style A fill:#3498db,color:#fff
    style D fill:#e74c3c,color:#fff
    style F fill:#27ae60,color:#fff
```

1. **Reconocimiento Pasivo y Activo**: Identificación de hosts, servicios y tecnologías
2. **Escaneo de Vulnerabilidades**: Detección de vulnerabilidades conocidas y configuraciones inseguras
3. **Enumeración**: Recopilación detallada de información de servicios y usuarios
4. **Explotación**: Aprovechamiento de vulnerabilidades para obtener acceso
5. **Post-Explotación**: Escalada de privilegios, movimiento lateral y persistencia
6. **Documentación**: Registro detallado de hallazgos y evidencias

---

## Topología de Red Identificada

Durante la fase de reconocimiento se identificaron tres segmentos de red con diferentes niveles de exposición y criticidad.

```mermaid
graph TB
    subgraph "Zona DMZ - 10.10.110.0/24"
        NIX01[DANTE-NIX01<br/>10.10.110.100<br/>Servidor Web]
    end
    
    subgraph "Zona Corporativa - 172.16.1.0/24"
        DC01[DANTE-DC01<br/>172.16.1.20<br/>Domain Controller<br/>DANTE.local]
        NIX02[DANTE-NIX02<br/>172.16.1.10<br/>Servidor Aplicaciones]
        NIX03[DANTE-NIX03<br/>172.16.1.17<br/>Servidor Archivos]
        NIX04[DANTE-NIX04<br/>172.16.1.12<br/>Servidor Web]
        NIX07[DANTE-NIX07<br/>172.16.1.19<br/>CI/CD Jenkins]
        WS01[DANTE-WS01<br/>172.16.1.13<br/>Workstation]
        SQL01[DANTE-SQL01<br/>172.16.1.5<br/>Base de Datos]
        SQL02[DANTE-SQL02<br/>172.16.1.102<br/>Base de Datos]
    end
    
    subgraph "Zona Administrativa - 172.16.2.0/24"
        DC02[DANTE-DC02<br/>172.16.2.5<br/>Domain Controller<br/>DANTE.ADMIN]
        NIX05[DANTE-NIX05<br/>172.16.2.101<br/>Servidor Desarrollo]
        NIX06[DANTE-NIX06<br/>172.16.2.6<br/>Servidor Backup]
    end
    
    Internet((Internet)) --> NIX01
    NIX01 -.->|Pivoting| DC01
    DC01 -.->|Trust| DC02
    
    style DC01 fill:#6c5ce7,color:#fff
    style DC02 fill:#6c5ce7,color:#fff
    style NIX01 fill:#fdcb6e,color:#000
```

### Clasificación de Activos

|Zona|Criticidad|Sistemas|Función|
|---|---|---|---|
|DMZ|Media|1|Servicios públicos|
|Corporativa|Alta|8|Operaciones del negocio|
|Administrativa|Crítica|3|Gestión de infraestructura|

---

## Mapeo MITRE ATT&CK

Las técnicas utilizadas durante el ejercicio se mapean al framework MITRE ATT&CK de la siguiente manera:

### Matriz de Técnicas Empleadas

|Táctica|Técnica|ID|Descripción|
|---|---|---|---|
|Reconnaissance|Active Scanning|T1595|Escaneo de puertos y servicios|
|Initial Access|Exploit Public-Facing Application|T1190|Explotación de WordPress vulnerable|
|Execution|Command and Scripting Interpreter|T1059|Ejecución de comandos via shells|
|Persistence|Valid Accounts|T1078|Uso de credenciales obtenidas|
|Privilege Escalation|Exploitation for Privilege Escalation|T1068|Buffer overflow en binario SUID|
|Defense Evasion|Indicator Removal|T1070|Limpieza de logs y artefactos|
|Credential Access|OS Credential Dumping|T1003|DCSync, Mimikatz|
|Credential Access|Steal or Forge Kerberos Tickets|T1558|ASREPRoasting|
|Discovery|Remote System Discovery|T1018|Ping sweep, escaneo de red|
|Lateral Movement|Remote Services|T1021|SSH, WinRM, SMB|
|Collection|Data from Local System|T1005|Extracción de archivos sensibles|

### Cadena de Ataque Visualizada

```mermaid
flowchart TB
    subgraph "Initial Access"
        A1[T1190<br/>Exploit WordPress]
    end
    
    subgraph "Execution"
        B1[T1059<br/>Reverse Shell]
    end
    
    subgraph "Discovery"
        C1[T1018<br/>Network Scan]
        C2[T1087<br/>Account Discovery]
    end
    
    subgraph "Credential Access"
        D1[T1558<br/>ASREPRoasting]
        D2[T1003<br/>DCSync]
    end
    
    subgraph "Lateral Movement"
        E1[T1021<br/>Remote Services]
        E2[T1550<br/>Pass-the-Hash]
    end
    
    subgraph "Privilege Escalation"
        F1[T1068<br/>Buffer Overflow]
        F2[T1078<br/>Valid Accounts]
    end
    
    A1 --> B1 --> C1 --> C2 --> D1 --> D2 --> E1 --> E2 --> F1 --> F2
```

---

## Narrativa Técnica del Compromiso

### Fase 1: Reconocimiento y Acceso Inicial

El ejercicio comenzó con la enumeración del segmento de red accesible desde la conexión VPN. Un escaneo sistemático identificó un servidor web en la DMZ como único punto de entrada disponible.

```bash
nmap -sn -T4 10.10.110.0/24 -oN discovery.txt
nmap -sC -sV -p- --min-rate=1000 10.10.110.100 -oN full-scan.txt
```

La enumeración reveló servicios FTP, SSH y HTTP. El servicio FTP permitía acceso anónimo y contenía archivos con información sobre la infraestructura interna. El análisis del servidor web identificó una instalación de WordPress con vulnerabilidades explotables que proporcionaron el acceso inicial al sistema.

### Fase 2: Establecimiento de Pivoting

Con acceso al servidor DMZ, se estableció un túnel para alcanzar la red interna utilizando Ligolo-ng. Esta herramienta fue seleccionada por su estabilidad y capacidad de crear interfaces de red virtuales que permiten el uso de herramientas estándar sin modificaciones.

```mermaid
sequenceDiagram
    participant Atacante
    participant DMZ as Servidor DMZ
    participant Interno as Red Interna
    
    Atacante->>Atacante: Configurar interfaz TUN
    Atacante->>Atacante: Iniciar proxy Ligolo
    DMZ->>Atacante: Conexión de agente
    Atacante->>Interno: Túnel establecido
    Note over Atacante,Interno: Acceso completo a 172.16.1.0/24
```

La configuración del pivoting requirió la creación de rutas estáticas en el sistema atacante para dirigir el tráfico a través del túnel establecido.

### Fase 3: Compromiso del Primer Dominio

La enumeración de la red interna reveló la presencia de un controlador de dominio ejecutando Windows Server 2012 R2. Un análisis de vulnerabilidades identificó que el sistema era susceptible a EternalBlue, una vulnerabilidad crítica en el protocolo SMB que permite ejecución remota de código sin autenticación.

La explotación exitosa proporcionó acceso con privilegios de SYSTEM al controlador de dominio, permitiendo la enumeración completa del entorno Active Directory y la extracción de credenciales almacenadas.

Durante la post-explotación se identificó la existencia de un segundo segmento de red accesible únicamente desde el controlador de dominio comprometido.

### Fase 4: Pivoting Multi-Salto

El acceso al segundo segmento de red requirió la implementación de port forwarding en cascada. Se utilizaron las capacidades nativas de Windows para redirigir tráfico hacia el segundo controlador de dominio.

```mermaid
flowchart LR
    A[Atacante] -->|Ligolo| B[DMZ]
    B -->|Túnel| C[DC01]
    C -->|Port Forward| D[DC02]
    D -->|Acceso| E[Subnet 2]
    
    style C fill:#e74c3c,color:#fff
    style D fill:#e74c3c,color:#fff
```

La configuración de múltiples redirecciones de puertos permitió el acceso a servicios críticos como Kerberos, LDAP y WinRM del segundo dominio.

### Fase 5: ASREPRoasting y Compromiso del Segundo Dominio

La enumeración de usuarios en el segundo dominio identificó cuentas configuradas sin requerir pre-autenticación Kerberos. Esta configuración permite solicitar tickets que pueden ser crackeados offline para recuperar contraseñas en texto claro.

El análisis de permisos del usuario comprometido reveló privilegios de replicación sobre el dominio, permitiendo la ejecución de un ataque DCSync para extraer todos los hashes de contraseñas del controlador de dominio.

Con el hash del administrador del dominio, se obtuvo control completo mediante técnicas de Pass-the-Hash.

### Fase 6: Compromiso de Sistemas Adicionales

El acceso administrativo a ambos dominios facilitó el movimiento lateral hacia los sistemas restantes. Se identificaron y explotaron vulnerabilidades adicionales incluyendo:

- Servidor Jenkins con credenciales débiles y Script Console expuesto
- Binarios SUID vulnerables a buffer overflow
- Reutilización de credenciales entre sistemas
- Configuraciones sudo permisivas

---

## Hallazgos Detallados

### Hallazgo 1: Sistema Vulnerable a EternalBlue

|Atributo|Valor|
|---|---|
|Severidad|Crítica|
|CVSS|9.8|
|CVE|CVE-2017-0144|
|Sistema Afectado|DANTE-DC01 (172.16.1.20)|
|Estado|Explotado|

**Descripción:** El controlador de dominio ejecuta una versión de Windows Server sin el parche MS17-010, permitiendo ejecución remota de código sin autenticación a través del protocolo SMB.

**Impacto:** Compromiso completo del sistema con privilegios de SYSTEM, acceso a credenciales del dominio y capacidad de movimiento lateral.

**Recomendación:** Aplicar inmediatamente el parche MS17-010. Considerar la actualización del sistema operativo a una versión con soporte activo. Implementar segmentación de red para limitar la exposición del protocolo SMB.

---

### Hallazgo 2: Kerberos Pre-Authentication Deshabilitada

|Atributo|Valor|
|---|---|
|Severidad|Alta|
|Sistema Afectado|DANTE-DC02 (172.16.2.5)|
|Cuentas Afectadas|Múltiples cuentas de servicio|
|Estado|Explotado|

**Descripción:** Varias cuentas del dominio tienen deshabilitada la pre-autenticación Kerberos, permitiendo a cualquier usuario de red solicitar tickets cifrados que pueden ser crackeados offline.

**Impacto:** Obtención de credenciales en texto claro sin necesidad de interacción con el usuario o acceso privilegiado previo.

**Recomendación:** Habilitar la pre-autenticación Kerberos en todas las cuentas. Implementar políticas de contraseñas robustas que dificulten ataques de diccionario. Monitorear solicitudes de tickets AS-REP anómalas.

---

### Hallazgo 3: Privilegios DCSync Excesivos

|Atributo|Valor|
|---|---|
|Severidad|Crítica|
|Sistema Afectado|Dominio DANTE.ADMIN|
|Estado|Explotado|

**Descripción:** Una cuenta de usuario no administrativa posee privilegios de replicación sobre el dominio, permitiendo extraer hashes de contraseñas de cualquier cuenta incluyendo administradores.

**Impacto:** Compromiso total del dominio Active Directory, incluyendo todas las cuentas de usuario y servicio.

**Recomendación:** Auditar y restringir los permisos de replicación del dominio. Solo las cuentas de controladores de dominio deberían tener estos privilegios. Implementar monitoreo de operaciones DRSUAPI.

---

### Hallazgo 4: Jenkins Script Console Expuesto

|Atributo|Valor|
|---|---|
|Severidad|Alta|
|Sistema Afectado|DANTE-NIX07 (172.16.1.19)|
|Estado|Explotado|

**Descripción:** El servidor Jenkins permite acceso al Script Console con credenciales obtenidas de archivos de configuración. Esta funcionalidad permite ejecución de código Groovy arbitrario en el servidor.

**Impacto:** Ejecución remota de código en el contexto del servicio Jenkins, con capacidad de comprometer el sistema y acceder a secretos de pipelines.

**Recomendación:** Restringir el acceso al Script Console mediante roles granulares. Implementar autenticación multifactor. Auditar el almacenamiento de credenciales en archivos de configuración.

---

### Hallazgo 5: Binario SUID Vulnerable

|Atributo|Valor|
|---|---|
|Severidad|Alta|
|Sistema Afectado|DANTE-NIX05 (172.16.2.101)|
|Tipo|Buffer Overflow|
|Estado|Explotado|

**Descripción:** Un binario personalizado con permisos SUID es vulnerable a buffer overflow debido al uso de funciones inseguras como strcpy() sin validación de límites.

**Impacto:** Escalada de privilegios local de usuario no privilegiado a root.

**Recomendación:** Auditar todos los binarios SUID personalizados. Recompilar con protecciones modernas (ASLR, Stack Canaries, NX). Considerar alternativas como capabilities en lugar de SUID.

---

## Métricas de Riesgo

### Distribución de Vulnerabilidades por Severidad

```mermaid
pie title Distribución de Hallazgos
    "Crítica" : 3
    "Alta" : 5
    "Media" : 4
    "Baja" : 2
```

### Tiempo de Exposición por Sistema

|Sistema|Tiempo hasta Compromiso|Técnica Principal|
|---|---|---|
|NIX01|45 min|Explotación Web|
|DC01|2 horas|EternalBlue|
|DC02|5 horas|ASREPRoasting + DCSync|
|NIX07|6 horas|Credenciales + RCE|
|NIX05|7.5 horas|Buffer Overflow|
|NIX06|8 horas|Reutilización Credenciales|

---

## Recomendaciones Prioritarias

### Corto Plazo (0-30 días)

1. **Parcheo de Emergencia**: Aplicar MS17-010 a todos los sistemas Windows vulnerables
2. **Auditoría Kerberos**: Revisar y corregir configuraciones de pre-autenticación
3. **Revisión de Privilegios**: Eliminar permisos DCSync de cuentas no autorizadas
4. **Rotación de Credenciales**: Cambiar todas las contraseñas de cuentas privilegiadas

### Mediano Plazo (30-90 días)

1. **Segmentación de Red**: Implementar firewalls entre zonas de confianza
2. **Hardening de Jenkins**: Restringir Script Console y auditar pipelines
3. **Eliminación de SUID**: Auditar y reducir binarios con permisos elevados
4. **Implementación de EDR**: Desplegar solución de detección en endpoints

### Largo Plazo (90+ días)

1. **Actualización de Infraestructura**: Migrar sistemas legacy a versiones soportadas
2. **Programa de Gestión de Vulnerabilidades**: Implementar escaneo continuo
3. **Capacitación de Personal**: Entrenar equipos en seguridad de Active Directory
4. **Ejercicios de Red Team**: Realizar pruebas periódicas de la postura de seguridad

---

## Herramientas Utilizadas

### Reconocimiento y Escaneo

|Herramienta|Propósito|
|---|---|
|Nmap|Descubrimiento de hosts y servicios|
|Gobuster|Enumeración de directorios web|
|Kerbrute|Enumeración de usuarios Kerberos|
|enum4linux|Enumeración de servicios SMB|

### Explotación

|Herramienta|Propósito|
|---|---|
|Metasploit|Framework de explotación|
|Impacket|Suite de herramientas para protocolos Windows|
|SQLmap|Explotación de inyección SQL|

### Post-Explotación

|Herramienta|Propósito|
|---|---|
|Mimikatz|Extracción de credenciales Windows|
|BloodHound|Análisis de relaciones Active Directory|
|Ligolo-ng|Pivoting y túneles de red|
|pspy|Monitoreo de procesos Linux|

### Análisis

|Herramienta|Propósito|
|---|---|
|GDB-PEDA|Debugging y desarrollo de exploits|
|Ghidra|Análisis estático de binarios|
|Wireshark|Análisis de tráfico de red|

---

## Conclusiones

El ejercicio de penetration testing sobre el laboratorio Dante demostró múltiples deficiencias de seguridad que permitieron el compromiso total de la infraestructura en aproximadamente 8 horas de trabajo activo.

Los hallazgos principales incluyen sistemas sin parchear vulnerables a exploits públicos, configuraciones inseguras de Active Directory que facilitan la obtención de credenciales, y deficiencias en la segmentación de red que permitieron el movimiento lateral sin restricciones.

La combinación de estas vulnerabilidades representa un riesgo significativo que permitiría a un atacante real comprometer completamente la organización, obtener acceso a información sensible y potencialmente establecer persistencia a largo plazo.

Las recomendaciones proporcionadas, implementadas de manera prioritaria, reducirían significativamente la superficie de ataque y aumentarían el tiempo y esfuerzo requerido para comprometer la infraestructura.

---

## Apéndice A: Referencias

- MITRE ATT&CK Framework: https://attack.mitre.org/
- PTES Technical Guidelines: http://www.pentest-standard.org/
- Microsoft Security Bulletins: https://docs.microsoft.com/en-us/security-updates/
- CIS Benchmarks: https://www.cisecurity.org/cis-benchmarks/

---

## Apéndice B: Glosario

|Término|Definición|
|---|---|
|ASREPRoasting|Técnica de ataque contra cuentas Kerberos sin pre-autenticación|
|DCSync|Ataque que simula replicación de dominio para extraer credenciales|
|EternalBlue|Exploit para vulnerabilidad MS17-010 en protocolo SMB|
|Pass-the-Hash|Técnica de autenticación usando hash NTLM sin conocer la contraseña|
|Pivoting|Técnica de usar un sistema comprometido para acceder a redes adicionales|
|SUID|Permiso Unix que ejecuta un binario con privilegios del propietario|

---

**Documento preparado por:**

**José Eduardo Cruz López**  
Security Team CZ

**Contacto:**  
LinkedIn: [https://www.linkedin.com/in/jos%C3%A9-eduardo-cruz-l%C3%B3pez-1b1403352/]  
GitHub: [github.com/Josssszzzz]  
Web: [www.securityteamcz.tech]

---

_Este documento fue creado con fines educativos como parte de un ejercicio de laboratorio controlado. Las técnicas descritas solo deben utilizarse en entornos autorizados._
