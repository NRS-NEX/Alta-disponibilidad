Proyecto de alta disponibilidad con VMware y Hyper-V: guía paso a paso

 
Sistemas operativos y programas 

1. Windows Server 2025

Windows Server 2025
Evaluación gratuita
Microsoft Evaluation Center
Descargar Windows Server 2025 
•	HV01
•	HV02
•	DC01
•	NAS01
•	WEB01
•	WEB02
•	RDS01
•	RDS02
•	CB01
•	CB02
•	SQL01
En total: 11 instalaciones de Windows Server 2025.
•	Windows Server 2025 Standard Evaluation para DC01, NAS01 y las máquinas de servicios.
•	Windows Server 2025 Datacenter Evaluation para HV01 y HV02.
•	Desktop Experience (interfaz gráfica).
La evaluación de Microsoft tiene una duración de 180 días. 
 
2. Windows 11 Pro
Windows 11 Pro
Cliente de pruebas Win11-1

3. SQL Server 2022 Developer
SQL Server 2022 Developer
Gratuito para desarrollo y pruebas
Descargar SQL Server 
Lo instalarás en SQL01.
Su función es proporcionar la base de datos compartida que utilizarán CB01 y CB02 para la alta disponibilidad de Remote Desktop Connection Broker.
Importante: la edición Developer es para desarrollo y pruebas, no para producción.
4. VMware Workstation Pro
 
VMware Workstation Pro 25H2
Para alojar las máquinas principales en la arquitectura original.
Página oficial de VMware 
Lo utilizarás para crear:
•	HV01
•	HV02
•	DC01
•	NAS01
•	Win11-1
5. Resumen de todas las descargas
Sistema / programa	Cantidad	Dónde se instala
Windows Server 2025 Datacenter	2	HV01 y HV02
Windows Server 2025 Standard	9	DC01, NAS01 y siete VMs
Windows 11 Pro	1	Win11-1
SQL Server 2022 Developer	1	Dentro de SQL01
VMware Workstation	1	Ordenador físico, si utilizas la arquitectura VMware
En total necesitas 12 instalaciones de sistemas operativos: 11 Windows Server y 1 Windows 11.
No necesitas descargar once ISOs diferentes de Windows Server. Puedes utilizar la misma ISO de evaluación y seleccionar la edición correspondiente durante la instalación.
6. Una aclaración importante sobre tu arquitectura
Como has decidido mantener VBS activado y utilizar Hyper-V en tu ordenador físico, tenemos que distinguir dos montajes:
•	Montaje original: VMware contiene HV01 y HV02, que ejecutan Hyper-V anidado.
•	Montaje alternativo: Hyper-V está instalado en el ordenador físico y HV01 y HV02 serían máquinas virtuales dentro de ese Hyper-V.
El segundo montaje también necesita virtualización anidada para ejecutar Hyper-V dentro de HV01 y HV02. Por tanto, todavía tenemos que comprobar que funciona con tu configuración de seguridad.
Si quieres realizar el clúster sin virtualización anidada, necesitarías dos hosts físicos independientes con Hyper-V.
Mi consejo: descarga primero Windows Server 2025 y Windows 11. No descargues todavía las once instalaciones ni crees todas las máquinas.
Después podemos crear la primera máquina y comprobar que arranca correctamente. Así evitamos perder tiempo y espacio en un montaje que quizá no sea compatible.

1. Entender qué vamos a construir
Primero tienes que entender la arquitectura.
Vas a tener cinco máquinas virtuales directamente en VMware:
Máquinas principales en VMware
HV01
Windows Server 2025
Hyper-V + Clúster
HV02
Windows Server 2025
Hyper-V + Clúster
DC01
Active Directory + DNS
NAS01
iSCSI + SMB
Win11-1
Cliente de pruebas y acceso web/RDS
Dentro de HV01 y HV02 estarán las siete máquinas del proyecto:
WEB01
IIS + NLB
WEB02
IIS + NLB
RDS01
Sesiones RDS
RDS02
Sesiones RDS
CB01
Broker + RD Web
CB02
Broker HA
SQL01
Base de datos RDS
La idea es que HV01 y HV02 compartan el almacenamiento de NAS01. Así, si uno falla, el otro puede arrancar las máquinas virtuales que estaban ejecutándose en él.
2. Crear las redes en VMware
Esta es la primera tarea práctica.
Abre VMware Workstation.
1.	Entra en Edit.
2.	Selecciona Virtual Network Editor.
3.	Pulsa Change Settings si necesitas permisos de administrador.
4.	Crea o configura estas tres redes.
VMnet2 – FRONTAL
192.168.10.0/24
•	Tipo: Host-only.
•	DHCP: desactivado.
•	Uso: usuarios, dominio, web y RDS.
VMnet3 – SYNC
192.168.20.0/24
•	Tipo: Host-only.
•	DHCP: desactivado.
•	Uso: comunicación entre HV01 y HV02.
VMnet4 – STORAGE
192.168.30.0/24
•	Tipo: Host-only.
•	DHCP: desactivado.
•	Uso: iSCSI y almacenamiento SMB.
No configures puertas de enlace en SYNC ni STORAGE.
Se crean en cada servidor 3 tarjetas de red en las redes indicadas anteriormente:

 
 
ninguna debe tener DHCP activado.
.

4. Crear las cinco máquinas principales
Máquina	RAM	CPU	Adaptadores
HV01	36 GB	8	3
HV02	36 GB	8	3
DC01	4 GB	2	1
NAS01	4 GB	2	2
Win11-1	4 GB	2	1
Los discos de datos de NAS01 se añadirán por separado. La memoria indicada es orientativa y debes vigilar el consumo real.
Configurar las tarjetas de red:
•	Win11-1, HV01, HV02, DC01, NAS01:VMnet2, VMnet3 y VMnet4.
5. Configurar las direcciones IP
Cuando hayas instalado Windows Server en las máquinas, configura sus direcciones IP.
Esta es la tabla que debes seguir:
Máquina	Dirección IP
DC01	192.168.10.10
HV01 frontal	192.168.10.11
HV01 SYNC	192.168.20.11
HV01 STORAGE	192.168.30.11
HV02 frontal	192.168.10.12
HV02 SYNC	192.168.20.12
HV02 STORAGE	192.168.30.12
NAS01 frontal	192.168.10.60
NAS01 STORAGE	192.168.30.60
Win11-1	192.168.10.70
En cada Windows:
1.	Abrir Panel de control.
2.	Entra en Centro de redes y recursos compartidos.
3.	Seleccionar Cambiar configuración del adaptador.
4.	Haz clic derecho en Ethernet.
5.	Propiedades.
6.	Selecciona Protocolo de Internet versión 4 (TCP/IPv4).
7.	Pulsa Propiedades.
8.	Introduce la IP correspondiente.
En la red frontal, utiliza:
•	Máscara: 255.255.255.0
•	DNS: 192.168.10.10
No pongas puerta de enlace en las tarjetas SYNC y STORAGE.
6. Configurar DC01 y crear el dominio
DC01 será el controlador de dominio.
Su nombre de dominio será:
mss.loc
 
Primero configura la IP de DC01: 192.168.10.10.
Después:
1.	Abre Server Manager.
2.	Selecciona Add Roles and Features.
3.	Selecciona Role-based installation.
4.	Selecciona DC01.
5.	Marca Active Directory Domain Services.
6.	Añade las características necesarias.
7.	Instala.
8.	Al terminar, pulsa la notificación de Server Manager.
9.	Selecciona Promote this server to a domain controller.
10.	Selecciona Add a new forest.
11.	Escribe mss.loc.
12.	Configura la contraseña de recuperación DSRM.
13.	Continúa con las opciones predeterminadas compatibles.
14.	Instala y reinicia.
Se deja creado el servidor de dominio sobre la red Wnet2 192.168.10.10/24 Gateway 192.168.10.1
7. Unir los servidores al dominio
Ahora debes unir HV01, HV02 y NAS01 al dominio ms.loc.
En cada máquina:
1.	Abre Server Manager.
2.	Entra en Local Server.
3.	Pulsa sobre el nombre del equipo o grupo de trabajo.
4.	Pulsa Change.
5.	Selecciona Domain.
6.	Escribe ms.loc.
7.	Introduce las credenciales de una cuenta autorizada.
8.	Reinicia.
Win11-1 también deberá unirse al dominio.
Resultado esperado: todas las máquinas deben aparecer dentro del dominio ms.loc.
8. Configurar NAS01: almacenamiento iSCSI y SMB
Ahora vamos a preparar NAS01. Esta máquina es muy importante porque será el almacenamiento compartido de los dos Hyper-V.
NAS01 tendrá dos funciones:
•	iSCSI: proporcionará el disco compartido donde guardaremos las siete máquinas virtuales.
•	SMB: proporcionará la carpeta donde guardaremos los perfiles de Escritorio remoto.
 


8.1. Añadir los discos de NAS01 en VMware
Apaga NAS01.
1.	Selecciona NAS01 en VMware.
2.	Entra en Edit virtual machine settings.
3.	Pulsa Add.
4.	Selecciona Hard Disk.
5.	Selecciona SCSI.
6.	Crea un disco nuevo para almacenamiento.
7.	Asigna 600 GB para iSCSI.
8.	Repite el proceso para crear otro disco de 50 GB para perfiles.
9.	Enciende NAS01.
Es recomendable utilizar discos independientes para separar los datos.
8.2. Inicializar los discos en Windows Server
Dentro de NAS01:
1.	Pulsa Windows + R.
2.	Escribe:
text
diskmgmt.msc
3.	Pulsa Enter.
4.	Identifica los dos discos nuevos.
5.	Inicialízalos como GPT.
6.	En el disco de 600 GB crea un volumen NTFS.
7.	Asígnale una letra, por ejemplo E:.
8.	En el disco de 50 GB crea otro volumen NTFS.
9.	Asígnale F:.
El resultado será:
Disco	Letra	Uso
600 GB	E:	LUN iSCSI
50 GB	F:	Perfiles RDS
8.3. Instalar iSCSI Target Server
En NAS01:
1.	Abre Server Manager.
2.	Pulsa Manage.
3.	Selecciona Add Roles and Features.
4.	Selecciona Role-based installation.
5.	Selecciona NAS01.
6.	Busca File and Storage Services.
7.	Abre File and iSCSI Services.
8.	Marca iSCSI Target Server.
9.	Pulsa Next.
10.	Instala.
8.4. Crear el destino iSCSI
Abre:
Server Manager → File and Storage Services → iSCSI
Crea un nuevo Virtual Disk utilizando el disco E:.
Ponle un nombre identificativo, por ejemplo:
LUN-CLUSTER
Selecciona el tamaño de 600 GB y crea un iSCSI Target para HV01 y HV02.
Para autorizar los servidores, utiliza sus identificadores IQN, que puedes consultar en cada host con el iniciador iSCSI de Windows.
Importante: autoriza únicamente HV01 y HV02. Configura el acceso iSCSI por la interfaz de almacenamiento 192.168.30.60.
No inicialices todavía la LUN desde ambos hosts. La preparación del sistema de archivos se hará posteriormente desde un único nodo.
8.5. Crear la carpeta de perfiles SMB
En NAS01, crea:
text
F:\PerfilesRDS
Después:
1.	Abre Server Manager.
2.	Entra en File and Storage Services.
3.	Selecciona Shares.
4.	Pulsa Tasks.
5.	Selecciona New Share.
6.	Selecciona SMB Share – Quick.
7.	Selecciona el volumen F:.
8.	Escribe PerfilesRDS.
9.	Finaliza el asistente.
La ruta será:
text
\\NAS01\PerfilesRDS
Configura los permisos NTFS y SMB necesarios para los administradores y las cuentas de equipo RDS01 y RDS02. No concedas acceso general a todos los usuarios.
8.6. Configurar el DNS del NAS
En DC01, abre DNS Manager.
Crea un registro A:
Nombre	IP
nas01.ms.loc	192.168.30.60
Desactiva el registro DNS automático de las dos tarjetas de NAS01 y comprueba que el nombre no publica también la IP frontal.
9. Preparar HV01 y HV02
Ahora vamos a convertir los dos servidores en hosts Hyper-V.
Primero comprueba que VMware permite virtualización anidada.
Apaga HV01 y HV02 y entra en sus opciones de procesador. Si el procesador y VMware lo permiten, habilita la exposición de las extensiones de virtualización por hardware al sistema invitado.
No continúes si Hyper-V no puede arrancar correctamente una máquina de prueba.
9.1. Instalar Hyper-V
En HV01:
1.	Abre Server Manager.
2.	Selecciona Add Roles and Features.
3.	Selecciona Hyper-V.
4.	Marca las herramientas de administración.
5.	Instala.
6.	Reinicia.
Repite en HV02.
9.2. Instalar Failover Clustering
En ambos servidores:
1.	Abre Server Manager.
2.	Selecciona Add Roles and Features.
3.	En Features, busca Failover Clustering.
4.	Márcalo.
5.	Añade las herramientas de administración.
6.	Instala.
9.3. Crear los conmutadores virtuales
En HV01 y HV02 abre Hyper-V Manager.
Entra en Virtual Switch Manager.
Crea los siguientes conmutadores:
Nombre	Tipo	Adaptador
vSwitch-FRONT	External	VMnet2
vSwitch-STORAGE	External	VMnet4
Permite que el sistema operativo de administración comparta ambos adaptadores.
No crees un conmutador externo para SYNC.
Los nombres deben ser exactamente iguales en ambos hosts.
 
orbitcloudsolutions.at
9.4. Configurar el iniciador iSCSI
En HV01 y HV02:
1.	Abre el menú Inicio.
2.	Busca iSCSI Initiator.
3.	Acepta iniciar el servicio.
4.	En Discovery, selecciona Discover Portal.
5.	Introduce 192.168.30.60.
6.	En Targets, selecciona el destino creado en NAS01.
7.	Pulsa Connect.
8.	Activa la conexión persistente.
9.	Repite en el otro host.
Comprueba que ambos pueden ver la misma LUN.
10. Crear el clúster Hyper-V
Esta fase es especialmente importante.
Antes de crear el clúster, debes comprobar que:
•	HV01 y HV02 están unidos al dominio.
•	Ambos se comunican por las tres redes.
•	Los dos acceden a la misma LUN iSCSI.
•	Hyper-V funciona en ambos.
•	No hay errores de almacenamiento pendientes.
10.1. Validar el clúster
En HV01 abre Failover Cluster Manager.
Selecciona:
Validate Configuration
Añade HV01 y HV02.
Ejecuta las pruebas de validación apropiadas para el laboratorio y guarda el informe.
No ignores los errores de almacenamiento.
La virtualización anidada puede provocar advertencias y limitaciones que debes documentar con tu profesor.
10.2. Crear el clúster
Una vez validado:
1.	Abre Failover Cluster Manager.
2.	Selecciona Create Cluster.
3.	Añade HV01 y HV02.
4.	Introduce el nombre CLHV.
5.	Introduce la dirección 192.168.10.15.
6.	Finaliza.
El clúster debe aparecer como:
CLHV.ms.loc
10.3. Configurar el almacenamiento CSV
En el administrador del clúster:
1.	Entra en Storage.
2.	Selecciona Disks.
3.	Añade la LUN compartida.
4.	Comprueba que el disco está disponible.
5.	Conviértelo en Cluster Shared Volume.
El volumen debe aparecer en:
text
C:\ClusterStorage\
Las máquinas virtuales se guardarán dentro de ese volumen.
No formatees independientemente la LUN desde los dos hosts. El almacenamiento compartido debe tener un único sistema de archivos coordinado por el clúster.
11. Configurar el cuórum
El cuórum permite que el clúster determine qué nodo puede mantener los servicios cuando hay problemas de comunicación.
Vamos a utilizar un testigo de recurso compartido SMB en DC01.
11.1. Crear la carpeta en DC01
En DC01:
1. Crea la carpeta:
text
C:\Witness
2. Compártela como:
text
\\DC01\Witness
3. Configura los permisos SMB y NTFS para el objeto de equipo del clúster CLHV.
11.2. Configurar el testigo
En Failover Cluster Manager:
1.	Selecciona el clúster CLHV.
2.	Entra en More Actions.
3.	Selecciona Configure Cluster Quorum Settings.
4.	Selecciona Select the quorum witness.
5.	Selecciona Configure a file share witness.
6.	Introduce:
text
\\DC01\Witness
7. Finaliza.
Comprueba que el testigo aparece correctamente configurado.
12. Crear las siete máquinas virtuales de servicios
Ahora empieza la parte de Hyper-V.
En HV01 abre Hyper-V Manager.
Selecciona New → Virtual Machine.
Crea las siguientes máquinas:
Máquina	RAM	CPU	Host inicial
WEB01	4 GB	2	HV01
WEB02	4 GB	2	HV02
RDS01	4 GB	2	HV01
RDS02	4 GB	2	HV02
CB01	4 GB	2	HV01
CB02	4 GB	2	HV02
SQL01	4 GB	2	HV01
Configura los discos y las ubicaciones de las máquinas dentro del CSV.
Utiliza Windows Server 2025 Standard para las máquinas de servicios.
12.1. Conectar las redes
•	WEB01 y WEB02: vSwitch-FRONT.
•	RDS01 y RDS02: vSwitch-FRONT y vSwitch-STORAGE.
•	CB01, CB02 y SQL01: vSwitch-FRONT.
12.2. Configurar sus IP
Máquina	IP frontal
WEB01	192.168.10.21
WEB02	192.168.10.22
RDS01	192.168.10.31
RDS02	192.168.10.32
CB01	192.168.10.41
CB02	192.168.10.42
SQL01	192.168.10.50
Para las tarjetas STORAGE:
•	RDS01: 192.168.30.31
•	RDS02: 192.168.30.32
Utiliza como DNS frontal 192.168.10.10.
12.3. Añadir las máquinas al clúster
En Failover Cluster Manager:
1.	Selecciona Roles.
2.	Pulsa Configure Role.
3.	Selecciona Virtual Machine.
4.	Selecciona la máquina correspondiente.
5.	Finaliza.
Repite con las siete máquinas.
Comprueba que todas aparecen como roles del clúster.
13. Configurar la web redundante con IIS y NLB
Ahora vamos a hacer que dos servidores publiquen la misma web.
 
