Mini Shell en C con soporte para Pipes
Este proyecto implementa un intérprete de comandos simple escrito en C. Permite ejecutar instrucciones del sistema Linux utilizando fork(), execvp() y pipe(), 
logrando la ejecución tanto de comandos individuales como comandos encadenados mediante el operador pipe (|).

Características principales

1. Ejecución de comandos del sistema utilizando procesos hijo.
2. Soporte para comandos simples (sin argumentos o con múltiples argumentos).
3. Soporte para pipes, permitiendo ejecutar comandos encadenados:
4. Manejo básico de errores al ejecutar comandos.
5. Detección del comando exit para finalizar la ejecución del shell.
6. Separación modular de funciones:
      Identificación de tipo de comando.
      Tokenización de cadenas.
      Separación de comandos ligados por pipe.

Estructura del programa
El programa se divide en funciones para hacer más claro el procesamiento:
1. identificarSalida() – Detecta si el usuario escribió exit.
2. determinarCaso() – Determina si el comando lleva o no pipe.
3. desglosarComandos() – Separa un comando simple en argumentos.
4. desglosarPipe() – Separa comandos antes y después del operador |.

La ejecución del pipe se logra mediante:
1. Creación de tuberías con pipe().
2. Duplicación de descriptores con dup().
3. Ejecución de cada comando en procesos hijo independientes.

Requisitos
1. Sistema operativo tipo Unix/Linux.
2. Compilador C compatible con POSIX (GCC recomendado).

Compilación
  Ejecuta:
      gcc Shell.c -o shell

Uso
  Ejecuta el mini–shell:
      ./shell


Ejemplos:

Comandos simples
ls -l
date
whoami

Comandos con pipe
ls -l | grep .c
cat archivo.txt | wc -l

Salir del programa
exit
