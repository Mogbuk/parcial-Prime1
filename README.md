# Parcial Práctico - Prime: Level 1 (VulnHub)

## Descripción
Este repositorio documenta la explotación completa de la máquina vulnerable **Prime: Level 1**, 
obtenida de VulnHub, como parte del parcial práctico de la asignatura Etica del Hacking

## Integrantes
- Adrian David San Juan
- Juan Sebastian Rojas Mosquera

## Profesor
Julian Barney

## Fecha
28 de noviembre de 2026

## Objetivo
Aplicar la metodología completa de pentesting (reconocimiento, enumeración, explotación y 
escalada de privilegios) para obtener acceso root sobre la máquina objetivo y capturar las 
dos banderas del reto: `user.txt` y `root.txt`.

## Entorno utilizado
| Máquina | Sistema Operativo | IP |
|---|---|---|
| Atacante | Kali Linux | 192.168.1.76 |
| Víctima | Prime: 1 (Ubuntu) | 192.168.1.70 |

## Resumen de la cadena de explotación
1. **Reconocimiento** con Nmap — puertos 80 (Apache) y 2222 (SSH) abiertos
2. **Enumeración web** con Gobuster — hallazgo de `secret.txt`, `image.php`, `index.php`, `/wordpress`
3. **Explotación de LFI** en `index.php` e `image.php` (parámetro `secrettier360`)
4. **Obtención de credenciales** vía LFI — lectura de `/etc/passwd` y `password.txt`
5. **Acceso inicial** como `www-data` mediante reverse shell inyectado en WordPress (Editor de Temas)
6. **Escalada a `saket`** — descifrado AES-256-ECB usando hash MD5 como clave
7. **Escalada a `root`** — abuso de binario con permiso `sudo NOPASSWD` y asignación de bit SUID a `/bin/bash`

## Estructura del repositorio

├── evidencias/ # Capturas, logs y archivos obtenidos durante la auditoría
│ ├── 01_nmap.txt
│ ├── 03_gobuster.txt
│ └── ...
├── shell.php # Reverse shell utilizado para el acceso inicial
└── README.md