docs.sekoia.io
13.1. Instalar IIS
En WEB01 y WEB02:
1.	Abre Server Manager.
2.	Add Roles and Features.
3.	Selecciona Web Server IIS.
4.	Instala los servicios necesarios.
5.	Finaliza.
13.2. Crear una página diferente en cada servidor
En WEB01 abre:
text
C:\inetpub\wwwroot
Crea un archivo index.html:
HTML
Ajustar líneasCopiar códigoVista previa
<html>
<head>
<title>Web Alta Disponibilidad</title>
</head>
<body>
<h1>Servidor WEB01</h1>
<p>Web de alta disponibilidad</p>
</body>
</html>
En WEB02 crea otro archivo igual, pero cambia el nombre por WEB02.
Así podrás saber qué servidor responde.
13.3. Instalar NLB
En ambos servidores:
1.	Abre Server Manager.
2.	Add Roles and Features.
3.	Selecciona Features.
4.	Marca Network Load Balancing.
5.	Instala.
13.4. Configurar el clúster NLB
En WEB01 abre Network Load Balancing Manager.
Crea un nuevo clúster.
Configura:
•	IP de WEB01: 192.168.10.21
•	IP virtual: 192.168.10.100
•	Nombre DNS: webha.ms.loc
•	Puerto: TCP 80
•	Modo: Multiple Host
•	Afinidad: Single
Utiliza multicast según el diseño de la práctica y comprueba que VMware permite el paso del tráfico necesario.
Añade WEB02 con su dirección 192.168.10.22.
En DC01 crea el registro DNS:
Nombre	IP
webha.ms.loc	192.168.10.100
13.5. Comprobar la web
Desde Win11-1 abre el navegador:
text
http://webha.ms.loc
Comprueba que puedes acceder a la página.
Prueba también las direcciones individuales:
text
http://192.168.10.21
http://192.168.10.22
Debes identificar WEB01 y WEB02.
14. Configurar Escritorio remoto (RDS)
Esta parte es más larga porque incluye varios servicios.
 
escde.net
14.1. Preparar los perfiles UPD
En NAS01 ya tienes:
text
\\NAS01\PerfilesRDS
Comprueba que RDS01 y RDS02 pueden acceder a esa carpeta por la red STORAGE.
Configura los permisos necesarios para que los servicios RDS puedan crear y utilizar los discos de perfil.
Los UPD permiten que los usuarios mantengan sus perfiles aunque se conecten a diferentes servidores de sesiones.
14.2. Instalar SQL Server
En SQL01:
1.	Instala SQL Server 2022 Developer.
2.	Instala las herramientas de administración.
3.	Configura el acceso desde CB01 y CB02.
4.	Crea una base de datos compartida para Connection Broker.
Utiliza una configuración compatible con la versión de Windows Server y RDS.
14.3. Configurar CB01
En CB01:
1.	Abre Server Manager.
2.	Entra en Remote Desktop Services.
3.	Crea una implementación de Escritorio basada en sesiones.
4.	Configura RD Connection Broker.
5.	Configura RD Web Access.
6.	Añade RDS01 como RD Session Host.
14.4. Añadir CB02
Configura CB02 como segundo RD Connection Broker.
Después:
1.	Configura la alta disponibilidad del bróker.
2.	Selecciona la base de datos de SQL01.
3.	Configura el nombre común:
text
rdsha.ms.loc
4. Comprueba la conexión entre los dos brókeres.
En DC01 crea dos registros DNS A:
Nombre	IP
rdsha.ms.loc	192.168.10.41
rdsha.ms.loc	192.168.10.42
El DNS round robin distribuye las consultas, pero no comprueba si los brókeres están funcionando.
14.5. Crear la colección AulaRDS
En Server Manager:
1.	Entra en Remote Desktop Services.
2.	Selecciona Collections.
3.	Crea una colección.
4.	Ponle el nombre AulaRDS.
5.	Añade RDS01 y RDS02.
6.	Añade los usuarios autorizados.
7.	Configura User Profile Disks.
8.	Selecciona la carpeta de perfiles SMB.
14.6. Preparar Win11-1
Desde Win11-1:
1.	Abre el navegador.
2.	Accede al portal RD Web Access de CB01.
3.	Inicia sesión con uno de los usuarios de prueba.
4.	Descarga el archivo RDP de AulaRDS.
5.	Guarda el archivo.
Utiliza ese mismo archivo durante las pruebas de conexión.
15. Configurar el cliente Win11-1
Antes de las pruebas finales se comprueba que Win11-1:
•	Está unido al dominio ms.loc.
•	Tiene como DNS 192.168.10.10.
•	Accede a webha.ms.loc.
•	Accede al portal RD Web Access.
•	Puede iniciar sesiones RDP.
•	No tiene acceso directo a las redes SYNC y STORAGE.
16. Realizar las pruebas de la práctica
Esta es la parte que demuestra que has conseguido el objetivo.
No hagas varios fallos a la vez. Restaura el estado inicial después de cada prueba.
Pruebas de infraestructura
Prueba	Qué debes hacer
I1	Comprobar redes, DNS, CSV, iSCSI y SMB
I2	Migrar una VM en ejecución entre HV01 y HV02
I3	Apagar abruptamente la VM VMware HV01 y comprobar el reinicio de sus VMs en HV02. Repetir al revés
I4	Restaurar los hosts y comprobar el clúster
Para I2, utiliza Live Migration desde Failover Cluster Manager y comprueba que la VM no se reinicia.
Para I3, comprueba que el otro host reinicia las máquinas virtuales. Es normal que exista una interrupción mientras arrancan.
Pruebas web
Prueba	Qué debes hacer
W1	Comprobar WEB01, WEB02 y la VIP
W2	Desconectar la NIC de WEB01 y comprobar la web
W3	Restaurar WEB01 y repetir con WEB02
W4	Detener IIS en un nodo y observar qué sucede
Recuerda que NLB no comprueba automáticamente si IIS está funcionando.
Pruebas RDS
Prueba	Qué debes hacer
R1	Conectar dos usuarios a AulaRDS
R2	Detener Connection Broker en CB01 y después en CB02
R3	Guardar archivos y personalizaciones y comprobar la persistencia del perfil
R4	Detener administrativamente un RDS y comprobar el acceso al otro
Prueba de dependencias
L1: detener SQL01 y NAS01 por separado, guardando antes los datos y cerrando las sesiones.
Comprueba las consecuencias:
•	Si falla NAS01, se pierde el acceso al almacenamiento iSCSI y a los perfiles.
•	Si falla SQL01, puede dejar de funcionar la base compartida de los brókeres.
•	Si falla DC01, pueden producirse problemas de autenticación y DNS.
•	Si falla el equipo físico, se pierde todo el laboratorio.
17. Preparar la memoria que debes entregar
Te recomiendo organizar el documento así:
1.	Portada.
2.	Objetivos del proyecto.
3.	Recursos utilizados.
4.	Esquema de VMware.
5.	Configuración de las tres redes.
6.	Configuración de DC01 y dominio.
7.	Configuración de NAS01.
8.	Configuración de Hyper-V.
9.	Configuración del clúster y CSV.
10.	Configuración de IIS y NLB.
11.	Configuración de RDS.
12.	Pruebas I1-I4.
13.	Pruebas W1-W4.
14.	Pruebas R1-R4.
15.	Prueba L1.
16.	Conclusiones y limitaciones.
Para cada prueba utiliza esta tabla:
Campo	Contenido
Identificador	I1, I2, W1...
Acción	Qué has realizado
Resultado esperado	Qué debería suceder
Resultado obtenido	Qué ha sucedido realmente
Tiempo	Interrupción medida
Evidencia	Captura de pantalla
18. Diferencias que debes explicar en las conclusiones
Es importante que no confundas estos conceptos:
Concepto	Qué significa
Balanceo NLB	Distribuye conexiones entre servidores
Live Migration	Mueve una VM en ejecución sin reiniciarla
Failover	Reinicia una VM en otro host después de un fallo
Almacenamiento compartido	Permite que ambos hosts accedan a los mismos discos
Copia de seguridad	Permite recuperar datos de una copia guardada
El proyecto no proporciona alta disponibilidad absoluta: NAS01, DC01 y SQL01 siguen siendo puntos únicos de fallo.
Vamos a hacerlo de verdad, paso a paso
No te recomiendo intentar configurar todo el mismo día. Vamos a trabajar por etapas y no avanzaremos hasta comprobar que la anterior funciona.
Progreso del proyecto
0/20
Etapa 1: VMware, redes y máquinas principales
Crear VMnet2, VMnet3 y VMnet4
Crear HV01 y HV02
Crear DC01, NAS01 y Win11-1
Configurar las tarjetas de red e IP
Etapa 2: Dominio y almacenamiento
Crear el dominio ms.loc
Unir los equipos al dominio
Configurar NAS01
Crear iSCSI y SMB
Etapa 3: Hyper-V y clúster
Instalar Hyper-V
Instalar Failover Clustering
Validar HV01 y HV02
Crear CLHV, CSV y cuórum
Etapa 4: Máquinas y web
Crear las siete VMs
Configurar IIS
Configurar NLB
Probar webha.ms.loc
Etapa 5: RDS y pruebas
Configurar SQL y los brókeres
Crear AulaRDS y UPD
Preparar Win11-1





Proyecto de alta disponibilidad con VMware y Hyper-V: guía paso a paso
Vamos a desarrollar el proyecto desde cero, como si estuviéramos delante del ordenador haciendo la práctica juntos.
Te voy a explicar:
•	Qué tienes que crear.
•	Dónde tienes que entrar en VMware y Windows Server.
•	Qué configuración debes poner.
•	Qué comandos puedes utilizar.
•	Cómo comprobar que funciona.
•	Qué capturas debes guardar para la memoria.
Importante: no vamos a configurar las 12 fases de golpe. Primero montaremos la infraestructura y comprobaremos que funciona. Después construiremos el clúster y finalmente los servicios web y RDS.
1. Entender qué vamos a construir
Primero tienes que entender la arquitectura.
Vas a tener cinco máquinas virtuales directamente en VMware:
Máquinas principales en VMware
HV01
Windows Server 2025
Hyper-V + Clúster
HV02
Windows Server 2025
Hyper-V + Clúster
DC01
Active Directory + DNS
NAS01
iSCSI + SMB
Win11-1
Cliente de pruebas y acceso web/RDS
Dentro de HV01 y HV02 estarán las siete máquinas del proyecto:
WEB01
IIS + NLB
WEB02
IIS + NLB
RDS01
Sesiones RDS
RDS02
Sesiones RDS
CB01
Broker + RD Web
CB02
Broker HA
SQL01
Base de datos RDS
La idea es que HV01 y HV02 compartan el almacenamiento de NAS01. Así, si uno falla, el otro puede arrancar las máquinas virtuales que estaban ejecutándose en él.
2. Preparar el equipo físico
Antes de empezar, comprueba que tu ordenador tiene recursos suficientes.
Recurso	Orientación
RAM física	96 GB
Espacio SSD libre	700 GB
VMware	Workstation compatible
CPU	Virtualización por hardware
ISOs	Windows Server 2025 y Windows 11
Muy importante: tu procesador y VMware deben permitir virtualización anidada. No desactives protecciones de Windows para forzarla.
3. Crear las redes en VMware
Esta es la primera tarea práctica.
Abre VMware Workstation.
1.	Entra en Edit.
2.	Selecciona Virtual Network Editor.
3.	Pulsa Change Settings si necesitas permisos de administrador.
4.	Crea o configura estas tres redes.
VMnet2 – FRONTAL
192.168.10.0/24
•	Tipo: Host-only.
•	DHCP: desactivado.
•	Uso: usuarios, dominio, web y RDS.
VMnet3 – SYNC
192.168.20.0/24
•	Tipo: Host-only.
•	DHCP: desactivado.
•	Uso: comunicación entre HV01 y HV02.
VMnet4 – STORAGE
192.168.30.0/24
•	Tipo: Host-only.
•	DHCP: desactivado.
•	Uso: iSCSI y almacenamiento SMB.
No configures puertas de enlace en SYNC ni STORAGE.
 
adam-munger.medium.com
Comprobación: deben aparecer las tres redes y ninguna debe tener DHCP activado.
Guarda una captura para la memoria.
4. Crear las cinco máquinas principales
Ahora crea las máquinas virtuales directamente en VMware.
Pulsa File → New Virtual Machine.
Elige:
1.	Typical.
2.	Installer disc image file (ISO).
3.	Selecciona la ISO correspondiente.
4.	Pon el nombre de la máquina.
5.	Selecciona el almacenamiento.
6.	Ajusta procesadores y memoria.
7.	Finaliza.
Repite el proceso para estas cinco máquinas:
Máquina	RAM	CPU	Adaptadores
HV01	36 GB	8	3
HV02	36 GB	8	3
DC01	4 GB	2	1
NAS01	4 GB	2	2
Win11-1	4 GB	2	1
Los discos de datos de NAS01 se añadirán por separado. La memoria indicada es orientativa y debes vigilar el consumo real.
Configurar las tarjetas de red:
•	HV01: VMnet2, VMnet3 y VMnet4.
•	HV02: VMnet2, VMnet3 y VMnet4.
•	DC01: VMnet2.
•	NAS01: VMnet2 y VMnet4.
•	Win11-1: VMnet2.
 
sysnettechsolutions.com
5. Configurar las direcciones IP
Cuando hayas instalado Windows Server en las máquinas, configura sus direcciones IP.
Esta es la tabla que debes seguir:
Máquina	Dirección IP
DC01	192.168.10.10
HV01 frontal	192.168.10.11
HV01 SYNC	192.168.20.11
HV01 STORAGE	192.168.30.11
HV02 frontal	192.168.10.12
HV02 SYNC	192.168.20.12
HV02 STORAGE	192.168.30.12
NAS01 frontal	192.168.10.60
NAS01 STORAGE	192.168.30.60
Win11-1	192.168.10.70
En cada Windows:
1.	Abre Panel de control.
2.	Entra en Centro de redes y recursos compartidos.
3.	Selecciona Cambiar configuración del adaptador.
4.	Haz clic derecho en Ethernet.
5.	Propiedades.
6.	Selecciona Protocolo de Internet versión 4 (TCP/IPv4).
7.	Pulsa Propiedades.
8.	Introduce la IP correspondiente.
En la red frontal, utiliza:
•	Máscara: 255.255.255.0
•	DNS: 192.168.10.10
No pongas puerta de enlace en las tarjetas SYNC y STORAGE.
6. Configurar DC01 y crear el dominio
DC01 será el controlador de dominio.
Su nombre de dominio será:
ms.loc
Primero configura la IP de DC01: 192.168.10.10.
Después:
1.	Abre Server Manager.
2.	Selecciona Add Roles and Features.
3.	Selecciona Role-based installation.
4.	Selecciona DC01.
5.	Marca Active Directory Domain Services.
6.	Añade las características necesarias.
7.	Instala.
8.	Al terminar, pulsa la notificación de Server Manager.
9.	Selecciona Promote this server to a domain controller.
10.	Selecciona Add a new forest.
11.	Escribe ms.loc.
12.	Configura la contraseña de recuperación DSRM.
13.	Continúa con las opciones predeterminadas compatibles.
14.	Instala y reinicia.
 
techlensfocus.com
Después instala DNS si no quedó instalado automáticamente.
Comprueba que el dominio funciona.
Abre PowerShell:
powershell
ipconfig /all
nslookup ms.loc
7. Unir los servidores al dominio
Ahora debes unir HV01, HV02 y NAS01 al dominio ms.loc.
En cada máquina:
1.	Abre Server Manager.
2.	Entra en Local Server.
3.	Pulsa sobre el nombre del equipo o grupo de trabajo.
4.	Pulsa Change.
5.	Selecciona Domain.
6.	Escribe ms.loc.
7.	Introduce las credenciales de una cuenta autorizada.
8.	Reinicia.
Win11-1 también deberá unirse al dominio.
Resultado esperado: todas las máquinas deben aparecer dentro del dominio ms.loc.
8. Configurar NAS01: almacenamiento iSCSI y SMB
Ahora vamos a preparar NAS01. Esta máquina es muy importante porque será el almacenamiento compartido de los dos Hyper-V.
NAS01 tendrá dos funciones:
•	iSCSI: proporcionará el disco compartido donde guardaremos las siete máquinas virtuales.
•	SMB: proporcionará la carpeta donde guardaremos los perfiles de Escritorio remoto.
 
