# Práctica 8: Uso de Ansible para automatizar tareas en servidores

## Objetivo

Automatizar la instalación y configuración de aplicaciones en 5 servidores
Ubuntu (contenedores Docker) usando Ansible.

## 1. Construir la imagen y levantar los 5 servidores

```bash
docker compose up -d --build
docker ps
```

## 2. Verificar la conexión con Ansible

```bash
ansible servers -m ping
```

## 3. Ejecutar el playbook

```bash
ansible-playbook playbook.yml
```

El playbook automatiza:

- Actualización de los paquetes APT del sistema operativo.
- Creación del usuario `itla` en cada servidor.
- Creación de la carpeta `app`.
- Creación del archivo `hola.txt` dentro de `app`.
- Instalación de `cowsay` y `htop`.

## Captura de pantalla de la ejecución exitosa

![Ejecución exitosa](screenshot.png)
