# 60 - Linux

Clase del día 20261212

Apuntes de clase actualizada a 202610
Jesus Garrido

- [60 - Linux](#60---linux)
- [Historia](#historia)
- [Principios de diseño](#principios-de-diseño)
- [Procesos](#procesos)
  - [Grafo de estados](#grafo-de-estados)
  - [Señales](#señales)
  - [Dispatcher](#dispatcher)
- [Memoria](#memoria)
- [Entrada Salida](#entrada-salida)
  - [Dispositivos de red](#dispositivos-de-red)
  - [Gestores](#gestores)
  - [Gestión de ficheros](#gestión-de-ficheros)
  - [Sistema de directorios](#sistema-de-directorios)


# Historia

Nace en el MIT en los 60. Sistema compartido y potente capaz de compartir datos con usuarios. Nace Multics.
Ken Thompson escribió un juego de naves espaciales, era un juego pesado y le pidieron que quitara el juego del ordenador del trabajo. Llevó el juego a un PDP-7. Y junto con Dennis Ritchie escribió un sistema inspirado en multics: Unix (porque no soportaba múltiples usuarios).
en 1973 escriben el código de unix en C.
PDP-11 es un ordenador muy extendido en las compañías telefónicas. Los ordenadores viejos los donaban a las universidades, también para fomentar el uso de sus sistemas. Sobre estos sistemas se desarrollan las diferentes versiones de unix.
En Berkeley se publica (sobre la última versión libre) su propia versión no comercial: BSD.

Se intentan unificar los diferentes sistemas Unix. IEEE desarrolla POSIX como la interfaz estándar de los sistemas operativos, hoy día windows es el único que no la utiliza para nada. El estándar se sigue actualizando. El vigente es de 2023. Aunque el del test es el estándar 1003.1 (En su revisión 1003.1-2024).
Las diferentes variantes de unix eran sistemas grandes, complejos y caros. En 1987 Tanenbaum desarrolla Minix como un sistema operativo para estudiantes. Hoy en día hay versiones para IBM, Solaris, HP-UX, OSx y diferentes BSD. OSx es una distro de un sistema operativo Darwin, con un núcleo Mach+BSD. Linux no está certificado, es sólo un sistema tipo UNIX muy compatible con POSIX.

Linus Torvalds desarrolla un proyecto para hacer una copia de Minix abierta y pública. Hoy día mantiene el núcleo de linux. Normalmente no hay cambios sustanciales en las major number. Suelen sacar versión cada 9 ó 10 semanas.

Linux es libre y abierto y no se cobra. Se puede cobrar por el soporte.

# Principios de diseño
Es software libre con licencia GPLv2. Es portable y funciona en múltiples arquitecturas. Es multi usuario y multiprocesador. Es compatible (en gran medida) con POSIX.

Linux es solo un núcleo. Existen distribuciones, siendo las mas populares la familia debian, redhat y arch. Algunas distribuciones (live) son capaces de arrancar sin instalar o modificar nada en el disco duro.

# Procesos

## Grafo de estados
Hay un grafo de estados, no se ha preguntado nada sobre cómo es el workflow. La simplificación de linux está en no diferenciar en el swap, donde algunos procesos se llevaban a swap para ahorrar memoria.

## Señales
POSIX incluye señales para interactuar con procesos. La mas famosa es SIGKILL.

## Dispatcher
Funciona por prioridades y quantos. CAda prioridad tiene un quanto distinto. También incorpora nice numbers para prioridad. Desde 2023 añade plazos virtuales para mejorar la latencia. Cada vez es mas fácil que un procesador tenga varios núcleos y que sea mas complicado ahogar un núcleo con procesos. También existe la opción de que un proceso se ejecute en tiempo real con el PREEMPT_RT.

En cuanto a la planificación, los nice numbers permiten cambiar la prioridad. Las prioridades 0-99 se plantean como real-time, mientras que las demás se plantean como usuario.

# Memoria
Usa memoria virtual con paginación bajo demanda y anticipada. El kernel se carga sin paginación. Cada página tiene su entrada.
> Las preguntas de examen son de los modelos básicos de Tanenbaum, no de los sistemas modernos con las últimas particularidades

La memoria causa dos accesos, uno para buscar la tabla de página asociada y otra para las páginas. Últimamente hay una caché para estas cosas. Los algoritmos usados que se deben conocer son LRU, Reloj. Linux permite en 64bits, 4 niveles de paginación, y desplazamiento. En linux 4, se incluyó 4 niveles para trabajar con tablas pequeñas.

Linux también implementa el sistema de buddies para asignar memoria

# Entrada Salida
Linux sigue usando todo por ficheros, también en los dispositivos de entrada salida. Esto también aplica al sistema de permisos. Las tarjetas de red son ficheros distintos. Tradicionalmente los dispositivos pueden ser de bloque o de carácter como forma de transmisión de información. Los dispositivos de red son un dispositivo distinto, fundamentalmente porque necesitan de un protocolo para funcionar.

Los dispositivos por carácter se acceden secuencialmente sin direccionamiento.

## Dispositivos de red
Requieren de ciertos tratos y para linux es mejor abrir un socket y que sea este el que se comunica. (salvo que seas un valiente). 

## Gestores
Históricamente ha habido diferentes gestores como CFO NOOP o Deadline. Actualmente se usa mq-deadline para plazos de RW, BFO como reparto proporcional en discos lentos, none no planifica y si se utiliza. Se puede consultar y cambiar en /sys/block/<disco>/queue/scheduler. Algunos están pensados para usarse con dispositivos hardware modernos.

A pesar de que linux funciona muy síncrono. Se han implementado métodos para trabajar asíncrono.

## Gestión de ficheros
Es una parte de E/S y tiene funciones concretas como búsqueda de ficheros, asignación de bloques, etc. Existen numerosos sistemas como nfs, vfs, ext {2,3,4}. Otros sistemas son xfs, btrfs o ZFS

## Sistema de directorios
Mira, te lo sabes. Todo es un fichero, los directorios son un fichero y no tiene poco mas que el nombre y el inodo del fichero. En teoría es un árbol, pero luego llegan los links y se lo cargan. Un link duro no puede cambiar de fs, un link simbólico si. En linux puedes montar un sistema de ficheros en cualquier parte del sistema de directorios.

Un inodo contiene: modo, Nlinks, Uid, Gid, Tamaño, Addr (primeros bloques, y los indirectos simple, doble y triple), Gen (veces que se ha usado el inodo), {A,M,C}time (tiempo de acceso, modificación y modificación del i-nodo)

ext4 usa extends para direccionar cadenas de bloques consecutivos.

Linux abstrae el sistema de directorios del sistema de ficheros.