server-world.info
8.1. Añadir los discos de NAS01 en VMware
Apaga NAS01.
1.	Selecciona NAS01 en VMware.
2.	Entra en Edit virtual machine settings.
3.	Pulsa Add.
4.	Selecciona Hard Disk.
5.	Selecciona SCSI.
6.	Crea un disco nuevo para almacenamiento.
7.	Asigna 600 GB para iSCSI.
8.	Repite el proceso para crear otro disco de 50 GB para perfiles.
9.	Enciende NAS01.
Es recomendable utilizar discos independientes para separar los datos.
8.2. Inicializar los discos en Windows Server
Dentro de NAS01:
1.	Pulsa Windows + R.
2.	Escribe:
text
diskmgmt.msc
3.	Pulsa Enter.
4.	Identifica los dos discos nuevos.
5.	Inicialízalos como GPT.
6.	En el disco de 600 GB crea un volumen NTFS.
7.	Asígnale una letra, por ejemplo E:.
8.	En el disco de 50 GB crea otro volumen NTFS.
9.	Asígnale F:.
El resultado será:
Disco	Letra	Uso
600 GB	E:	LUN iSCSI
50 GB	F:	Perfiles RDS
8.3. Instalar iSCSI Target Server
En NAS01:
1.	Abre Server Manager.
2.	Pulsa Manage.
3.	Selecciona Add Roles and Features.
4.	Selecciona Role-based installation.
5.	Selecciona NAS01.
6.	Busca File and Storage Services.
7.	Abre File and iSCSI Services.
8.	Marca iSCSI Target Server.
9.	Pulsa Next.
10.	Instala.
8.4. Crear el destino iSCSI
Abre:
Server Manager → File and Storage Services → iSCSI
Crea un nuevo Virtual Disk utilizando el disco E:.
Ponle un nombre identificativo, por ejemplo:
LUN-CLUSTER
Selecciona el tamaño de 600 GB y crea un iSCSI Target para HV01 y HV02.
Para autorizar los servidores, utiliza sus identificadores IQN, que puedes consultar en cada host con el iniciador iSCSI de Windows.
Importante: autoriza únicamente HV01 y HV02. Configura el acceso iSCSI por la interfaz de almacenamiento 192.168.30.60.
No inicialices todavía la LUN desde ambos hosts. La preparación del sistema de archivos se hará posteriormente desde un único nodo.
8.5. Crear la carpeta de perfiles SMB
En NAS01, crea:
text
F:\PerfilesRDS
Después:
1.	Abre Server Manager.
2.	Entra en File and Storage Services.
3.	Selecciona Shares.
4.	Pulsa Tasks.
5.	Selecciona New Share.
6.	Selecciona SMB Share – Quick.
7.	Selecciona el volumen F:.
8.	Escribe PerfilesRDS.
9.	Finaliza el asistente.
La ruta será:
text
\\NAS01\PerfilesRDS
Configura los permisos NTFS y SMB necesarios para los administradores y las cuentas de equipo RDS01 y RDS02. No concedas acceso general a todos los usuarios.
8.6. Configurar el DNS del NAS
En DC01, abre DNS Manager.
Crea un registro A:
Nombre	IP
nas01.ms.loc	192.168.30.60
Desactiva el registro DNS automático de las dos tarjetas de NAS01 y comprueba que el nombre no publica también la IP frontal.
9. Preparar HV01 y HV02
Ahora vamos a convertir los dos servidores en hosts Hyper-V.
Primero comprueba que VMware permite virtualización anidada.
Apaga HV01 y HV02 y entra en sus opciones de procesador. Si el procesador y VMware lo permiten, habilita la exposición de las extensiones de virtualización por hardware al sistema invitado.
No continúes si Hyper-V no puede arrancar correctamente una máquina de prueba.
9.1. Instalar Hyper-V
En HV01:
1.	Abre Server Manager.
2.	Selecciona Add Roles and Features.
3.	Selecciona Hyper-V.
4.	Marca las herramientas de administración.
5.	Instala.
6.	Reinicia.
Repite en HV02.
9.2. Instalar Failover Clustering
En ambos servidores:
1.	Abre Server Manager.
2.	Selecciona Add Roles and Features.
3.	En Features, busca Failover Clustering.
4.	Márcalo.
5.	Añade las herramientas de administración.
6.	Instala.
9.3. Crear los conmutadores virtuales
En HV01 y HV02 abre Hyper-V Manager.
Entra en Virtual Switch Manager.
Crea los siguientes conmutadores:
Nombre	Tipo	Adaptador
vSwitch-FRONT	External	VMnet2
vSwitch-STORAGE	External	VMnet4
Permite que el sistema operativo de administración comparta ambos adaptadores.
No crees un conmutador externo para SYNC.
Los nombres deben ser exactamente iguales en ambos hosts.
 
orbitcloudsolutions.at
9.4. Configurar el iniciador iSCSI
En HV01 y HV02:
1.	Abre el menú Inicio.
2.	Busca iSCSI Initiator.
3.	Acepta iniciar el servicio.
4.	En Discovery, selecciona Discover Portal.
5.	Introduce 192.168.30.60.
6.	En Targets, selecciona el destino creado en NAS01.
7.	Pulsa Connect.
8.	Activa la conexión persistente.
9.	Repite en el otro host.
Comprueba que ambos pueden ver la misma LUN.
10. Crear el clúster Hyper-V
Esta fase es especialmente importante.
Antes de crear el clúster, debes comprobar que:
•	HV01 y HV02 están unidos al dominio.
•	Ambos se comunican por las tres redes.
•	Los dos acceden a la misma LUN iSCSI.
•	Hyper-V funciona en ambos.
•	No hay errores de almacenamiento pendientes.
10.1. Validar el clúster
En HV01 abre Failover Cluster Manager.
Selecciona:
Validate Configuration
Añade HV01 y HV02.
Ejecuta las pruebas de validación apropiadas para el laboratorio y guarda el informe.
No ignores los errores de almacenamiento.
La virtualización anidada puede provocar advertencias y limitaciones que debes documentar con tu profesor.
10.2. Crear el clúster
Una vez validado:
1.	Abre Failover Cluster Manager.
2.	Selecciona Create Cluster.
3.	Añade HV01 y HV02.
4.	Introduce el nombre CLHV.
5.	Introduce la dirección 192.168.10.15.
6.	Finaliza.
El clúster debe aparecer como:
CLHV.ms.loc
10.3. Configurar el almacenamiento CSV
En el administrador del clúster:
1.	Entra en Storage.
2.	Selecciona Disks.
3.	Añade la LUN compartida.
4.	Comprueba que el disco está disponible.
5.	Conviértelo en Cluster Shared Volume.
El volumen debe aparecer en:
text
C:\ClusterStorage\
Las máquinas virtuales se guardarán dentro de ese volumen.
No formatees independientemente la LUN desde los dos hosts. El almacenamiento compartido debe tener un único sistema de archivos coordinado por el clúster.
11. Configurar el cuórum
El cuórum permite que el clúster determine qué nodo puede mantener los servicios cuando hay problemas de comunicación.
Vamos a utilizar un testigo de recurso compartido SMB en DC01.
11.1. Crear la carpeta en DC01
En DC01:
1. Crea la carpeta:
text
C:\Witness
2. Compártela como:
text
\\DC01\Witness
3. Configura los permisos SMB y NTFS para el objeto de equipo del clúster CLHV.
11.2. Configurar el testigo
En Failover Cluster Manager:
1.	Selecciona el clúster CLHV.
2.	Entra en More Actions.
3.	Selecciona Configure Cluster Quorum Settings.
4.	Selecciona Select the quorum witness.
5.	Selecciona Configure a file share witness.
6.	Introduce:
text
\\DC01\Witness
7. Finaliza.
Comprueba que el testigo aparece correctamente configurado.
12. Crear las siete máquinas virtuales de servicios
Ahora empieza la parte de Hyper-V.
En HV01 abre Hyper-V Manager.
Selecciona New → Virtual Machine.
Crea las siguientes máquinas:
Máquina	RAM	CPU	Host inicial
WEB01	4 GB	2	HV01
WEB02	4 GB	2	HV02
RDS01	4 GB	2	HV01
RDS02	4 GB	2	HV02
CB01	4 GB	2	HV01
CB02	4 GB	2	HV02
SQL01	4 GB	2	HV01
Configura los discos y las ubicaciones de las máquinas dentro del CSV.
Utiliza Windows Server 2025 Standard para las máquinas de servicios.
12.1. Conectar las redes
•	WEB01 y WEB02: vSwitch-FRONT.
•	RDS01 y RDS02: vSwitch-FRONT y vSwitch-STORAGE.
•	CB01, CB02 y SQL01: vSwitch-FRONT.
12.2. Configurar sus IP
Máquina	IP frontal
WEB01	192.168.10.21
WEB02	192.168.10.22
RDS01	192.168.10.31
RDS02	192.168.10.32
CB01	192.168.10.41
CB02	192.168.10.42
SQL01	192.168.10.50
Para las tarjetas STORAGE:
•	RDS01: 192.168.30.31
•	RDS02: 192.168.30.32
Utiliza como DNS frontal 192.168.10.10.
12.3. Añadir las máquinas al clúster
En Failover Cluster Manager:
1.	Selecciona Roles.
2.	Pulsa Configure Role.
3.	Selecciona Virtual Machine.
4.	Selecciona la máquina correspondiente.
5.	Finaliza.
Repite con las siete máquinas.
Comprueba que todas aparecen como roles del clúster.
13. Configurar la web redundante con IIS y NLB
Ahora vamos a hacer que dos servidores publiquen la misma web.
 
docs.sekoia.io
13.1. Instalar IIS
En WEB01 y WEB02:
1.	Abre Server Manager.
2.	Add Roles and Features.
3.	Selecciona Web Server IIS.
4.	Instala los servicios necesarios.
5.	Finaliza.
13.2. Crear una página diferente en cada servidor
En WEB01 abre:
text
C:\inetpub\wwwroot
Crea un archivo index.html:
HTML
Ajustar líneasCopiar códigoVista previa
<html>
<head>
<title>Web Alta Disponibilidad</title>
</head>
<body>
<h1>Servidor WEB01</h1>
<p>Web de alta disponibilidad</p>
</body>
</html>
En WEB02 crea otro archivo igual, pero cambia el nombre por WEB02.
Así podrás saber qué servidor responde.
13.3. Instalar NLB
En ambos servidores:
1.	Abre Server Manager.
2.	Add Roles and Features.
3.	Selecciona Features.
4.	Marca Network Load Balancing.
5.	Instala.
13.4. Configurar el clúster NLB
En WEB01 abre Network Load Balancing Manager.
Crea un nuevo clúster.
Configura:
•	IP de WEB01: 192.168.10.21
•	IP virtual: 192.168.10.100
•	Nombre DNS: webha.ms.loc
•	Puerto: TCP 80
•	Modo: Multiple Host
•	Afinidad: Single
Utiliza multicast según el diseño de la práctica y comprueba que VMware permite el paso del tráfico necesario.
Añade WEB02 con su dirección 192.168.10.22.
En DC01 crea el registro DNS:
Nombre	IP
webha.ms.loc	192.168.10.100
13.5. Comprobar la web
Desde Win11-1 abre el navegador:
text
http://webha.ms.loc
Comprueba que puedes acceder a la página.
Prueba también las direcciones individuales:
text
http://192.168.10.21
http://192.168.10.22
Debes identificar WEB01 y WEB02.
14. Configurar Escritorio remoto (RDS)
Esta parte es más larga porque incluye varios servicios.
 
escde.net
14.1. Preparar los perfiles UPD
En NAS01 ya tienes:
text
\\NAS01\PerfilesRDS
Comprueba que RDS01 y RDS02 pueden acceder a esa carpeta por la red STORAGE.
Configura los permisos necesarios para que los servicios RDS puedan crear y utilizar los discos de perfil.
Los UPD permiten que los usuarios mantengan sus perfiles aunque se conecten a diferentes servidores de sesiones.
14.2. Instalar SQL Server
En SQL01:
1.	Instala SQL Server 2022 Developer.
2.	Instala las herramientas de administración.
3.	Configura el acceso desde CB01 y CB02.
4.	Crea una base de datos compartida para Connection Broker.
Utiliza una configuración compatible con la versión de Windows Server y RDS.
14.3. Configurar CB01
En CB01:
1.	Abre Server Manager.
2.	Entra en Remote Desktop Services.
3.	Crea una implementación de Escritorio basada en sesiones.
4.	Configura RD Connection Broker.
5.	Configura RD Web Access.
6.	Añade RDS01 como RD Session Host.
14.4. Añadir CB02
Configura CB02 como segundo RD Connection Broker.
Después:
1.	Configura la alta disponibilidad del bróker.
2.	Selecciona la base de datos de SQL01.
3.	Configura el nombre común:
text
rdsha.ms.loc
4. Comprueba la conexión entre los dos brókeres.
En DC01 crea dos registros DNS A:
Nombre	IP
rdsha.ms.loc	192.168.10.41
rdsha.ms.loc	192.168.10.42
El DNS round robin distribuye las consultas, pero no comprueba si los brókeres están funcionando.
14.5. Crear la colección AulaRDS
En Server Manager:
1.	Entra en Remote Desktop Services.
2.	Selecciona Collections.
3.	Crea una colección.
4.	Ponle el nombre AulaRDS.
5.	Añade RDS01 y RDS02.
6.	Añade los usuarios autorizados.
7.	Configura User Profile Disks.
8.	Selecciona la carpeta de perfiles SMB.
14.6. Preparar Win11-1
Desde Win11-1:
1.	Abre el navegador.
2.	Accede al portal RD Web Access de CB01.
3.	Inicia sesión con uno de los usuarios de prueba.
4.	Descarga el archivo RDP de AulaRDS.
5.	Guarda el archivo.
Utiliza ese mismo archivo durante las pruebas de conexión.
15. Configurar el cliente Win11-1
Antes de las pruebas finales comprueba que Win11-1:
•	Está unido al dominio ms.loc.
•	Tiene como DNS 192.168.10.10.
•	Accede a webha.ms.loc.
•	Accede al portal RD Web Access.
•	Puede iniciar sesiones RDP.
•	No tiene acceso directo a las redes SYNC y STORAGE.
16. Realizar las pruebas de la práctica
Esta es la parte que demuestra que has conseguido el objetivo.
No hagas varios fallos a la vez. Restaura el estado inicial después de cada prueba.
Pruebas de infraestructura
Prueba	Qué debes hacer
I1	Comprobar redes, DNS, CSV, iSCSI y SMB
I2	Migrar una VM en ejecución entre HV01 y HV02
I3	Apagar abruptamente la VM VMware HV01 y comprobar el reinicio de sus VMs en HV02. Repetir al revés
I4	Restaurar los hosts y comprobar el clúster
Para I2, utiliza Live Migration desde Failover Cluster Manager y comprueba que la VM no se reinicia.
Para I3, comprueba que el otro host reinicia las máquinas virtuales. Es normal que exista una interrupción mientras arrancan.
Pruebas web
Prueba	Qué debes hacer
W1	Comprobar WEB01, WEB02 y la VIP
W2	Desconectar la NIC de WEB01 y comprobar la web
W3	Restaurar WEB01 y repetir con WEB02
W4	Detener IIS en un nodo y observar qué sucede
Recuerda que NLB no comprueba automáticamente si IIS está funcionando.
Pruebas RDS
Prueba	Qué debes hacer
R1	Conectar dos usuarios a AulaRDS
R2	Detener Connection Broker en CB01 y después en CB02
R3	Guardar archivos y personalizaciones y comprobar la persistencia del perfil
R4	Detener administrativamente un RDS y comprobar el acceso al otro
Prueba de dependencias
L1: detener SQL01 y NAS01 por separado, guardando antes los datos y cerrando las sesiones.
Comprueba las consecuencias:
•	Si falla NAS01, se pierde el acceso al almacenamiento iSCSI y a los perfiles.
•	Si falla SQL01, puede dejar de funcionar la base compartida de los brókeres.
•	Si falla DC01, pueden producirse problemas de autenticación y DNS.
•	Si falla el equipo físico, se pierde todo el laboratorio.
17. Preparar la memoria que debes entregar
Te recomiendo organizar el documento así:
1.	Portada.
2.	Objetivos del proyecto.
3.	Recursos utilizados.
4.	Esquema de VMware.
5.	Configuración de las tres redes.
6.	Configuración de DC01 y dominio.
7.	Configuración de NAS01.
8.	Configuración de Hyper-V.
9.	Configuración del clúster y CSV.
10.	Configuración de IIS y NLB.
11.	Configuración de RDS.
12.	Pruebas I1-I4.
13.	Pruebas W1-W4.
14.	Pruebas R1-R4.
15.	Prueba L1.
16.	Conclusiones y limitaciones.
Para cada prueba utiliza esta tabla:
Campo	Contenido
Identificador	I1, I2, W1...
Acción	Qué has realizado
Resultado esperado	Qué debería suceder
Resultado obtenido	Qué ha sucedido realmente
Tiempo	Interrupción medida
Evidencia	Captura de pantalla
18. Diferencias que debes explicar en las conclusiones
Es importante que no confundas estos conceptos:
Concepto	Qué significa
Balanceo NLB	Distribuye conexiones entre servidores
Live Migration	Mueve una VM en ejecución sin reiniciarla
Failover	Reinicia una VM en otro host después de un fallo
Almacenamiento compartido	Permite que ambos hosts accedan a los mismos discos
Copia de seguridad	Permite recuperar datos de una copia guardada
El proyecto no proporciona alta disponibilidad absoluta: NAS01, DC01 y SQL01 siguen siendo puntos únicos de fallo.


