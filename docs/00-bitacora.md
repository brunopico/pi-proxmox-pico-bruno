# Bitacora de sesiones

La bitacora es el registro cronologico del trabajo. Anade una entrada al final
de cada sesion y conserva las anteriores. Escribe datos comprobables y enlaza
las evidencias utiles; evita frases generales como "he trabajado en Proxmox".

## Sesion 01 - 22-09-2026

- Objetivo: iniciar GitHub y la documentacion Markdown.
- Acciones realizadas: He seguido la guía de la primera sesión de GitHub y he ejecutado el script, que me ha creado el repositorio con las carpetas que pide el enunciado (README.md, .gitignore, docs/, scripts/, ansible/ y evidencias/).
- Decisiones y motivos: He dejado los nombres y las carpetas tal cual vienen en el enunciado, porque son obligatorios y así el profesor encuentra todo donde lo espera.
- Pruebas y resultados: Quería tener el repositorio con la estructura del enunciado. He ejecutado el script de la guía y la estructura se ha creado bien.
- Documentos o evidencias: [Ficha inicial](00-ficha-inicial.md).
- Incidencias y solucion o estado pendiente: Ninguna.
- Siguiente paso: Rellenar la ficha inicial y empezar la Fase 1 (inventario del equipo).

## Sesion 02 - 07-10-2026

- Objetivo: empezar la Fase 1, el inventario del equipo y ver si se puede instalar Proxmox (docs/01-inventario-hardware.md).
- Acciones realizadas: He arrancado el equipo con Debian Live desde un USB y he mirado sus características: Pentium G4560 (2 núcleos y 4 hilos), 8 GB DDR4 a 2400 MHz, tarjeta de red Realtek, BIOS ASUS 0810 y VT-x. Con eso he hecho un primer borrador de las tres preguntas y del reparto de recursos.
- Decisiones y motivos: Elijo la modalidad física para trabajar con el hardware real. Pienso instalar con ext4 sobre LVM y no con ZFS, porque ZFS gasta más RAM y solo tengo un disco y 8 GB. A cada invitado le doy 1 vCPU y el servidor lo haré con LXC porque consume menos que una VM.
- Pruebas y resultados: Quería comprobar que el equipo puede virtualizar. Lo he mirado en las especificaciones y en la BIOS y tiene VT-x, pero todavía no había guardado la salida de ningún comando.
- Documentos o evidencias: [Inventario de hardware](01-inventario-hardware.md).
- Incidencias y solucion o estado pendiente: En el borrador puse datos sin comprobar con comandos (el tipo de disco y cuántos módulos de RAM hay). Lo corregí en la sesión 03.
- Siguiente paso: Guardar las salidas de los comandos (lscpu, free, lsblk, df, ip, lspci, dmidecode y smartctl) y terminar el inventario.

## Sesion 03 - 13-10-2026

- Objetivo: terminar la Fase 1 con datos reales y dejar el inventario listo para entregar.
- Acciones realizadas: Desde Debian Live he guardado 11 salidas de comandos en evidencias/capturas-o-salidas/ (lscpu, free, lsblk, df, ip, lspci, systemd-detect-virt, dmidecode de memoria y de BIOS, smartctl y la velocidad de la red sacada de dmesg). Antes de subirlas he quitado los números de serie y el UUID del disco. Con esos datos he rehecho el inventario, el reparto de recursos y las fuentes, y he rellenado la ficha inicial y el README.
- Decisiones y motivos: El disco resultó ser un HDD y no un SSD, así que lo he puesto como componente más crítico en la pregunta 3: es lo que más va a ralentizar el laboratorio y, si falla, lo pierdo todo. La primera mejora sería cambiarlo por un SSD y la segunda la CPU. El dictamen es apto con condiciones, porque cumple los mínimos de Proxmox pero no lo recomendado en disco ni en red.
- Pruebas y resultados: `lscpu` muestra VT-x. `dmidecode` muestra 2 módulos de 4 GB en dual channel y `free -h` 7,6 GiB. `lsblk` da ROTA=1 y `smartctl` confirma que es un Toshiba de 7200 rpm con SMART correcto. La red va a 1 Gbps. `systemd-detect-virt` da none, o sea, es un equipo físico.
- Documentos o evidencias: [Inventario de hardware](01-inventario-hardware.md); [Ficha inicial](00-ficha-inicial.md); salidas en [evidencias](../evidencias/README.md).
- Incidencias y solucion o estado pendiente: En el borrador había puesto SSD y un solo módulo de RAM, y era un HDD con dos módulos; lo he corregido. El ethtool.txt salió vacío y saqué la velocidad de dmesg. El disco tiene 317 GiB de datos que se borrarán al instalar Proxmox y tengo que decidir qué hago con ellos. Las ranuras de RAM las saqué de la web de ASUS y de una tienda, me falta mirarlas en el manual. En la ficha me quedan el acceso del profesor, el servicio ASO y la red.
- Siguiente paso: Enseñar el inventario al profesor, decidir qué hago con los datos del disco, descargar la ISO de Proxmox 9.2 y empezar la instalación.

