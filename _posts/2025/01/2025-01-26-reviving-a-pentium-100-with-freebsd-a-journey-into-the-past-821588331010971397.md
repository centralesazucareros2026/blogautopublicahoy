---
layout: post
title: 'Reviviendo un Pentium 100 con FreeBSD: Un viaje al pasado'
date: '2025-01-26T01:50:00.005Z'
author: Pedroso Publishing Company LLC
tags: []
---

## **Originalmente publicado en 2006.**

En el mundo de la tecnología, a menudo descartamos viejas máquinas sin un segundo pensamiento, asumiendo que ya no tienen ningún propósito útil. Pero a veces, estas reliquias olvidadas tienen potencial oculto. Este post es para cualquiera que haya mirado alguna vez a un viejo ordenador, lo destrozó, y se preguntó si todavía podría servir un propósito. En nuestro caso, trajimos una máquina Pentium 100 de vuelta a la vida instalando FreeBSD, y la experiencia fue educativa y sorprendentemente gratificante.

#### La configuración: un pene 100 del pasado

La máquina en cuestión era un viejo Pentium 100 MHz con sólo 46 MB de RAM y un disco duro de 728 MB. Una verdadera reliquia de finales de los 90, este PC había sido relegado desde hace mucho tiempo a un rincón polvoriento, olvidado por la mayoría. Sin embargo, con la liberación de FreeBSD 4.5, decidimos darle otra oportunidad. FreeBSD es conocido por su estabilidad y rendimiento, incluso en hardware antiguo, lo que lo convierte en el candidato perfecto para este proyecto.

#### El proceso: Instalar FreeBSD en el hardware Vintage

Comenzamos el proceso instalando el disco duro en un sistema Pentium II más moderno (con 64 MB de RAM) para facilitar la instalación. La máquina fue configurada para arrancar desde CD-ROM, que fue un paso esencial ya que el viejo Pentium 100 no tenía la capacidad de arrancar desde unidades USB modernas.

Una vez que el sistema estaba funcionando, utilizamos el instalador integrado de FreeBSD para crear dos particiones:

- Una partición de 32 MB para el intercambio.
- El resto de 684 MB se asignó a la partición raíz (/) para el sistema de archivos FreeBSD.

Después de configurar las particiones, elegimos instalar las **vsftpd** Servidor FTP. Esta decisión fue motivada por la necesidad de acceso no anónimo a la máquina, lo que nos permitió transferir archivos de forma segura desde y hacia el servidor.

Una vez terminada la instalación, nos discapacitamos **sendmail**, que no era necesario para nuestro caso de uso. Para la configuración de redes, usamos el `/stand/sysinstall` comando, seleccionando las opciones de networking apropiadas. Al final, teníamos un servidor FreeBSD que funcionaba en una antigua pieza de hardware, sin un solo pinchazo.

#### Los resultados: éxito en el hardware Vintage

Fue realmente satisfactorio ver el viejo Pentium 100 funcionando sin problemas con FreeBSD. La máquina recibió un nuevo contrato de arrendamiento de la vida, y el rendimiento fue sorprendentemente bueno, considerando sus humildes especificaciones. Lo que parecía un hardware anticuado e inutilizable ahora tenía un propósito de nuevo. Fuimos capaces de establecer servicios FTP y ejecutar un sistema confiable y seguro con una huella mínima.

#### Pensamientos Finales: Repurposing Old Machines

Este pequeño proyecto reafirmó una lección importante: nunca subestime el poder del hardware antiguo, especialmente cuando se combina con un sistema operativo robusto como FreeBSD. Estas máquinas, que muchos considerarían obsoletas, todavía pueden ser muy útiles para tareas ligeras, pequeños servidores, o incluso como experiencia de aprendizaje.

Esperamos que esta pequeña historia sirva de guía útil para otros que buscan revivir sus antiguos PCs. Si usted tiene un proyecto similar en mente, no dude en dar a FreeBSD un intento. Usted podría estar sorprendido de lo que estos sistemas “obsoletos” todavía pueden lograr.

Un agradecimiento especial **Emiliano Gavilán** por inspirarnos con sus escritos en traer viejos sistemas de vuelta a la vida. Y por supuesto, un gran agradecimiento a la **Equipo FreeBSD** para desarrollar un sistema operativo tan increíble que sigue demostrando su valor, incluso en las máquinas más antiguas.

#### Reproducción y reconocimientos

Este documento puede reproducirse en su totalidad o en parte. Si usted está citando o compartiendo esto, por favor recuerde acreditar la fuente.

Para cualquiera interesado en configurar **vsftpd** en FreeBSD, mira este fantástico [tutorial vsftpd](http://www.vsftpdrocks.org/package/) para guiarte a través del proceso.