Vamos a hacerlo de verdad, paso a paso
No te recomiendo intentar configurar todo el mismo día. Vamos a trabajar por etapas y no avanzaremos hasta comprobar que la anterior funciona.
Progreso del proyecto
0/20
Etapa 1: VMware, redes y máquinas principales
Crear VMnet2, VMnet3 y VMnet4
Crear HV01 y HV02
Crear DC01, NAS01 y Win11-1
Configurar las tarjetas de red e IP
Etapa 2: Dominio y almacenamiento
Crear el dominio ms.loc
Unir los equipos al dominio
Configurar NAS01
Crear iSCSI y SMB
Etapa 3: Hyper-V y clúster
Instalar Hyper-V
Instalar Failover Clustering
Validar HV01 y HV02
Crear CLHV, CSV y cuórum
Etapa 4: Máquinas y web
Crear las siete VMs
Configurar IIS
Configurar NLB
Probar webha.ms.loc
Etapa 5: RDS y pruebas
Configurar SQL y los brókeres
Crear AulaRDS y UPD
Preparar Win11-1









Manual de instalación: laboratorio de alta disponibilidad con Hyper-V y Windows 11
Guía práctica paso a paso Windows 11 + Hyper-V
Objetivo: construir una versión adaptada del proyecto de alta disponibilidad utilizando un único ordenador físico con Windows 11, manteniendo VBS, Integridad de memoria y Credential Guard activados.
Antes de empezar, hay una decisión técnica importante: vamos a instalar las máquinas virtuales directamente en Hyper-V, sin depender de VMware ni de que funcione la virtualización anidada.
Esto nos permitirá practicar Active Directory, DNS, iSCSI, IIS, NLB y RDS. Sin embargo, hay pruebas del proyecto original que no podremos acreditar como alta disponibilidad real.
1. Arquitectura que vamos a construir
ORDENADOR FÍSICO Windows 11 Pro + Hyper-V + VBS
Protecciones activadas
Hipervisor Hyper-V
DC01
AD DS + DNS
192.168.10.10
NAS01
iSCSI + SMB
192.168.10.60
WEB01
IIS + NLB
192.168.10.21
WEB02
IIS + NLB
192.168.10.22
RDS01
Sesiones RDS
192.168.10.31
RDS02
Sesiones RDS
192.168.10.32
CB01
Broker + RD Web
192.168.10.41
CB02
Broker HA
192.168.10.42
SQL01
SQL Server
192.168.10.50
Win11-1
Cliente de pruebas
192.168.10.70
Cambio respecto al enunciado original: no tendremos HV01 y HV02 como dos hipervisores independientes. Las diez máquinas anteriores serán máquinas virtuales directamente en el Hyper-V físico.
Esto es importante porque un único ordenador físico sigue siendo un único punto de fallo. Si se apaga o se avería, se detiene todo el laboratorio.
Además, Microsoft indica expresamente que la virtualización anidada no es adecuada para Windows Server Failover Clustering. No vamos a presentar una simulación como si fuera un clúster real. 
 
Microsoft Learn
+1
2. Imágenes de referencia
Estas imágenes sirven para reconocer las ventanas que encontrarás durante la instalación.
 
Administrador de Hyper-V
Gestión de las máquinas virtuales.
 
Administrador de conmutadores
Creación de las tres redes.
 
Administrador del servidor
Instalación de roles y características.
 
Active Directory
Administración del dominio ms.loc.
3. Manual de instalación completo
Redacción
PROYECTO DE ALTA DISPONIBILIDAD
Manual de instalación y configuración paso a paso
Plataforma: Windows 11 Pro + Hyper-V
Sistemas invitados: Windows Server 2025 y Windows 11
Dominio: ms.loc
Red frontal: 192.168.10.0/24
Virtualización basada en seguridad: VBS activada
________________________________________
FASE 1. PREPARAR EL ORDENADOR FÍSICO
Paso 1.1. Comprobar los recursos
En Windows 11:
1.	Pulsa Ctrl + Shift + Esc.
2.	Entra en Rendimiento.
3.	Comprueba la memoria RAM y el procesador.
4.	Abre Este equipo y comprueba el espacio libre.
Recursos orientativos:
Recurso	Recomendación
RAM	32 GB como punto de partida reducido
RAM recomendable	48-64 GB
SSD libre	250 GB como mínimo orientativo
Procesador	Intel con VT-x y SLAT
Sistema físico	Windows 11 Pro
Con menos memoria habrá que ejecutar las máquinas por turnos.
Paso 1.2. Comprobar VBS
Pulsa Windows + R y escribe:
text
msinfo32
Comprueba que Seguridad basada en virtualización aparece en ejecución.
No desactives:
•	VBS.
•	Integridad de memoria.
•	Credential Guard.
•	Secure Boot.
Paso 1.3. Instalar Hyper-V
Abre PowerShell como administrador y ejecuta:
powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
Reinicia el ordenador cuando termine.
Comprueba la instalación:
powershell
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V
Debe aparecer como Enabled.
Abre el menú Inicio y busca:
text
Administrador de Hyper-V
________________________________________
FASE 2. DESCARGAR LOS SISTEMAS OPERATIVOS
Paso 2.1. Descargar Windows Server 2025
Descarga la ISO oficial:
https://www.microsoft.com/es-es/evalcenter/download-windows-server-2025
Selecciona:
•	ISO de 64 bits.
•	Idioma español.
•	Windows Server 2025 Standard Evaluation o Datacenter Evaluation, según el rol.
Utiliza Desktop Experience para disponer de interfaz gráfica.
La evaluación tiene una duración de 180 días.
Paso 2.2. Descargar Windows 11
Página oficial:
https://www.microsoft.com/es-es/software-download/windows11
Necesitarás Windows 11 Pro para Win11-1.
Paso 2.3. Descargar SQL Server
Página oficial:
https://www.microsoft.com/en-us/sql-server/sql-server-downloads
Selecciona SQL Server 2022 Developer.
Esta edición es gratuita para desarrollo y pruebas.
Guarda las ISO en:
text
D:\ISOS\
Por ejemplo:
text
D:\ISOS\SERVER2025.iso
D:\ISOS\WINDOWS11.iso
________________________________________
FASE 3. CONFIGURAR LAS REDES DE HYPER-V
Vamos a crear tres redes virtuales independientes.
Red	Subred	Uso
FRONTAL	192.168.10.0/24	Usuarios y servicios
SYNC	192.168.20.0/24	Red de laboratorio y pruebas
STORAGE	192.168.30.0/24	Almacenamiento
Paso 3.1. Crear los conmutadores
Abre PowerShell como administrador.
Ejecuta:
powershell
New-VMSwitch -Name "vSwitch-FRONTAL" -SwitchType Internal

New-VMSwitch -Name "vSwitch-SYNC" -SwitchType Internal

New-VMSwitch -Name "vSwitch-STORAGE" -SwitchType Internal
Estos conmutadores son internos: permiten la comunicación entre las máquinas virtuales y el host físico, pero no proporcionan automáticamente acceso a Internet.
Paso 3.2. Configurar las direcciones del host
Ejecuta:
powershell
New-NetIPAddress `
-InterfaceAlias "vEthernet (vSwitch-FRONTAL)" `
-IPAddress 192.168.10.1 `
-PrefixLength 24

New-NetIPAddress `
-InterfaceAlias "vEthernet (vSwitch-SYNC)" `
-IPAddress 192.168.20.1 `
-PrefixLength 24

New-NetIPAddress `
-InterfaceAlias "vEthernet (vSwitch-STORAGE)" `
-IPAddress 192.168.30.1 `
-PrefixLength 24
No configures puerta de enlace en SYNC ni STORAGE.
No crees servidores DHCP para estas redes.
Paso 3.3. Comprobar los conmutadores
powershell
Get-VMSwitch
Deberían aparecer los tres:
text
vSwitch-FRONTAL
vSwitch-SYNC
vSwitch-STORAGE
________________________________________
FASE 4. CREAR LAS MÁQUINAS VIRTUALES
Paso 4.1. Crear las carpetas
powershell
New-Item -ItemType Directory -Path "D:\HyperV\VMs" -Force

New-Item -ItemType Directory -Path "D:\HyperV\Disks" -Force
Paso 4.2. Crear una función para las máquinas
Abre PowerShell como administrador.
Copia esta función:
powershell
function New-LabVM {

    param(
        [string]$Name,
        [int]$RAM = 2,
        [int]$CPU = 2,
        [int]$Disk = 60,
        [string]$Switch = "vSwitch-FRONTAL",
        [string]$ISO
    )

    $VMPath = "D:\HyperV\VMs\$Name"
    $VHDPath = "D:\HyperV\Disks\$Name.vhdx"

    New-Item -ItemType Directory -Path $VMPath -Force

    New-VM `
      -Name $Name `
      -Generation 2 `
      -MemoryStartupBytes ($RAM * 1GB) `
      -NewVHDPath $VHDPath `
      -NewVHDSizeBytes ($Disk * 1GB) `
      -Path $VMPath `
      -SwitchName $Switch

    Set-VMProcessor -VMName $Name -Count $CPU

    Set-VMMemory `
      -VMName $Name `
      -DynamicMemoryEnabled $true `
      -MinimumBytes 1GB `
      -StartupBytes ($RAM * 1GB) `
      -MaximumBytes (($RAM + 2) * 1GB)

    Set-VMFirmware `
      -VMName $Name `
      -EnableSecureBoot On `
      -SecureBootTemplate MicrosoftWindows

    if ($ISO) {
        Add-VMDvdDrive -VMName $Name -Path $ISO
    }
}
Esta función crea máquinas de segunda generación con memoria dinámica.
La memoria dinámica debe ajustarse a la carga real. No significa que el ordenador tenga garantizada toda la memoria solicitada.
Paso 4.3. Crear DC01
powershell
New-LabVM `
-Name "DC01" `
-RAM 2 `
-CPU 2 `
-Disk 60 `
-ISO "D:\ISOS\SERVER2025.iso"
Paso 4.4. Crear NAS01
powershell
New-LabVM `
-Name "NAS01" `
-RAM 3 `
-CPU 2 `
-Disk 60 `
-ISO "D:\ISOS\SERVER2025.iso"
Añadir segunda tarjeta de red:
powershell
Add-VMNetworkAdapter `
-VMName "NAS01" `
-SwitchName "vSwitch-STORAGE" `
-Name "STORAGE"
Paso 4.5. Crear WEB01 y WEB02
powershell
New-LabVM -Name "WEB01" -RAM 2 -CPU 2 -Disk 60 -ISO "D:\ISOS\SERVER2025.iso"

New-LabVM -Name "WEB02" -RAM 2 -CPU 2 -Disk 60 -ISO "D:\ISOS\SERVER2025.iso"
Paso 4.6. Crear RDS01 y RDS02
powershell
New-LabVM -Name "RDS01" -RAM 3 -CPU 2 -Disk 60 -ISO "D:\ISOS\SERVER2025.iso"

New-LabVM -Name "RDS02" -RAM 3 -CPU 2 -Disk 60 -ISO "D:\ISOS\SERVER2025.iso"
Añadir las tarjetas de almacenamiento:
powershell
Add-VMNetworkAdapter -VMName "RDS01" -SwitchName "vSwitch-STORAGE" -Name "STORAGE"

Add-VMNetworkAdapter -VMName "RDS02" -SwitchName "vSwitch-STORAGE" -Name "STORAGE"
Paso 4.7. Crear CB01 y CB02
powershell
New-LabVM -Name "CB01" -RAM 2 -CPU 2 -Disk 60 -ISO "D:\ISOS\SERVER2025.iso"

New-LabVM -Name "CB02" -RAM 2 -CPU 2 -Disk 60 -ISO "D:\ISOS\SERVER2025.iso"
Paso 4.8. Crear SQL01
powershell
New-LabVM -Name "SQL01" -RAM 4 -CPU 2 -Disk 100 -ISO "D:\ISOS\SERVER2025.iso"
Paso 4.9. Crear Win11-1
powershell
New-LabVM `
-Name "Win11-1" `
-RAM 4 `
-CPU 2 `
-Disk 80 `
-ISO "D:\ISOS\WINDOWS11.iso"
Paso 4.10. Comprobar las máquinas
powershell
Get-VM
Para consultar el consumo:
powershell
Get-VM | Select-Object Name, State, MemoryAssigned, ProcessorCount
IMPORTANTE: no arranques todas las máquinas simultáneamente si tu ordenador no dispone de memoria suficiente.
________________________________________
FASE 5. INSTALAR WINDOWS SERVER EN LAS MÁQUINAS
Para cada máquina:
1.	Abre Hyper-V Manager.
2.	Selecciona la máquina.
3.	Pulsa Conectar.
4.	Pulsa Iniciar.
5.	Arranca desde la ISO.
6.	Selecciona la instalación con experiencia de escritorio.
7.	Completa el asistente.
8.	Establece una contraseña de administrador segura.
Repite para todas las máquinas Windows Server.
En Win11-1 instala Windows 11 Pro.
Después de cada instalación, instala las actualizaciones disponibles.
________________________________________
FASE 6. CONFIGURAR EL DOMINIO MS.LOC
Esta fase se realiza primero en DC01.
Paso 6.1. Configurar la IP
En DC01 abre PowerShell como administrador.
Consulta las interfaces:
powershell
Get-NetAdapter
Configura la interfaz frontal, suponiendo que se llama Ethernet:
powershell
New-NetIPAddress `
-InterfaceAlias "Ethernet" `
-IPAddress 192.168.10.10 `
-PrefixLength 24
Configura DNS:
powershell
Set-DnsClientServerAddress `
-InterfaceAlias "Ethernet" `
-ServerAddresses 127.0.0.1
Paso 6.2. Cambiar el nombre
powershell
Rename-Computer -NewName "DC01" -Restart
Paso 6.3. Instalar Active Directory y DNS
Después del reinicio:
powershell
Install-WindowsFeature AD-Domain-Services,DNS -IncludeManagementTools
Crear el bosque:
powershell
Install-ADDSForest `
-DomainName "ms.loc" `
-DomainNetbiosName "MS" `
-InstallDNS
El equipo se reiniciará.
Paso 6.4. Comprobar el dominio
powershell
Get-ADDomain
Debe aparecer:
text
DNSRoot: ms.loc
Paso 6.5. Crear usuarios de prueba
powershell
New-ADOrganizationalUnit -Name "Usuarios" -Path "DC=ms,DC=loc"
Crear un usuario:
powershell
$Password = Read-Host "Introduce una contraseña segura" -AsSecureString

New-ADUser `
-Name "Alumno01" `
-SamAccountName "Alumno01" `
-UserPrincipalName "Alumno01@ms.loc" `
-Path "OU=Usuarios,DC=ms,DC=loc" `
-AccountPassword $Password `
-Enabled $true
Repite para Alumno02.
No utilices estos usuarios para administrar el dominio.
________________________________________
FASE 7. CONFIGURAR LAS IP DE LOS SERVIDORES
Configura las direcciones estáticas en cada máquina.
Máquina	IP frontal	IP almacenamiento
DC01	192.168.10.10	-
NAS01	192.168.10.60	192.168.30.60
WEB01	192.168.10.21	-
WEB02	192.168.10.22	-
RDS01	192.168.10.31	192.168.30.31
RDS02	192.168.10.32	192.168.30.32
CB01	192.168.10.41	-
CB02	192.168.10.42	-
SQL01	192.168.10.50	-
Win11-1	192.168.10.70	-
En cada máquina:
powershell
New-NetIPAddress `
-InterfaceAlias "Ethernet" `
-IPAddress "IP_CORRESPONDIENTE" `
-PrefixLength 24
Configura DNS:
powershell
Set-DnsClientServerAddress `
-InterfaceAlias "Ethernet" `
-ServerAddresses 192.168.10.10
En las interfaces STORAGE:
•	Configura su IP de la tabla.
•	No añadas puerta de enlace.
•	No registres automáticamente esas interfaces en DNS.
Comprueba la conectividad:
powershell
ping 192.168.10.10
________________________________________
FASE 8. UNIR LOS SERVIDORES AL DOMINIO
En cada servidor excepto DC01:
powershell
Add-Computer `
-DomainName "ms.loc" `
-Credential "MS\Administrator" `
-Restart
Introduce las credenciales cuando se soliciten.
Después del reinicio comprueba:
powershell
whoami
Debe mostrar el dominio MS.
Comprueba también:
powershell
nltest /dsgetdc:ms.loc
________________________________________
FASE 9. CONFIGURAR NAS01: iSCSI Y SMB
Paso 9.1. Instalar el servicio
En NAS01:
powershell
Install-WindowsFeature FS-iSCSITarget-Server -IncludeManagementTools
Paso 9.2. Crear almacenamiento adicional
Desde el host físico, con NAS01 apagado, crea dos discos virtuales adicionales.
powershell
New-VHD `
-Path "D:\HyperV\Disks\NAS-DATOS.vhdx" `
-SizeBytes 650GB `
-Dynamic
powershell
New-VHD `
-Path "D:\HyperV\Disks\NAS-PERFILES.vhdx" `
-SizeBytes 50GB `
-Dynamic
Adjúntalos a NAS01:
powershell
Add-VMHardDiskDrive `
-VMName "NAS01" `
-Path "D:\HyperV\Disks\NAS-DATOS.vhdx"