## Sesion 04 - 20-10-2026

- Objetivo: empezar la Fase 2, el diseño de la red (docs/02-diagrama-red.md).
- Acciones realizadas: He cambiado a modalidad virtualizada y voy a montar Proxmox en una VM de UTM en mi Mac. En UTM le he puesto dos redes a la VM: una host-only (192.168.20.0/24) para entrar a la web de Proxmox y una red compartida (NAT, 10.0.2.0/24) para tener salida a Internet. He hecho la tabla de direcciones, la de puertos, el diagrama y las medidas de aislamiento.
- Decisiones y motivos: Cambio a UTM porque no hay equipos suficientes en clase y además es muy lioso y harían falta varios switches. Uso UTM y no VirtualBox porque mi portatil es arm. Las máquinas invitadas van en la red compartida para que tengan Internet sin montar NAT en Proxmox. Las IPs son fijas: 192.168.20.10 y 10.0.2.100 para el nodo, 10.0.2.101 para srv-aso y 10.0.2.102 para cli-linux.
- Pruebas y resultados: Todavía no hay pruebas, porque esta fase es de diseño. He comprobado en UTM que las dos redes están configuradas (capturas).
- Documentos o evidencias: [Diagrama de red](02-diagrama-red.md); capturas red_hostonly_utm.png y red_compartida_utm.png.
- Incidencias y solucion o estado pendiente: El inventario del equipo físico ya no vale para la nueva modalidad, tengo que preguntar al profesor si lo rehago con los datos del Mac. Me falta elegir el servicio ASO y revisar la RAM. Me queda comprobar en el paso siguiente si UTM permite virtualización anidada de máquinas, si no me es posible usaré un Windows Server 2025 que tengo en la nube..
- Siguiente paso: Elegir el servicio ASO, ajustar la RAM de la VM e instalar Proxmox.

## Sesion 05 - 27-10-2026

- Objetivo: hacer la Fase 3, instalar Proxmox en la VM de UTM (docs/03-instalacion-proxmox.md).
- Acciones realizadas: He creado la VM en UTM con motor QEMU, 2 vCPU, 6 GB de RAM, 70 GB de disco y dos tarjetas (host-only y red compartida). He instalado Proxmox VE 9.2 para ARM64 con ext4 (LVM), la gestión en la tarjeta host-only con la IP 192.168.20.3 y he entrado al panel desde el navegador del Mac. He guardado las salidas de hostnamectl, ip -br addr, pveversion, df -h y la comprobación de KVM, y las capturas de UTM, del instalador, del panel, de la red y del almacenamiento.
- Decisiones y motivos: Probé el motor Apple Virtualization de UTM porque con un M4 permite virtualización anidada, pero no tiene red host-only y el diseño necesita dos tarjetas, así que me quedé con QEMU. Uso ext4 y no ZFS porque ZFS gasta más RAM y la VM solo tiene 6 GB. Como no hay virtualización anidada, srv-aso y cli-linux serán contenedores LXC.
- Pruebas y resultados: `pveversion` da pve-manager 9.2.9 y el panel abre en https://192.168.20.3:8006. `ls -l /dev/kvm` no existe y dmesg dice `HYP mode not available`, y una VM de prueba en Proxmox no arranca por falta de KVM.
- Documentos o evidencias: [Instalación de Proxmox](03-instalacion-proxmox.md); salidas y capturas en evidencias/capturas-o-salidas/.
- Incidencias y solucion o estado pendiente: El instalador obliga a poner gateway en la red de gestión y la host-only no tiene, puse 192.168.20.1 para seguir. Puse el hostname brunop.local en vez de pve-pico, lo cambiaré más adelante. La IP del nodo es la .3 y en el diseño puse la .10, tengo que dejarlo igual en los dos sitios.
- Siguiente paso: Configurar la red del diseño (vmbr1, gateway real y NAT con iptables), elegir el servicio ASO y preparar la plantilla Linux.