Add-VMHardDiskDrive `
-VMName "NAS01" `
-Path "D:\HyperV\Disks\NAS-PERFILES.vhdx"
Arranca NAS01.
En Administración de discos:
1.	Inicializa los dos discos.
2.	Utiliza GPT.
3.	Crea un volumen NTFS en cada uno.
4.	Asigna E: al disco de datos.
5.	Asigna F: al disco de perfiles.
Paso 9.3. Crear la LUN iSCSI
En NAS01:
powershell
New-Item -ItemType Directory -Path "E:\iSCSI" -Force
Crear disco virtual iSCSI:
powershell
New-IscsiVirtualDisk `
-Path "E:\iSCSI\LAB-LUN.vhdx" `
-Size 600GB
Crear destino:
powershell
New-IscsiServerTarget `
-TargetName "LAB-TARGET" `
-InitiatorIds @("IPAddress:192.168.30.11")
La dirección anterior es ilustrativa: en este laboratorio debes sustituirla por la IP del iniciador autorizado que realmente vaya a utilizarse.
Asocia el disco al destino:
powershell
Add-IscsiVirtualDiskTargetMapping `
-TargetName "LAB-TARGET" `
-Path "E:\iSCSI\LAB-LUN.vhdx"
En este montaje no existe un clúster de dos hosts que pueda utilizar esta LUN como CSV. Utilízala para practicar la conexión iSCSI desde un único iniciador.
Paso 9.4. Crear el recurso SMB de perfiles
powershell
New-Item -ItemType Directory -Path "F:\PerfilesRDS" -Force
Crear el recurso:
powershell
New-SmbShare `
-Name "PerfilesRDS" `
-Path "F:\PerfilesRDS" `
-FullAccess "MS\Domain Admins"
Completa los permisos NTFS y de recurso compartido de UPD siguiendo las instrucciones de Microsoft para la cuenta de equipo y los servicios RDS.
Comprueba:
powershell
Get-SmbShare
La ruta será:
text
\\NAS01\PerfilesRDS
________________________________________
FASE 10. CONFIGURAR IIS Y NLB
Paso 10.1. Instalar IIS en WEB01 y WEB02
En los dos servidores:
powershell
Install-WindowsFeature Web-Server,NLB -IncludeManagementTools
Paso 10.2. Crear la web de WEB01
En WEB01:
powershell
Set-Content `
-Path "C:\inetpub\wwwroot\index.html" `
-Value "<h1>WEB01 - SERVIDOR ACTIVO</h1>"
Paso 10.3. Crear la web de WEB02
En WEB02:
powershell
Set-Content `
-Path "C:\inetpub\wwwroot\index.html" `
-Value "<h1>WEB02 - SERVIDOR ACTIVO</h1>"
Paso 10.4. Comprobar IIS
En ambos:
powershell
Get-Service W3SVC
Debe aparecer Running.
Desde Win11-1 prueba:
text
http://192.168.10.21
http://192.168.10.22
Paso 10.5. Configurar NLB
Abre:
powershell
nlbmgr.exe
En el Administrador de equilibrio de carga de red:
1.	Crea un clúster nuevo.
2.	Añade WEB01.
3.	Selecciona la interfaz frontal.
4.	Configura la IP virtual 192.168.10.100.
5.	Configura una regla TCP para el puerto 80.
6.	Selecciona el modo multicast.
7.	Añade WEB02 al clúster.
8.	Comprueba que ambos aparecen convergidos.
NLB no copia el contenido entre servidores. Las dos webs deben mantenerse equivalentes manualmente.
Comprueba el funcionamiento:
text
http://192.168.10.100
El comportamiento multicast debe validarse también en la red virtual de Hyper-V.
Paso 10.6. Crear DNS para la web
En DC01:
powershell
Add-DnsServerResourceRecordA `
-ZoneName "ms.loc" `
-Name "webha" `
-IPv4Address "192.168.10.100"
________________________________________
FASE 11. CONFIGURAR SQL01
Instala SQL Server 2022 Developer desde la ISO o instalador descargado.
Durante el asistente:
1.	Selecciona New SQL Server stand-alone installation.
2.	Selecciona Database Engine Services.
3.	Configura la instancia.
4.	Configura la autenticación.
5.	Añade una cuenta administradora autorizada.
6.	Configura el firewall para permitir únicamente las conexiones necesarias desde CB01 y CB02.
Instala también SQL Server Management Studio:
https://learn.microsoft.com/en-us/ssms/install/install
Comprueba que SQL Server está funcionando:
powershell
Get-Service *SQL*
La base de datos de Connection Broker se configurará durante el despliegue RDS.
________________________________________
FASE 12. CONFIGURAR ESCRITORIO REMOTO
Paso 12.1. Instalar Session Host
En RDS01 y RDS02:
powershell
Install-WindowsFeature RDS-RD-Server -IncludeManagementTools
Paso 12.2. Preparar los Connection Brokers
En CB01 y CB02 instala los roles correspondientes mediante Administrador del servidor:
•	Remote Desktop Connection Broker.
•	Remote Desktop Web Access en CB01.
Paso 12.3. Crear la implementación RDS
Desde Administrador del servidor:
1.	Selecciona Servicios de Escritorio remoto.
2.	Selecciona Crear implementación.
3.	Selecciona implementación basada en máquinas virtuales o sesiones, según el tipo de implementación requerido.
4.	Selecciona Session-based desktop deployment.
5.	Asigna los servidores correspondientes.
6.	Añade RDS01 y RDS02 como Session Hosts.
7.	Añade CB01 y CB02 como Connection Brokers.
8.	Configura RD Web Access en CB01.
Paso 12.4. Crear la colección
Crea una colección llamada:
text
AulaRDS
Añade los dos hosts de sesión.
Autoriza a los usuarios de prueba del dominio.
Paso 12.5. Configurar UPD
En las propiedades de la colección:
1.	Activa User Profile Disks.
2.	Indica:
text
\\NAS01\PerfilesRDS
3.	Configura el tamaño máximo de los perfiles.
4.	Aplica los permisos correspondientes.
5.	Comprueba que los perfiles se almacenan en el recurso SMB.
Paso 12.6. Configurar alta disponibilidad del Broker
En el despliegue RDS:
1.	Prepara SQL01.
2.	Instala un controlador ODBC compatible en ambos brokers.
3.	Configura la conexión a la base de datos.
4.	Configura el nombre común de acceso.
5.	Añade CB02 a la configuración de alta disponibilidad.
La configuración se puede consultar con:
powershell
Get-RDConnectionBrokerHighAvailability
El procedimiento completo está documentado por Microsoft:
https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/rds-connection-broker-cluster
________________________________________
FASE 13. CONFIGURAR DNS
En DC01 abre PowerShell:
powershell
Add-DnsServerResourceRecordA -ZoneName "ms.loc" -Name "webha" -IPv4Address "192.168.10.100"

Add-DnsServerResourceRecordA -ZoneName "ms.loc" -Name "rdsha" -IPv4Address "192.168.10.41"

Add-DnsServerResourceRecordA -ZoneName "ms.loc" -Name "rdsha" -IPv4Address "192.168.10.42"
Crea el registro NAS:
powershell
Add-DnsServerResourceRecordA `
-ZoneName "ms.loc" `
-Name "nas01" `
-IPv4Address "192.168.30.60"
Comprueba:
powershell
nslookup webha.ms.loc
nslookup rdsha.ms.loc
nslookup nas01.ms.loc
________________________________________
FASE 14. PRUEBAS DEL LABORATORIO
Realiza una prueba cada vez y restaura el estado inicial antes de continuar.
Prueba 1. Conectividad
Desde Win11-1:
powershell
ping 192.168.10.10
ping 192.168.10.21
ping 192.168.10.22
ping 192.168.10.60
Comprueba también DNS:
powershell
nslookup webha.ms.loc
Prueba 2. IIS y NLB
Abre:
text
http://webha.ms.loc
Genera nuevas conexiones y comprueba qué servidor responde.
Detén IIS en WEB01:
powershell
Stop-Service W3SVC
Prueba la web y registra el resultado.
Después restaura:
powershell
Start-Service W3SVC
Repite con WEB02.
IMPORTANTE: NLB no comprueba por sí solo la salud de IIS. Es posible que un nodo siga convergido aunque su aplicación esté detenida.
Prueba 3. RDS
Inicia dos usuarios diferentes desde Win11-1.
Comprueba:
•	Que pueden conectarse.
•	Qué servidor RDS atiende cada sesión.
•	Que pueden guardar archivos.
•	Que sus perfiles se almacenan en NAS01.
Prueba 4. Perfiles UPD
1.	Inicia sesión con Alumno01.
2.	Cambia el fondo de escritorio.
3.	Crea un archivo.
4.	Cierra sesión correctamente.
5.	Vuelve a iniciar sesión.
6.	Comprueba que el archivo y la personalización permanecen.
Prueba 5. Fallo de un servidor web
Desconecta la interfaz de red frontal de WEB01 desde Hyper-V.
Comprueba la respuesta de la VIP.
Vuelve a conectar la interfaz y repite con WEB02.
Prueba 6. Dependencias
Con una copia recuperable del laboratorio, detén SQL01 y NAS01 por separado.
Registra qué servicios dejan de funcionar.
Restaura las máquinas antes de continuar.
________________________________________
FASE 15. LIMITACIONES QUE DEBES DOCUMENTAR
Esta práctica utiliza un solo equipo físico.
Por tanto:
1.	No existe redundancia física.
2.	Si falla el ordenador, se detienen todas las máquinas.
3.	No se puede realizar una Live Migration entre dos hosts físicos.
4.	No se puede demostrar el reinicio de las VMs en un segundo host Hyper-V independiente.
5.	NAS01 sigue siendo un punto único de fallo.
6.	SQL01 sigue siendo un punto único de fallo.
7.	DC01 sigue siendo un punto único de fallo.
8.	NLB no replica contenido ni supervisa automáticamente la salud de IIS.
9.	La alta disponibilidad lógica de los brokers RDS no protege contra la caída del ordenador físico.
10.	No existe un CSV compartido entre dos nodos Hyper-V.
No marques I2, I3 o I4 del enunciado original como superadas.
________________________________________
FASE 16. DOCUMENTACIÓN PARA ENTREGAR
Incluye en la memoria:
1.	Arquitectura del laboratorio.
2.	Características del ordenador físico.
3.	Estado de VBS.
4.	Captura de Hyper-V Manager.
5.	Captura de los tres conmutadores.
6.	Tabla de direcciones IP.
7.	Configuración del dominio ms.loc.
8.	Configuración de DNS.
9.	Configuración de NAS01.
10.	Configuración de IIS y NLB.
11.	Configuración de RDS.
12.	Resultados de las pruebas.
13.	Limitaciones técnicas.
14.	Conclusiones y mejoras propuestas.
Para cada prueba incluye:
Campo	Información
Identificador	W1, R1, etc.
Acción	Qué has realizado
Resultado esperado	Qué debía suceder
Resultado observado	Qué ha sucedido
Tiempo	Interrupción medida
Evidencia	Captura de pantalla
No incluyas contraseñas ni claves.
________________________________________
DOCUMENTACIÓN OFICIAL
•	Hyper-V en Windows: https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/Install-Hyper-V
•	Virtualización anidada: https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/enable-nested-virtualization
•	Active Directory: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/
•	iSCSI Target Server: https://learn.microsoft.com/en-us/windows-server/storage/iscsi/iscsi-target-server
•	NLB: https://learn.microsoft.com/en-us/windows-server/networking/technologies/network-load-balancing
•	RDS alta disponibilidad: https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/rds-connection-broker-cluster
FIN DEL MANUAL
4. Orden recomendado para realizar la práctica
No intentes instalarlo todo de golpe. Sigue este orden y comprueba cada fase antes de avanzar.
Seguimiento de la instalación
0/8 fases
Fase 1. Preparar Windows 11 y Hyper-VComprobar VBS, instalar Hyper-V y crear los tres conmutadores.
Fase 2. Crear DC01Instalar Windows Server y crear el dominio ms.loc.
Fase 3. Crear NAS01Preparar los discos, iSCSI y SMB.
Fase 4. Crear las dos websInstalar IIS, publicar páginas y configurar NLB.
Fase 5. Crear SQL01 y los brokersPreparar SQL y desplegar Remote Desktop Services.
Fase 6. Crear RDS01 y RDS02Configurar la colección AulaRDS y los perfiles UPD.
Fase 7. Crear Win11-1Unir el cliente al dominio y realizar las pruebas.
Fase 8. Documentar resultadosGuardar capturas, tiempos, incidencias y limitaciones.
5. Tres advertencias técnicas antes de ejecutar los comandos
1.	VBS: mantener VBS activo es correcto. No obstante, Credential Guard y otras políticas de seguridad pueden impedir la virtualización anidada. Si sucede, no intentes solucionarlo desactivándolas. 
 
Microsoft Learn
+1
2.	Almacenamiento: la LUN iSCSI del ejemplo sirve para aprender y comprobar conexiones, pero no es un CSV compartido de clúster.
3.	Recursos: los 650 GB y 50 GB de los discos virtuales son capacidades máximas dinámicas, no espacio físico reservado inmediatamente. Vigila el espacio disponible.
6. Empezamos por la primera fase
Mi recomendación es que no ejecutes todavía todos los comandos de creación de máquinas. Primero vamos a verificar que Hyper-V está instalado y funciona con VBS activado.
Ejecuta en PowerShell como administrador:
powershell
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V
Y después:
powershell
Get-CimInstance Win32_DeviceGuard |
Select-Object VirtualizationBasedSecurityStatus,
SecurityServicesRunning
Envíame el resultado de esos dos comandos y podremos empezar por la configuración real de tu ordenador, sin arriesgar sus protecciones.











Diseño e implantación de un laboratorio de alta disponibilidad con Windows Server, Hyper-V y VMware
El objetivo es diseñar, desplegar y validar un entorno de virtualización anidada en el que dos servidores Windows Server ejecuten Hyper-V dentro de VMware, formen un clúster de conmutación por error y proporcionen servicios redundantes de IIS y Escritorio remoto.
La práctica debe demostrar tres escenarios independientes:
1.	Migración planificada: trasladar una máquina virtual en ejecución de un nodo Hyper-V a otro sin apagarla.
2.	Conmutación por error: simular el fallo de un host Hyper-V y comprobar que el clúster reinicia automáticamente sus máquinas virtuales en el nodo superviviente.
3.	Continuidad de servicios: comprobar que la web y las nuevas conexiones de Escritorio remoto siguen funcionando gracias a los mecanismos de redundancia.
1. Arquitectura general
 
La arquitectura tendrá cuatro niveles:
•	Nivel físico: equipo o infraestructura donde se ejecuta VMware.
•	Nivel de virtualización: dos máquinas virtuales que actuarán como hosts Hyper-V.
•	Nivel de almacenamiento: servidor o appliance que proporcionará almacenamiento compartido mediante iSCSI.
•	Nivel de servicios: máquinas virtuales que proporcionarán IIS, NLB y Escritorio remoto.
1.1. Componentes
Elemento	Función
VMware ESXi / VMware Workstation	Hipervisor exterior
HV01	Primer host Hyper-V
HV02	Segundo host Hyper-V
iSCSI	Almacenamiento compartido
DC01	Controlador de dominio y DNS
WEB01	Servidor IIS
WEB02	Servidor IIS
NLB	Balanceo de carga web
RDS01	Servidor de Escritorio remoto
RDS02	Segundo servidor RDS
FS01	Almacenamiento de perfiles centralizados
Win11-1	Cliente de pruebas
Dominio: ms.loc
Red frontal: 192.168.10.0/24
1.2. Propuesta de direccionamiento
La siguiente tabla es una propuesta inicial que el alumnado deberá adaptar y justificar.
Equipo	Dirección IP	Función
DC01	192.168.10.10	AD DS y DNS
HV01	192.168.10.11	Host Hyper-V
HV02	192.168.10.12	Host Hyper-V
FS01	192.168.10.20	Perfiles y almacenamiento
WEB01	192.168.10.31	IIS
WEB02	192.168.10.32	IIS
VIP-WEB	192.168.10.30	Dirección virtual NLB
RDS01	192.168.10.41	Escritorio remoto
RDS02	192.168.10.42	Escritorio remoto
Win11-1	DHCP o reserva	Cliente
El almacenamiento iSCSI y las comunicaciones de clúster deberían disponer de redes diferenciadas cuando la infraestructura lo permita.
2. Fase 1. Preparación del entorno VMware
Objetivo
Crear las máquinas virtuales que actuarán como nodos Hyper-V y preparar la infraestructura necesaria para la virtualización anidada.
 
 
Actividades
1.	Crear dos máquinas virtuales:
•	HV01.
•	HV02.
2.	Instalar Windows Server en ambas.
3.	Configurar la virtualización anidada para que los sistemas invitados puedan ejecutar Hyper-V.
4.	Asignar recursos de CPU, memoria y almacenamiento suficientes.
5.	Crear los segmentos de red necesarios:
•	Red frontal.
•	Red de almacenamiento iSCSI.
•	Red de comunicación del clúster.
6.	Comprobar la conectividad entre los dos nodos.
Comprobaciones
•	Ambos servidores arrancan correctamente.
•	Windows Server reconoce las extensiones de virtualización necesarias.
•	Se puede instalar el rol Hyper-V.
•	HV01 y HV02 se comunican entre sí.
•	Las redes están correctamente diferenciadas.
Pregunta de investigación: ¿Qué configuración debe habilitarse en VMware para permitir que una máquina virtual ejecute otro hipervisor?
3. Fase 2. Configuración del dominio
Objetivo
Integrar los servidores en un dominio común para permitir la administración centralizada y la autenticación de los servicios.
Actividades
1.	Instalar Active Directory Domain Services en DC01.
2.	Crear el dominio ms.loc.
3.	Configurar DNS.
4.	Incorporar HV01 y HV02 al dominio.
5.	Incorporar el resto de servidores al dominio cuando corresponda.
6.	Crear cuentas de administración y grupos de seguridad.
7.	Configurar Win11-1 como cliente del dominio.
Comprobaciones
Desde HV01 y HV02:
powershell
ipconfig /all
nslookup ms.loc
nltest /dsgetdc:ms.loc
Verificar:
•	Resolución DNS correcta.
•	Localización del controlador de dominio.
•	Autenticación con cuentas del dominio.
•	Sincronización horaria entre los servidores.
4. Fase 3. Configuración de Hyper-V
Objetivo
Instalar Hyper-V en ambos nodos y preparar las máquinas virtuales que posteriormente formarán parte del clúster.
 
Actividades
1.	Instalar el rol Hyper-V en HV01 y HV02.
2.	Instalar las herramientas de administración.
3.	Crear los conmutadores virtuales necesarios.
4.	Configurar las redes de las máquinas virtuales.
5.	Crear las máquinas virtuales que ejecutarán los servicios.
6.	Comprobar el acceso a las máquinas virtuales desde ambos nodos.
Ejemplo de instalación del rol:
powershell
Install-WindowsFeature Hyper-V -IncludeManagementTools -Restart
Se deberán estudiar las diferencias entre:
•	Conmutadores externos.
•	Conmutadores internos.
•	Conmutadores privados.
Comprobaciones
•	Hyper-V está instalado en ambos hosts.
•	Ambos hosts pueden crear y ejecutar máquinas virtuales.
•	Las máquinas virtuales tienen conectividad.
•	Se puede administrar cada host desde las herramientas de Hyper-V.
5. Fase 4. Almacenamiento compartido iSCSI
Objetivo
Proporcionar almacenamiento compartido accesible desde ambos hosts Hyper-V para alojar las máquinas virtuales del clúster.
 
Actividades
1.	Preparar un servidor de almacenamiento o appliance iSCSI.
2.	Instalar y configurar el servicio de destino iSCSI.
3.	Crear uno o varios discos virtuales iSCSI.
4.	Configurar los iniciadores iSCSI de HV01 y HV02.
5.	Autorizar ambos nodos para acceder al almacenamiento.
6.	Conectar ambos hosts al destino iSCSI.
7.	Comprobar la visibilidad de los discos desde los dos nodos.
Importante: los discos compartidos no deben inicializarse ni formatearse independientemente desde cada host. La administración del almacenamiento compartido debe realizarse siguiendo el procedimiento de clúster.
Comprobaciones
Desde los dos nodos:
powershell
Get-IscsiTarget
Get-IscsiSession
Get-Disk
Verificar:
•	Ambos hosts reconocen el almacenamiento.
•	Las sesiones iSCSI permanecen conectadas.
•	Los identificadores de los discos coinciden.
•	No existen conflictos de acceso al almacenamiento.
6. Fase 5. Creación del clúster de Hyper-V
Objetivo
Configurar un clúster de conmutación por error con HV01 y HV02.
 
Actividades
1.	Instalar la característica Failover Clustering.
2.	Instalar las herramientas de administración del clúster.
3.	Ejecutar las pruebas de validación.
4.	Corregir los errores detectados.
5.	Crear el clúster con ambos nodos.
6.	Configurar el nombre y la dirección IP de administración del clúster.
7.	Incorporar el almacenamiento compartido.
8.	Configurar los discos como discos de clúster.
9.	Crear un volumen CSV (Cluster Shared Volume) cuando corresponda.
Comandos de referencia:
powershell
Install-WindowsFeature Failover-Clustering `
-IncludeManagementTools
Validación:
powershell
Test-Cluster -Node HV01,HV02
Creación:
powershell
New-Cluster -Name CL-HV `
-Node HV01,HV02 `
-StaticAddress 192.168.10.13
Comprobaciones
•	HV01 y HV02 aparecen como nodos activos.
•	El clúster no presenta errores críticos de validación.
•	El almacenamiento compartido está disponible.
•	Los CSV se encuentran accesibles.
•	Ambos nodos pueden consultar el estado del clúster.
7. Fase 6. Alta disponibilidad de máquinas virtuales
Objetivo
Configurar las máquinas virtuales como recursos de alta disponibilidad del clúster.
Actividades
1.	Crear las máquinas virtuales sobre el almacenamiento compartido.
2.	Comprobar su funcionamiento.
3.	Incorporarlas a los roles del clúster.
4.	Configurar los posibles propietarios.
5.	Comprobar las dependencias de almacenamiento y red.
6.	Verificar que las máquinas virtuales pueden ejecutarse en ambos nodos.
Ejemplo:
powershell
Add-ClusterVirtualMachineRole -VirtualMachine WEB01
Comprobaciones
powershell
Get-ClusterGroup
Get-ClusterResource
Get-ClusterNode
Se deberá comprobar que las máquinas virtuales aparecen como roles administrados por el clúster.
8. Fase 7. Demostración 1: migración planificada de una VM en ejecución
Prueba 1: migración en caliente
Objetivo
Demostrar que una máquina virtual puede cambiar de host Hyper-V sin apagarse ni interrumpir significativamente su funcionamiento.
 
Procedimiento
1.	Iniciar una máquina virtual en HV01.
2.	Abrir una sesión de consola o remota.
3.	Generar actividad continua dentro de la VM.
4.	Registrar el host donde se está ejecutando.
5.	Ejecutar una migración planificada hacia HV02.
6.	Comprobar que la máquina continúa encendida.
7.	Verificar que la carga se ejecuta ahora en HV02.
Prueba de continuidad
Desde Win11-1 se puede mantener un ping continuo hacia la máquina virtual:
powershell
ping -t 192.168.10.31
Registrar:
•	Hora de inicio.
•	Host de origen.
•	Host de destino.
•	Tiempo de migración.
•	Paquetes perdidos.
•	Estado de la VM antes y después.
Resultado esperado
La máquina virtual cambia de HV01 a HV02 sin necesidad de apagar el sistema operativo invitado.
Pregunta de investigación: ¿Qué diferencias existen entre Live Migration y Quick Migration? ¿Qué requisitos de red, almacenamiento y procesador afectan a la migración?
9. Fase 8. Demostración 2: fallo de un host y recuperación automática
Prueba 2: failover automático
Objetivo
Simular la pérdida de un nodo Hyper-V y comprobar que el clúster recupera las máquinas virtuales en el nodo superviviente.
 
Procedimiento
1.	Iniciar una VM en HV01.
2.	Comprobar que está registrada como recurso de alta disponibilidad.
3.	Mantener una sesión de prueba desde Win11-1.
4.	Registrar el estado de los dos nodos.
5.	Simular el fallo de HV01 mediante un apagado controlado o una desconexión de alimentación virtual.
6.	Esperar a que el clúster detecte la pérdida del nodo.
7.	Comprobar la recuperación de la VM en HV02.
8.	Verificar que el sistema operativo invitado vuelve a estar disponible.
Comandos de comprobación
powershell
Get-ClusterNode
Get-ClusterGroup
Get-VM
Resultado esperado
•	HV01 pasa al estado de error o desconectado.
•	El clúster detecta el fallo.
•	La VM se inicia en HV02.
•	El servicio vuelve a estar disponible una vez finalizado el arranque.
Aspecto fundamental: esta prueba no demuestra una migración en caliente. En caso de pérdida del host, la máquina virtual debe arrancar de nuevo en el nodo superviviente. Por tanto, existe un intervalo de indisponibilidad.
El alumnado debe medir y documentar ese intervalo.
10. Fase 9. Servicio web redundante con IIS y NLB
Objetivo
Desplegar una web en dos servidores IIS y utilizar Network Load Balancing para distribuir las nuevas conexiones entre ambos.
 
Arquitectura
•	WEB01: 192.168.10.31
•	WEB02: 192.168.10.32
•	VIP NLB: 192.168.10.30
Los dos servidores alojarán el mismo sitio web, pero deberán mostrar información identificativa diferente para comprobar qué nodo atiende cada petición.
Por ejemplo:
•	WEB01: página que indica «Servidor WEB01».
•	WEB02: página que indica «Servidor WEB02».
Actividades
1.	Instalar IIS en WEB01 y WEB02.
2.	Crear el mismo sitio web en ambos servidores.
3.	Configurar páginas de prueba diferenciadas.
4.	Instalar Network Load Balancing.
5.	Crear el clúster NLB.
6.	Configurar la dirección virtual.
7.	Incorporar los dos servidores como nodos.
8.	Configurar las reglas de puertos y el método de distribución.
9.	Configurar DNS para que el nombre web apunte a la VIP.
Ejemplo de instalación de IIS:
powershell
Install-WindowsFeature Web-Server -IncludeManagementTools
Comprobaciones
Desde Win11-1:
powershell
nslookup web.ms.loc
Acceder a:
text
http://192.168.10.30
Y posteriormente:
text
http://web.ms.loc
Comprobar qué servidor responde a las peticiones.
Prueba de continuidad
1.	Realizar varias peticiones a la web.
2.	Identificar qué nodo las atiende.
3.	Deshabilitar temporalmente la participación de WEB01 en NLB.
4.	Generar nuevas conexiones.
5.	Comprobar que WEB02 continúa atendiendo peticiones.
6.	Repetir el procedimiento con WEB02.
Resultado esperado: las nuevas conexiones pueden ser atendidas por el nodo que permanece disponible.
Hay que distinguir entre continuidad de nuevas conexiones y conservación de sesiones TCP existentes: NLB no garantiza que una conexión establecida sobreviva a la caída del servidor que la atiende.
11. Fase 10. Granja de Escritorio remoto con perfiles centralizados
Objetivo
Desplegar un servicio de Escritorio remoto con dos servidores de sesión y perfiles centralizados para los usuarios del dominio.
 
Arquitectura propuesta
Servidor	Función
RDS01	RD Session Host
RDS02	RD Session Host
FS01	Almacenamiento centralizado de perfiles
RD Connection Broker	Distribución y reconexión de sesiones
Win11-1	Cliente RDP
Se recomienda investigar el papel de los siguientes componentes:
•	RD Session Host.
•	RD Connection Broker.
•	RD Web Access.
•	RD Gateway.
•	User Profile Disks o FSLogix.
Para el laboratorio se puede optar por User Profile Disks o FSLogix, justificando la elección. No son tecnologías equivalentes y tienen requisitos diferentes.
Actividades
1.	Preparar el almacenamiento compartido de perfiles.
2.	Configurar los permisos NTFS y de recurso compartido.
3.	Instalar los servicios de Escritorio remoto.
4.	Crear una implementación de RDS.
5.	Crear una colección de sesiones.
6.	Incorporar RDS01 y RDS02.
7.	Configurar el almacenamiento centralizado de perfiles.
8.	Crear usuarios de prueba en Active Directory.
9.	Configurar el acceso desde Win11-1.
Prueba de funcionamiento
1.	Iniciar sesión desde Win11-1.
2.	Crear un archivo en el escritorio.
3.	Cerrar la sesión.
4.	Conectarse de nuevo.
5.	Comprobar que el archivo sigue disponible.
6.	Verificar que el perfil está almacenado centralmente.
Prueba de continuidad
1.	Abrir una sesión RDP.
2.	Identificar el servidor que la atiende.
3.	Deshabilitar temporalmente un Session Host.
4.	Intentar establecer una nueva conexión.
5.	Comprobar que el otro Session Host admite nuevas sesiones.
La alta disponibilidad de la granja requiere estudiar también el Connection Broker y sus dependencias. Tener dos Session Hosts no garantiza por sí solo la alta disponibilidad de todo el servicio.
12. Fase 11. Pruebas finales de alta disponibilidad
Esta fase reúne las tres demostraciones obligatorias.
Matriz de pruebas
Prueba 1. Migración planificada
Sin apagado
•	VM activa en HV01.
•	Migración hacia HV02.
•	Comprobación de continuidad.
•	Registro del tiempo de migración.
Prueba 2. Fallo del host
Reinicio
•	VM activa en HV01.
•	Simulación de pérdida de HV01.
•	Reinicio automático en HV02.
•	Medición del tiempo de recuperación.
Prueba 3. Continuidad de servicios
Redundancia
•	Deshabilitar WEB01 y comprobar nuevas conexiones a WEB02.
•	Deshabilitar RDS01 y comprobar nuevas conexiones a RDS02.
•	Verificar los perfiles centralizados.
Tabla de resultados
El alumnado deberá completar esta tabla con los resultados reales.
Prueba	Resultado esperado	Resultado obtenido
Live Migration	VM trasladada sin apagado	
Fallo HV01	VM reiniciada en HV02	
Fallo WEB01	WEB02 atiende nuevas peticiones	
Fallo WEB02	WEB01 atiende nuevas peticiones	
Fallo RDS01	RDS02 acepta nuevas sesiones	
Perfil centralizado	Perfil disponible al reconectar	
13. Fase 12. Documentación y conclusiones
El alumnado deberá entregar una memoria técnica que incluya:
1.	Diagrama de arquitectura.
2.	Inventario de máquinas virtuales.
3.	Tabla de direccionamiento IP.
4.	Configuración de las redes.
5.	Configuración de VMware y virtualización anidada.
6.	Configuración del dominio.
7.	Configuración del almacenamiento iSCSI.
8.	Validación y configuración del clúster.
9.	Configuración de NLB.
10.	Configuración de la granja RDS.
11.	Capturas de pantalla de las pruebas.
12.	Resultados y tiempos medidos.
13.	Problemas encontrados y soluciones aplicadas.
14.	Conclusiones sobre las diferencias entre migración, recuperación y redundancia de servicios.
Preguntas de reflexión
•	¿Por qué es necesario un almacenamiento compartido para esta arquitectura de clúster?
•	¿Qué diferencia hay entre una migración planificada y una recuperación tras fallo?
•	¿Por qué el reinicio de una VM no equivale a una migración en caliente?
•	¿Qué ocurre si falla el almacenamiento iSCSI?
•	¿Qué sucede si falla el controlador de dominio?
•	¿NLB garantiza que una sesión web existente sobreviva a la caída de un nodo?
•	¿Por qué dos Session Hosts no constituyen necesariamente una granja RDS de alta disponibilidad?
•	¿Qué elementos de la arquitectura representan puntos únicos de fallo?
•	¿Qué diferencias existen entre la alta disponibilidad de Hyper-V y la redundancia de servicios?
14. Evaluación propuesta
Apartado	Puntuación
Preparación de VMware y virtualización anidada	10 %
Dominio y conectividad	10 %
Hyper-V y almacenamiento iSCSI	15 %
Configuración y validación del clúster	15 %
Migración planificada	10 %
Recuperación ante fallo del host	15 %
IIS y NLB	10 %
Granja RDS y perfiles centralizados	10 %
Documentación y conclusiones	5 %
Total	100 %
15. Consideraciones técnicas importantes
Antes de implantar el laboratorio conviene tener en cuenta cinco aspectos:
1. Virtualización anidada: VMware debe exponer las extensiones de virtualización al sistema invitado. No todas las versiones y configuraciones ofrecen las mismas posibilidades.
2. Quórum del clúster: dos nodos necesitan una configuración de quórum adecuada. Se debe estudiar la incorporación de un testigo (witness), preferiblemente fuera de los nodos que se pretende proteger.
3. Redes: la red frontal no debería utilizarse indiscriminadamente para tráfico de almacenamiento, migración y clúster. Es importante separar funciones y documentar los requisitos de cada red.
4. Almacenamiento: si el servidor iSCSI está alojado en una máquina virtual dentro del mismo entorno VMware, constituye un posible punto único de fallo. La práctica debe documentarlo y explicar sus consecuencias.
5. Alta disponibilidad de RDS: la redundancia de Session Hosts debe complementarse con los componentes necesarios para la disponibilidad del Connection Broker y del almacenamiento de perfiles.
Conclusión: el laboratorio debe permitir distinguir claramente tres conceptos que a menudo se confunden: mover una VM mientras está funcionando, recuperar una VM después de perder su host y mantener disponibles los servicios para nuevas conexiones mediante servidores redundantes. Son mecanismos diferentes, con requisitos, tiempos de recuperación y limitaciones diferentes.