## Sesion 06 - 10-11-2026

- Objetivo: hacer la Fase 4, dejar el nodo preparado (almacenamiento, red, accesos y recursos) y aplicar las mejoras de la VM que pidió el profesor (docs/03-instalacion-proxmox.md).
- Acciones realizadas: En UTM he dejado el disco de tamaño fijo con `qemu-img` y he probado la interfaz SCSI. En Proxmox he creado `backup-lab` para las copias, he configurado la red del diseño (`vmbr0` con la .10 y `vmbr1` con 10.0.2.100 y salida a Internet), he puesto el NAT para los invitados y he cambiado los repositorios enterprise por el No-Subscription.
- Decisiones y motivos: Sigo con UTM porque en un Mac ARM VirtualBox tampoco tiene VT-x. De las cinco mejoras hago tres (paravirtualización, modo promiscuo y disco fijo). Cambio la IP del nodo a la .10 para que cuadre con el diagrama. Uso el repositorio No-Subscription porque es gratis.
- Pruebas y resultados: El panel abre en https://192.168.20.10:8006. La ruta por defecto va por 10.0.2.1, el ping al gateway funciona y `apt update` va sin errores. `nic1` está en modo promiscuo, la VM tiene 5,8 GiB de RAM y el disco ocupa 70 GiB.
- Documentos o evidencias: [Configuración base del nodo](03-instalacion-proxmox.md#fase-4-macos-utm-configuración-base-del-nodo); salidas y capturas en evidencias/capturas-o-salidas/.
- Incidencias y solucion o estado pendiente: Con el disco en SCSI la VM no arrancaba porque no veía el disco. Volví a VirtIO y el profesor me dijo que vale. Los repositorios enterprise daban error 401 y los cambié por el No-Subscription. El ping a Internet no responde porque el centro lo bloquea por sus políticas, pero `apt update` descarga bien.
- Siguiente paso: Actualizar los paquetes, descargar una plantilla LXC ARM64 y preparar la plantilla Linux.

## Sesion 07 - 17-11-2026

- Objetivo: pasar el laboratorio a mi portátil con Debian y VirtualBox, que es lo que quería el profesor, y volver a hacer las fases 3 y 4 (docs/03-instalacion-proxmox.md).
- Acciones realizadas: Primero guardé cómo estaba todo en el Mac con la etiqueta `utm-macos-fase4` y me hice la rama `virtualbox-debian` para no machacar nada. Instalé VirtualBox, creé la red host-only `vboxnet0` y la VM `pve-pico` (3 vCPU, 4 GB, 70 GB, EFI, virtio-scsi, virtio-net y VT-x anidado) e instalé Proxmox VE 9.2 amd64. Después configuré `vmbr0` y `vmbr1` con NAT, puse el repositorio No-Subscription, creé `backup-lab` e hice las cinco mejoras de la VM.
- Decisiones y motivos: Cambio de equipo porque en VirtualBox sí tengo VT-x anidado y KVM, y así `srv-aso` puede ser una VM. Le bajo la RAM a la VM a 4 GB porque el portátil solo tiene 7,6 GiB. Uso la Red NAT y no el NAT normal porque el normal no contestaba detrás del bridge.
- Pruebas y resultados: El SHA256 de la ISO coincide. `/dev/kvm` existe y `pveversion` da 9.2.2. El panel abre en https://192.168.20.10:8006, el ping a 10.0.2.1 va, `deb.debian.org` se resuelve y `apt update` va sin errores. El disco sale como `fixed default`.
- Documentos o evidencias: [Fases 3 y 4 en VirtualBox](03-instalacion-proxmox.md#fases-3-y-4-debian-virtualbox); salidas y capturas en evidencias/virtualbox/.
- Incidencias y solucion o estado pendiente: Bastantes: Secure Boot (lo arreglé firmando con MOK), VT-x anidado en gris (`VBoxManage`), me equivoqué con el hostname en el instalador, puse los adaptadores al revés, el NAT normal no iba (cambié a Red NAT), la regla MASQUERADE salía repetida y el disco se creó dinámico (`clonemedium`). Lo explico todo en el documento.
- Siguiente paso: Actualizar los 213 paquetes, bajar las plantillas y crear `srv-aso` y `cli-linux`.

## Sesion 08 - 23-11-2026 (en casa)

- Objetivo: hacer lo que me dijo el profesor en la nota de seguimiento de la fase 4: actualizar el nodo y ajustar el margen de memoria.
- Acciones realizadas: Actualicé el nodo con `apt full-upgrade` (225 paquetes) y lo reinicié porque venía un kernel nuevo. Cambié el reparto de RAM para usar los 3,8 GiB que ve el nodo. También empecé a rellenar la memoria técnica, pero el profesor nos dijo luego que todavía no había que rellenarla, así que la he dejado como estaba.
- Decisiones y motivos: El servicio ASO todavía no lo he elegido. Al calcular la RAM uso lo medido (3,8 GiB) y no los 4 GB que le puse a la VM.
- Pruebas y resultados: La actualización terminó sin errores. Después de reiniciar, `pveversion` da 9.2.32 con el kernel 7.0.14-30, la red y los almacenamientos siguen igual, `/dev/kvm` sigue existiendo y no queda ningún paquete por actualizar. El margen de RAM queda en 0,8 GiB.
- Documentos o evidencias: [actualización del nodo](03-instalacion-proxmox.md#9-actualización-del-nodo); pve-upgrade.txt y pve-tras-upgrade.txt en evidencias/virtualbox/.
- Incidencias y solucion o estado pendiente: Ninguna en la actualización. Me queda elegir el servicio ASO y poner su puerto.
- Siguiente paso: Completar lo que el profesor ha añadido a la fase 4 y luego empezar la fase 5.

## Sesion 09 - 24-11-2026

- Objetivo: completar lo que el profesor ha añadido a la fase 4 (discos, almacenamientos, cuentas y la prueba de acceso limitado) y quitar lo de la memoria técnica, que no había que rellenar todavía.
- Acciones realizadas: He dejado la memoria técnica como estaba al principio. He sacado los discos y el LVM con `lsblk`, `findmnt /`, `pvs`, `vgs` y `lvs`, he hecho la tabla de discos y la de almacenamientos con su backend y el disco que los sostiene, y he limitado `backup-lab` a mi nodo. He probado la ventana de subir una ISO. He creado la cuenta `alumno-lectura@pve` y el rol `AulaLectura` (solo `Sys.Audit`), lo he asignado en `/nodes/pve-pico` sin propagar, he hecho las pruebas y luego he quitado el permiso. También he borrado la cuenta `bruno@pve`, que creé en clase para una prueba y ya no usaba.
- Decisiones y motivos: Para copias sigo con `backup-lab`, que ya existía y coincide con el diseño, en vez de crear otro. Las pruebas de la cuenta las hago en una ventana privada y no con root, porque con root se puede todo y no se demuestra nada. La cuenta y el rol los dejo creados pero sin permisos hasta que el profesor diga que ya no se usan.
- Pruebas y resultados: Sin rol la cuenta no veía el estado del nodo. Con el rol veía el resumen y el `status`, pero el `syslog` daba 403 por falta de `Sys.Syslog`. Después de quitar el permiso el `status` volvió a dar 403. En `lvs` el thin pool está al 0 % de datos y al 1,58 % de metadatos.
- Documentos o evidencias: [Fase 4 en VirtualBox](03-instalacion-proxmox.md#6-repositorios-y-almacenamiento); pve-discos-fase4.txt, pve-cuenta-lectura.txt y las capturas de discos, ISO, permisos y acceso en evidencias/virtualbox/.
- Incidencias y solucion o estado pendiente: La primera vez la cuenta no podía ver nada ni con el rol. Con `pveum acl list` vi que la asignación no se había creado. La volví a hacer con `pveum acl modify` y ya funcionó. También hice unas pruebas sin darme cuenta en la ventana normal, que tenía la sesión de root, y el `syslog` sí se leía. Las repetí en la ventana privada con la cuenta limitada.
- Siguiente paso: Empezar la fase 5: bajar las plantillas y preparar la plantilla Linux.

## Sesion 10 - 25-11-2026

- Objetivo: terminar las correcciones que me puso el profesor en la nota de seguimiento de la fase 4 y volver a subir la memoria técnica. Lo subo hoy porque el profesor me ha dado permiso.
- Acciones realizadas: He repasado una por una las correcciones de la nota: el nodo está actualizado y comprobado después del reinicio, el margen de RAM ya está calculado con los 3,8 GiB que ve el nodo y el servicio ASO todavía no lo he elegido. Lo único que faltaba era la memoria técnica. La había quitado en la sesión 09 porque entendí que todavía no tocaba, pero he vuelto a subir la versión que tenía rellenada y le he añadido lo que hice en la sesión 09 (la revisión de discos, los permisos y la cuenta de solo lectura). También he puesto en el diseño de red y en la ficha que el nodo ve 3,8 GiB de los 4 GB de la VM.
- Decisiones y motivos: Subo la memoria porque no sobra: el profesor en la nota decía que la memoria seguía como plantilla y que faltaba recoger lo que ya había construido, y en la guía de la fase 1 pone que en la sesión 3 ya había que concretar la necesidad, el alcance, los requisitos y los riesgos en la ficha y en la memoria. Las fases que todavía no he hecho (de la 5 en adelante) siguen como pendientes en la memoria.
- Pruebas y resultados: He comprobado que todos los enlaces de la memoria van a documentos y evidencias que existen, y que los datos (versión 9.2.32, 3,8 GiB, 0,8 GiB de margen, cuentas y almacenamientos) son los mismos que en el 03 y en las evidencias.
- Documentos o evidencias: [Memoria técnica](10-memoria-tecnica.md), [diseño de red](02-diagrama-red.md) y [ficha](00-ficha-inicial.md).
- Incidencias y solucion o estado pendiente: Ninguna. Sigue pendiente elegir el servicio ASO y poner su puerto.
- Siguiente paso: Revisar bien que la fase 4 esté completa y bien y empezar la fase 5: bajar las plantillas y preparar la plantilla Linux.

## Sesion 11 - 01-12-2026

- Objetivo: volver a revisar la fase 4 con la página del profesor y hacer también los apartados que pone "solo si se acuerda en clase".
- Acciones realizadas: Me faltaban dos explicaciones en la parte de los discos (la diferencia entre el disco del portátil y el VDI que ve Proxmox, y por qué `df -h` no enseña el espacio libre) y he cambiado la primera fila de la prueba de acceso para que sea iniciar sesión sin ACL. Después he hecho el apartado 1.4: he añadido un segundo disco virtual de 20 GB (`pve-datos.vdi`), lo he formateado en ext4 desde Proxmox y lo he dado de alta como `copias-disco`, solo para copias. Y el 3.3: he activado el firewall de Proxmox con tres reglas para el panel, el SSH y el ping desde la host-only. También he subido una ISO a `local` para comprobar que se puede, porque antes solo había abierto la ventana, y he sacado la captura de `local-lvm`, que no tiene la opción.
- Decisiones y motivos: Hago todos los apartados opcionales para tener la fase completa. Las copias pasarán a `copias-disco` porque así no están en el mismo disco virtual que el sistema. Antes de activar el firewall dejé abierta la consola de VirtualBox por si me quedaba sin acceso que ya me pasó una vez configurando un firewall en las prácticas y perdí el acceso al servidor de un cliente.
- Pruebas y resultados: El disco nuevo salió como `sdb` (lo reconocí por el tamaño). Después de crear `copias-disco` y de reiniciar el nodo, sigue montado en `/mnt/pve/copias-disco` y activo. Con el firewall activado, el panel, el SSH y el ping funcionan y el puerto 111 sale cerrado desde Debian aunque en el nodo esté escuchando. La ISO se subió con `TASK OK` y sale en `local` → ISO Images. Al final he repasado otra vez la fase 4 con la página del profesor, porque hoy era el último día: he puesto las columnas de las tablas con los mismos nombres que pide, he añadido que las cuentas de los invitados las apuntaré al crearlos y que el reparto deja administrar el nodo con los dos invitados encendidos, y he actualizado el espacio libre después de subir la ISO.
- Documentos o evidencias: [Fase 4 en VirtualBox](03-instalacion-proxmox.md#6-repositorios-y-almacenamiento); pve-disco2-*.txt, pve-firewall-*.txt, pve-iso-subida.txt y las capturas disco2_*.png, firewall_*.png, iso_*.png y lvmthin_sin_iso.png en evidencias/virtualbox/.
- Incidencias y solucion o estado pendiente: En la regla del ping puse la red en Destino en vez de en Origen, lo vi en `cluster.fw` y lo cambié. Al probar el firewall con el puerto 3128 salía abierto, porque Proxmox deja abiertos para la red local los puertos de administración; lo repetí con el 111. Sigue pendiente elegir el servicio ASO.
- Siguiente paso: Empezar la fase 5: bajar las plantillas y preparar la plantilla Linux.

Anadir una entrada con esta estructura en cada sesion. El historial de
GitHub registra los commits; no hace falta incluir el hash del propio
commit dentro de su entrada de bitacora.

[Volver al indice](../README.md)