1.	Diseño e implantación de un laboratorio de alta disponibilidad con Windows Server, Hyper-V y VMware
El objetivo es diseñar, desplegar y validar un entorno de virtualización anidada en el que dos servidores Windows Server ejecuten Hyper-V dentro de VMware, formen un clúster de conmutación por error y proporcionen servicios redundantes de IIS y Escritorio remoto.
La práctica debe demostrar tres escenarios independientes:
1.	Migración planificada: trasladar una máquina virtual en ejecución de un nodo Hyper-V a otro sin apagarla.
2.	Conmutación por error: simular el fallo de un host Hyper-V y comprobar que el clúster reinicia automáticamente sus máquinas virtuales en el nodo superviviente.
3.	Continuidad de servicios: comprobar que la web y las nuevas conexiones de Escritorio remoto siguen funcionando gracias a los mecanismos de redundancia.
1. Arquitectura general
 
La arquitectura tendrá cuatro niveles:
•	Nivel físico: equipo o infraestructura donde se ejecuta VMware.
•	Nivel de virtualización: dos máquinas virtuales que actuarán como hosts Hyper-V.
•	Nivel de almacenamiento: servidor o appliance que proporcionará almacenamiento compartido mediante iSCSI.
•	Nivel de servicios: máquinas virtuales que proporcionarán IIS, NLB y Escritorio remoto.
1.1. Componentes
Elemento	Función
VMware ESXi / VMware Workstation	Hipervisor exterior
HV01	Primer host Hyper-V
HV02	Segundo host Hyper-V
iSCSI	Almacenamiento compartido
DC01	Controlador de dominio y DNS
WEB01	Servidor IIS
WEB02	Servidor IIS
NLB	Balanceo de carga web
RDS01	Servidor de Escritorio remoto
RDS02	Segundo servidor RDS
FS01	Almacenamiento de perfiles centralizados
Win11-1	Cliente de pruebas
Dominio: ms.loc
Red frontal: 192.168.10.0/24
1.2. Propuesta de direccionamiento
La siguiente tabla es una propuesta inicial que el alumnado deberá adaptar y justificar.
Equipo	Dirección IP	Función
DC01	192.168.10.10	AD DS y DNS
HV01	192.168.10.11	Host Hyper-V
HV02	192.168.10.12	Host Hyper-V
FS01	192.168.10.20	Perfiles y almacenamiento
WEB01	192.168.10.31	IIS
WEB02	192.168.10.32	IIS
VIP-WEB	192.168.10.30	Dirección virtual NLB
RDS01	192.168.10.41	Escritorio remoto
RDS02	192.168.10.42	Escritorio remoto
Win11-1	DHCP o reserva	Cliente
El almacenamiento iSCSI y las comunicaciones de clúster deberían disponer de redes diferenciadas cuando la infraestructura lo permita.
2. Fase 1. Preparación del entorno VMware
Objetivo
Crear las máquinas virtuales que actuarán como nodos Hyper-V y preparar la infraestructura necesaria para la virtualización anidada.
 
 
Actividades
8.	Crear dos máquinas virtuales:
•	HV01.
•	HV02.
9.	Instalar Windows Server en ambas.
10.	Configurar la virtualización anidada para que los sistemas invitados puedan ejecutar Hyper-V.
11.	Asignar recursos de CPU, memoria y almacenamiento suficientes.
12.	Crear los segmentos de red necesarios:
•	Red frontal.
•	Red de almacenamiento iSCSI.
•	Red de comunicación del clúster.
13.	Comprobar la conectividad entre los dos nodos.
Comprobaciones
•	Ambos servidores arrancan correctamente.
•	Windows Server reconoce las extensiones de virtualización necesarias.
•	Se puede instalar el rol Hyper-V.
•	HV01 y HV02 se comunican entre sí.
•	Las redes están correctamente diferenciadas.
Pregunta de investigación: ¿Qué configuración debe habilitarse en VMware para permitir que una máquina virtual ejecute otro hipervisor?
3. Fase 2. Configuración del dominio
Objetivo
Integrar los servidores en un dominio común para permitir la administración centralizada y la autenticación de los servicios.
Actividades
19.	Instalar Active Directory Domain Services en DC01.
20.	Crear el dominio ms.loc.
21.	Configurar DNS.
22.	Incorporar HV01 y HV02 al dominio.
23.	Incorporar el resto de servidores al dominio cuando corresponda.
24.	Crear cuentas de administración y grupos de seguridad.
25.	Configurar Win11-1 como cliente del dominio.
Comprobaciones
Desde HV01 y HV02:
powershell
ipconfig /all
nslookup ms.loc
nltest /dsgetdc:ms.loc
Verificar:
•	Resolución DNS correcta.
•	Localización del controlador de dominio.
•	Autenticación con cuentas del dominio.
•	Sincronización horaria entre los servidores.
4. Fase 3. Configuración de Hyper-V
Objetivo
Instalar Hyper-V en ambos nodos y preparar las máquinas virtuales que posteriormente formarán parte del clúster.
 
Actividades
30.	Instalar el rol Hyper-V en HV01 y HV02.
31.	Instalar las herramientas de administración.
32.	Crear los conmutadores virtuales necesarios.
33.	Configurar las redes de las máquinas virtuales.
34.	Crear las máquinas virtuales que ejecutarán los servicios.
35.	Comprobar el acceso a las máquinas virtuales desde ambos nodos.
Ejemplo de instalación del rol:
powershell
Install-WindowsFeature Hyper-V -IncludeManagementTools -Restart
Se deberán estudiar las diferencias entre:
•	Conmutadores externos.
•	Conmutadores internos.
•	Conmutadores privados.
Comprobaciones
•	Hyper-V está instalado en ambos hosts.
•	Ambos hosts pueden crear y ejecutar máquinas virtuales.
•	Las máquinas virtuales tienen conectividad.
•	Se puede administrar cada host desde las herramientas de Hyper-V.
5. Fase 4. Almacenamiento compartido iSCSI
Objetivo
Proporcionar almacenamiento compartido accesible desde ambos hosts Hyper-V para alojar las máquinas virtuales del clúster.
 
Actividades
43.	Preparar un servidor de almacenamiento o appliance iSCSI.
44.	Instalar y configurar el servicio de destino iSCSI.
45.	Crear uno o varios discos virtuales iSCSI.
46.	Configurar los iniciadores iSCSI de HV01 y HV02.
47.	Autorizar ambos nodos para acceder al almacenamiento.
48.	Conectar ambos hosts al destino iSCSI.
49.	Comprobar la visibilidad de los discos desde los dos nodos.
Importante: los discos compartidos no deben inicializarse ni formatearse independientemente desde cada host. La administración del almacenamiento compartido debe realizarse siguiendo el procedimiento de clúster.
Comprobaciones
Desde los dos nodos:
powershell
Get-IscsiTarget
Get-IscsiSession
Get-Disk
Verificar:
•	Ambos hosts reconocen el almacenamiento.
•	Las sesiones iSCSI permanecen conectadas.
•	Los identificadores de los discos coinciden.
•	No existen conflictos de acceso al almacenamiento.
6. Fase 5. Creación del clúster de Hyper-V
Objetivo
Configurar un clúster de conmutación por error con HV01 y HV02.
 
Actividades
54.	Instalar la característica Failover Clustering.
55.	Instalar las herramientas de administración del clúster.
56.	Ejecutar las pruebas de validación.
57.	Corregir los errores detectados.
58.	Crear el clúster con ambos nodos.
59.	Configurar el nombre y la dirección IP de administración del clúster.
60.	Incorporar el almacenamiento compartido.
61.	Configurar los discos como discos de clúster.
62.	Crear un volumen CSV (Cluster Shared Volume) cuando corresponda.
Comandos de referencia:
powershell
Install-WindowsFeature Failover-Clustering `
-IncludeManagementTools
Validación:
powershell
Test-Cluster -Node HV01,HV02
Creación:
powershell
New-Cluster -Name CL-HV `
-Node HV01,HV02 `
-StaticAddress 192.168.10.13
Comprobaciones
•	HV01 y HV02 aparecen como nodos activos.
•	El clúster no presenta errores críticos de validación.
•	El almacenamiento compartido está disponible.
•	Los CSV se encuentran accesibles.
•	Ambos nodos pueden consultar el estado del clúster.
7. Fase 6. Alta disponibilidad de máquinas virtuales
Objetivo
Configurar las máquinas virtuales como recursos de alta disponibilidad del clúster.
Actividades
68.	Crear las máquinas virtuales sobre el almacenamiento compartido.
69.	Comprobar su funcionamiento.
70.	Incorporarlas a los roles del clúster.
71.	Configurar los posibles propietarios.
72.	Comprobar las dependencias de almacenamiento y red.
73.	Verificar que las máquinas virtuales pueden ejecutarse en ambos nodos.
Ejemplo:
powershell
Add-ClusterVirtualMachineRole -VirtualMachine WEB01
Comprobaciones
powershell
Get-ClusterGroup
Get-ClusterResource
Get-ClusterNode
Se deberá comprobar que las máquinas virtuales aparecen como roles administrados por el clúster.
8. Fase 7. Demostración 1: migración planificada de una VM en ejecución
Prueba 1: migración en caliente
Objetivo
Demostrar que una máquina virtual puede cambiar de host Hyper-V sin apagarse ni interrumpir significativamente su funcionamiento.
 
Procedimiento
74.	Iniciar una máquina virtual en HV01.
75.	Abrir una sesión de consola o remota.
76.	Generar actividad continua dentro de la VM.
77.	Registrar el host donde se está ejecutando.
78.	Ejecutar una migración planificada hacia HV02.
79.	Comprobar que la máquina continúa encendida.
80.	Verificar que la carga se ejecuta ahora en HV02.
Prueba de continuidad
Desde Win11-1 se puede mantener un ping continuo hacia la máquina virtual:
powershell
ping -t 192.168.10.31
Registrar:
•	Hora de inicio.
•	Host de origen.
•	Host de destino.
•	Tiempo de migración.
•	Paquetes perdidos.
•	Estado de la VM antes y después.
Resultado esperado
La máquina virtual cambia de HV01 a HV02 sin necesidad de apagar el sistema operativo invitado.
Pregunta de investigación: ¿Qué diferencias existen entre Live Migration y Quick Migration? ¿Qué requisitos de red, almacenamiento y procesador afectan a la migración?
9. Fase 8. Demostración 2: fallo de un host y recuperación automática
Prueba 2: failover automático
Objetivo
Simular la pérdida de un nodo Hyper-V y comprobar que el clúster recupera las máquinas virtuales en el nodo superviviente.
 
Procedimiento
87.	Iniciar una VM en HV01.
88.	Comprobar que está registrada como recurso de alta disponibilidad.
89.	Mantener una sesión de prueba desde Win11-1.
90.	Registrar el estado de los dos nodos.
91.	Simular el fallo de HV01 mediante un apagado controlado o una desconexión de alimentación virtual.
92.	Esperar a que el clúster detecte la pérdida del nodo.
93.	Comprobar la recuperación de la VM en HV02.
94.	Verificar que el sistema operativo invitado vuelve a estar disponible.
Comandos de comprobación
powershell
Get-ClusterNode
Get-ClusterGroup
Get-VM
Resultado esperado
•	HV01 pasa al estado de error o desconectado.
•	El clúster detecta el fallo.
•	La VM se inicia en HV02.
•	El servicio vuelve a estar disponible una vez finalizado el arranque.
Aspecto fundamental: esta prueba no demuestra una migración en caliente. En caso de pérdida del host, la máquina virtual debe arrancar de nuevo en el nodo superviviente. Por tanto, existe un intervalo de indisponibilidad.
El alumnado debe medir y documentar ese intervalo.
10. Fase 9. Servicio web redundante con IIS y NLB
Objetivo
Desplegar una web en dos servidores IIS y utilizar Network Load Balancing para distribuir las nuevas conexiones entre ambos.
 
Arquitectura
•	WEB01: 192.168.10.31
•	WEB02: 192.168.10.32
•	VIP NLB: 192.168.10.30
Los dos servidores alojarán el mismo sitio web, pero deberán mostrar información identificativa diferente para comprobar qué nodo atiende cada petición.
Por ejemplo:
•	WEB01: página que indica «Servidor WEB01».
•	WEB02: página que indica «Servidor WEB02».
Actividades
104.	Instalar IIS en WEB01 y WEB02.
105.	Crear el mismo sitio web en ambos servidores.
106.	Configurar páginas de prueba diferenciadas.
107.	Instalar Network Load Balancing.
108.	Crear el clúster NLB.
109.	Configurar la dirección virtual.
110.	Incorporar los dos servidores como nodos.
111.	Configurar las reglas de puertos y el método de distribución.
112.	Configurar DNS para que el nombre web apunte a la VIP.
Ejemplo de instalación de IIS:
powershell
Install-WindowsFeature Web-Server -IncludeManagementTools
Comprobaciones
Desde Win11-1:
powershell
nslookup web.ms.loc
Acceder a:
text
http://192.168.10.30
Y posteriormente:
text
http://web.ms.loc
Comprobar qué servidor responde a las peticiones.
Prueba de continuidad
113.	Realizar varias peticiones a la web.
114.	Identificar qué nodo las atiende.
115.	Deshabilitar temporalmente la participación de WEB01 en NLB.
116.	Generar nuevas conexiones.
117.	Comprobar que WEB02 continúa atendiendo peticiones.
118.	Repetir el procedimiento con WEB02.
Resultado esperado: las nuevas conexiones pueden ser atendidas por el nodo que permanece disponible.
Hay que distinguir entre continuidad de nuevas conexiones y conservación de sesiones TCP existentes: NLB no garantiza que una conexión establecida sobreviva a la caída del servidor que la atiende.
11. Fase 10. Granja de Escritorio remoto con perfiles centralizados
Objetivo
Desplegar un servicio de Escritorio remoto con dos servidores de sesión y perfiles centralizados para los usuarios del dominio.
 
Arquitectura propuesta
Servidor	Función
RDS01	RD Session Host
RDS02	RD Session Host
FS01	Almacenamiento centralizado de perfiles
RD Connection Broker	Distribución y reconexión de sesiones
Win11-1	Cliente RDP
Se recomienda investigar el papel de los siguientes componentes:
•	RD Session Host.
•	RD Connection Broker.
•	RD Web Access.
•	RD Gateway.
•	User Profile Disks o FSLogix.
Para el laboratorio se puede optar por User Profile Disks o FSLogix, justificando la elección. No son tecnologías equivalentes y tienen requisitos diferentes.
Actividades
124.	Preparar el almacenamiento compartido de perfiles.
125.	Configurar los permisos NTFS y de recurso compartido.
126.	Instalar los servicios de Escritorio remoto.
127.	Crear una implementación de RDS.
128.	Crear una colección de sesiones.
129.	Incorporar RDS01 y RDS02.
130.	Configurar el almacenamiento centralizado de perfiles.
131.	Crear usuarios de prueba en Active Directory.
132.	Configurar el acceso desde Win11-1.
Prueba de funcionamiento
133.	Iniciar sesión desde Win11-1.
134.	Crear un archivo en el escritorio.
135.	Cerrar la sesión.
136.	Conectarse de nuevo.
137.	Comprobar que el archivo sigue disponible.
138.	Verificar que el perfil está almacenado centralmente.
Prueba de continuidad
139.	Abrir una sesión RDP.
140.	Identificar el servidor que la atiende.
141.	Deshabilitar temporalmente un Session Host.
142.	Intentar establecer una nueva conexión.
143.	Comprobar que el otro Session Host admite nuevas sesiones.
La alta disponibilidad de la granja requiere estudiar también el Connection Broker y sus dependencias. Tener dos Session Hosts no garantiza por sí solo la alta disponibilidad de todo el servicio.
12. Fase 11. Pruebas finales de alta disponibilidad
Esta fase reúne las tres demostraciones obligatorias.
Matriz de pruebas
Prueba 1. Migración planificada
Sin apagado
•	VM activa en HV01.
•	Migración hacia HV02.
•	Comprobación de continuidad.
•	Registro del tiempo de migración.
Prueba 2. Fallo del host
Reinicio
•	VM activa en HV01.
•	Simulación de pérdida de HV01.
•	Reinicio automático en HV02.
•	Medición del tiempo de recuperación.
Prueba 3. Continuidad de servicios
Redundancia
•	Deshabilitar WEB01 y comprobar nuevas conexiones a WEB02.
•	Deshabilitar RDS01 y comprobar nuevas conexiones a RDS02.
•	Verificar los perfiles centralizados.
Tabla de resultados
El alumnado deberá completar esta tabla con los resultados reales.
Prueba	Resultado esperado	Resultado obtenido
Live Migration	VM trasladada sin apagado	
Fallo HV01	VM reiniciada en HV02	
Fallo WEB01	WEB02 atiende nuevas peticiones	
Fallo WEB02	WEB01 atiende nuevas peticiones	
Fallo RDS01	RDS02 acepta nuevas sesiones	
Perfil centralizado	Perfil disponible al reconectar	
13. Fase 12. Documentación y conclusiones
El alumnado deberá entregar una memoria técnica que incluya:
155.	Diagrama de arquitectura.
156.	Inventario de máquinas virtuales.
157.	Tabla de direccionamiento IP.
158.	Configuración de las redes.
159.	Configuración de VMware y virtualización anidada.
160.	Configuración del dominio.
161.	Configuración del almacenamiento iSCSI.
162.	Validación y configuración del clúster.
163.	Configuración de NLB.
164.	Configuración de la granja RDS.
165.	Capturas de pantalla de las pruebas.
166.	Resultados y tiempos medidos.
167.	Problemas encontrados y soluciones aplicadas.
168.	Conclusiones sobre las diferencias entre migración, recuperación y redundancia de servicios.
Preguntas de reflexión
•	¿Por qué es necesario un almacenamiento compartido para esta arquitectura de clúster?
•	¿Qué diferencia hay entre una migración planificada y una recuperación tras fallo?
•	¿Por qué el reinicio de una VM no equivale a una migración en caliente?
•	¿Qué ocurre si falla el almacenamiento iSCSI?
•	¿Qué sucede si falla el controlador de dominio?
•	¿NLB garantiza que una sesión web existente sobreviva a la caída de un nodo?
•	¿Por qué dos Session Hosts no constituyen necesariamente una granja RDS de alta disponibilidad?
•	¿Qué elementos de la arquitectura representan puntos únicos de fallo?
•	¿Qué diferencias existen entre la alta disponibilidad de Hyper-V y la redundancia de servicios?
14. Evaluación propuesta
Apartado	Puntuación
Preparación de VMware y virtualización anidada	10 %
Dominio y conectividad	10 %
Hyper-V y almacenamiento iSCSI	15 %
Configuración y validación del clúster	15 %
Migración planificada	10 %
Recuperación ante fallo del host	15 %
IIS y NLB	10 %
Granja RDS y perfiles centralizados	10 %
Documentación y conclusiones	5 %
Total	100 %
15. Consideraciones técnicas importantes
Antes de implantar el laboratorio conviene tener en cuenta cinco aspectos:
1. Virtualización anidada: VMware debe exponer las extensiones de virtualización al sistema invitado. No todas las versiones y configuraciones ofrecen las mismas posibilidades.
2. Quórum del clúster: dos nodos necesitan una configuración de quórum adecuada. Se debe estudiar la incorporación de un testigo (witness), preferiblemente fuera de los nodos que se pretende proteger.
3. Redes: la red frontal no debería utilizarse indiscriminadamente para tráfico de almacenamiento, migración y clúster. Es importante separar funciones y documentar los requisitos de cada red.
4. Almacenamiento: si el servidor iSCSI está alojado en una máquina virtual dentro del mismo entorno VMware, constituye un posible punto único de fallo. La práctica debe documentarlo y explicar sus consecuencias.
5. Alta disponibilidad de RDS: la redundancia de Session Hosts debe complementarse con los componentes necesarios para la disponibilidad del Connection Broker y del almacenamiento de perfiles.
Conclusión: el laboratorio debe permitir distinguir claramente tres conceptos que a menudo se confunden: mover una VM mientras está funcionando, recuperar una VM después de perder su host y mantener disponibles los servicios para nuevas conexiones mediante servidores redundantes. Son mecanismos diferentes, con requisitos, tiempos de recuperación y limitaciones diferentes.
2.	donde consigo un windows server con hiper v?
3.	Puedes conseguir Windows Server con Hyper-V directamente desde Microsoft. Para tu laboratorio no necesitas comprar dos servidores físicos: puedes descargar una versión de evaluación e instalarla en dos máquinas virtuales de VMware.
1. Descargar Windows Server
 
Windows Server 2022 Evaluation
Recomendado para el laboratorio
•	Versión de evaluación de 180 días.
•	Incluye el rol Hyper-V.
•	Adecuado para practicar clústeres y servicios de Windows.
Descargar desde Microsoft 
 
Windows Server 2025 Evaluation
•	Versión más reciente de esta selección.
•	También incluye Hyper-V.
•	Evaluación de 180 días.
Descargar desde Microsoft 
2. Cómo instalar Hyper-V
Una vez instalado Windows Server en VMware:
7.	Abre Administrador del servidor.
8.	Selecciona Agregar roles y características.
9.	Selecciona Instalación basada en características o roles.
10.	Marca Hyper-V.
11.	Añade las herramientas de administración.
12.	Completa la instalación y reinicia.
También puedes hacerlo con PowerShell:
powershell
Install-WindowsFeature Hyper-V -IncludeManagementTools -Restart
Microsoft tiene la guía oficial: Instalar Hyper-V .
3. Cómo montaría tu laboratorio
Para tu práctica crearía:
•	VMware VM 1: HV01, Windows Server 2022.
•	VMware VM 2: HV02, Windows Server 2022.
•	VMware VM 3: FS01, almacenamiento iSCSI.
•	VMware VM 4: DC01, Active Directory y DNS.
Después instalaría Hyper-V en HV01 y HV02.
Importante Para ejecutar Hyper-V dentro de VMware necesitas virtualización anidada. Además, Microsoft advierte que Hyper-V anidado sobre hipervisores de terceros no constituye un escenario oficialmente probado por Microsoft. 
 
Microsoft Learn
+1
Mi recomendación: utiliza Windows Server 2022 Evaluation para los dos nodos, manteniendo la misma versión en ambos.
¿Quieres que te explique paso a paso cómo crear HV01 y HV02 en VMware Workstation, incluyendo RAM, CPU, discos y configuración de virtualización anidada?
4.	como hago esto NAS01 Windows Server 2025 Standard con experiencia de escritorio Servicios de archivos, iSCSI Target Server y SMB 3. Simula una cabina iSCSI y un NAS de perfiles. Dos NIC: frontal y almacenamiento.
5.	Configurar NAS01 en VMware con Windows Server 2025
NAS01 será una máquina virtual que simulará dos dispositivos de infraestructura:
1.	Cabina SAN: ofrecerá discos compartidos a HV01 y HV02 mediante iSCSI.
2.	NAS de perfiles: ofrecerá carpetas compartidas mediante SMB 3 para almacenar los perfiles de los usuarios de Escritorio remoto.
Vamos a montarlo paso a paso con Windows Server 2025 Standard con Experiencia de escritorio (Desktop Experience).
 
1. Crear la máquina virtual NAS01 en VMware
En VMware Workstation crea una máquina virtual nueva.
Configuración recomendada:
Recurso	Configuración
Nombre	NAS01
Sistema operativo	Windows Server 2025
Edición	Standard Desktop Experience
CPU	2 vCPU
RAM	4-6 GB
Disco 1	60 GB (sistema)
Disco 2	100 GB (iSCSI)
Disco 3	40 GB (perfiles SMB)
Adaptador de red 1	Frontal
Adaptador de red 2	Almacenamiento
 
Importante: los discos 2 y 3 deben ser discos virtuales independientes. No guardes los discos iSCSI dentro del disco del sistema operativo.
Configurar las dos tarjetas de red
Propongo esta distribución:
Adaptador	Dirección IP	Función
NIC frontal	192.168.10.20/24	Dominio, DNS y SMB
NIC almacenamiento	192.168.20.20/24	Tráfico iSCSI
La segunda red será un segmento aislado de VMware, compartido con las interfaces de almacenamiento de HV01 y HV02.
No configures una puerta de enlace predeterminada en la NIC de almacenamiento. Configura DNS únicamente en la NIC frontal.
2. Instalar Windows Server 2025
Instala Windows Server 2025 Standard con Experiencia de escritorio.
Una vez instalado:
3.	Cambia el nombre del servidor a NAS01.
4.	Configura las direcciones IP.
5.	Configura el DNS apuntando a DC01.
6.	Incorpora NAS01 al dominio ms.loc.
7.	Reinicia el servidor.
Para cambiar el nombre:
powershell
Rename-Computer -NewName NAS01 -Restart
Después configura las direcciones IP desde:
Server Manager → Local Server → Ethernet.
También puedes consultar las interfaces con:
powershell
Get-NetAdapter
Get-NetIPConfiguration
3. Preparar los discos adicionales
 
Abre:
Server Manager → Tools → Computer Management → Disk Management.
Deberías encontrar:
•	Disco 0: sistema operativo.
•	Disco 1: almacenamiento iSCSI.
•	Disco 2: perfiles SMB.
Para cada disco de datos:
11.	Pulsa con el botón derecho.
12.	Selecciona Online si está desconectado.
13.	Selecciona Initialize Disk.
14.	Elige GPT.
15.	Crea un volumen simple.
16.	Asigna una letra.
Distribución propuesta:
Disco	Letra	Etiqueta	Uso
Disco 1	E:	ISCSI_DATA	Discos virtuales iSCSI
Disco 2	F:	SMB_PROFILES	Perfiles de usuarios
Utiliza NTFS para estos volúmenes en este laboratorio.
Atención: inicializa y formatea únicamente los discos nuevos de NAS01, nunca los discos que posteriormente se presentarán a los nodos Hyper-V como LUN compartidas.
4. Instalar el servicio iSCSI Target Server
Esta es la parte que convierte NAS01 en una cabina de almacenamiento iSCSI.
 
Instalación gráfica
17.	Abre Server Manager.
18.	Selecciona Manage.
19.	Pulsa Add Roles and Features.
20.	Selecciona Role-based or feature-based installation.
21.	Selecciona NAS01.
22.	Despliega:
•	File and Storage Services.
•	File and iSCSI Services.
23.	Marca iSCSI Target Server.
24.	Pulsa Add Features.
25.	Instala y espera a que termine.
También puedes hacerlo con PowerShell como administrador:
powershell
Install-WindowsFeature FS-iSCSITarget-Server `
-IncludeManagementTools
Microsoft documenta este servicio para Windows Server 2025: Introducción al servidor de destino iSCSI .
5. Crear los discos virtuales iSCSI
Ahora creaMOS los discos que utilizarán HV01 y HV02.
La idea es que ambos hosts vean los mismos discos a través de la red de almacenamiento.
 
Distribución propuesta
Disco virtual	Tamaño	Función
CLUSTER01.vhdx	80 GB	Almacenamiento CSV
CLUSTER02.vhdx	10 GB	Segundo disco compartido de laboratorio
En NAS01 crea la carpeta:
powershell
New-Item -Path E:\iSCSI -ItemType Directory
Abre:
Server Manager → File and Storage Services → iSCSI.
Selecciona la opción para crear un nuevo disco virtual iSCSI.
Configura el primero:
•	Ubicación: E:\iSCSI
•	Nombre: CLUSTER01
•	Tamaño: 80 GB
•	Tipo: dinámico.
•	Destino: crear un nuevo destino.
Nombre del destino:
CL-HV-TARGET
Autorizar HV01 y HV02
En el apartado Access Servers debes autorizar los dos hosts Hyper-V mediante sus direcciones de almacenamiento:
Servidor	IP de almacenamiento
HV01	192.168.20.11
HV02	192.168.20.12
Esto es fundamental: los dos nodos deben poder conectarse al mismo destino iSCSI.
Crea el segundo disco virtual y asígnalo al mismo destino.
También puedes utilizar PowerShell:
powershell
New-IscsiVirtualDisk `
-Path "E:\iSCSI\CLUSTER01.vhdx" `
-Size 80GB

New-IscsiVirtualDisk `
-Path "E:\iSCSI\CLUSTER02.vhdx" `
-Size 10GB
Después crea el destino:
powershell
$initiators = @(
    "IPAddress:192.168.20.11",
    "IPAddress:192.168.20.12"
)

New-IscsiServerTarget `
-TargetName "CL-HV-TARGET" `
-InitiatorIds $initiators
Asigna ambos discos al destino:
powershell
Add-IscsiVirtualDiskTargetMapping `
-TargetName "CL-HV-TARGET" `
-Path "E:\iSCSI\CLUSTER01.vhdx"

Add-IscsiVirtualDiskTargetMapping `
-TargetName "CL-HV-TARGET" `
-Path "E:\iSCSI\CLUSTER02.vhdx"
Puedes comprobar la configuración con:
powershell
Get-IscsiServerTarget
Get-IscsiVirtualDisk
La documentación de Microsoft incluye los cmdlets disponibles: Módulo PowerShell iSCSI Target .
Precaución No conectes ni inicialices estos discos simultáneamente como discos independientes en los dos hosts. Deben gestionarse como almacenamiento compartido del clúster. Primero se conectan los iniciadores y después se incorporan los discos al clúster.
6. Configurar NAS01 como servidor de archivos SMB 3
Ahora utilizaremos el tercer disco, F:, para almacenar los perfiles de los usuarios de Escritorio remoto.
 
Crear la carpeta de perfiles
powershell
New-Item -Path F:\Perfiles -ItemType Directory
La ruta que utilizarán los servidores RDS será:
text
\\NAS01\Perfiles$
Crear el recurso compartido
Desde Server Manager:
31.	Entra en File and Storage Services.
32.	Selecciona Shares.
33.	Pulsa Tasks.
34.	Selecciona New Share.
35.	Elige SMB Share - Quick.
36.	Selecciona NAS01.
37.	Selecciona el volumen F:.
38.	Escribe la carpeta Perfiles.
39.	Nombre del recurso: Perfiles$.
40.	Configurar los permisos.
También se puede crear el recurso mediante PowerShell:
powershell
New-SmbShare `
-Name "Perfiles$" `
-Path "F:\Perfiles" `
-FullAccess "Administrators"
Este comando crea el recurso, pero todavía debe configurarse correctamente los permisos NTFS para los usuarios y el mecanismo de perfiles elegido.
¿Qué tecnología utilizar para los perfiles?
Tengo dos posibilidades:
•	User Profile Disks (UPD): discos VHDX asociados a los perfiles de las sesiones RDS.
•	FSLogix Profile Containers: contenedores de perfil centralizados en un recurso SMB.
7. Comprobar que NAS01 funciona correctamente
Hay que validar los dos servicios por separado.
Prueba A: iSCSI
Desde HV01 y HV02:
43.	Abre Server Manager.
44.	Entra en Tools.
45.	Abre iSCSI Initiator.
46.	Si pregunta si quieres iniciar el servicio, acepta.
47.	En Target escribe 192.168.20.20.
48.	Pulsa Quick Connect.
49.	Comprueba que aparece CL-HV-TARGET.
50.	Conecta el destino.
Comprueba desde PowerShell:
powershell
Get-IscsiTarget
Get-IscsiSession
Get-Disk
powershell
Test-NetConnection 192.168.20.20 -Port 3260
Prueba B: SMB
Desde Win11-1 o un servidor del dominio:
 Se abre el explorador de archivos y escribe:
text
\\NAS01\Perfiles$
También puedes comprobarse mediante:
powershell
Test-NetConnection NAS01 -Port 445
Y desde NAS01:
powershell
Get-SmbShare
Get-SmbServerConfiguration
El servicio SMB2/3 debe estar habilitado para utilizar SMB 3.
8. Esquema final de NAS01
Servidor Windows Server 2025
NAS01
Dominio ms.loc · 2 NIC
NIC 1 · Frontal
192.168.10.20
AD, DNS y SMB
NIC 2 · Storage
192.168.20.20
Tráfico iSCSI
Almacenamiento
Disco E: · 100 GB
Cabina iSCSI · CLUSTER01 y CLUSTER02
iSCSI
Disco F: · 40 GB
Carpeta F:\Perfiles
SMB 3
Clientes
HV01
192.168.20.11
HV02
192.168.20.12
Ambos acceden al destino iSCSI compartido
RDS01 y RDS02
Acceden a \\NAS01\Perfiles$ mediante SMB.
9. Documentación oficial para seguir
•	Microsoft: iSCSI Target Server en Windows Server 2025 .
•	Microsoft: laboratorio de implementación de almacenamiento iSCSI .
•	Límites y capacidades de iSCSI Target Server .




