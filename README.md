# Ansible Docker Lab

Práctica de Ansible que simula servidores usando contenedores Docker.

## 🎯 Objetivo

Automatizar la instalación de **nginx** en múltiples "servidores" simulados con Docker y desplegar una página web personalizada.

## 🧰 Requisitos

- Docker
- Docker Compose
- Ansible

## 📁 Estructura del proyecto

```
ansible-docker-lab/
├── Dockerfile
├── docker-compose.yml
├── ansible.cfg
├── inventory.ini
├── playbook.yml
└── site/
    └── index.html
```

## 🚀 Instrucciones de uso

### 1. Construir y levantar los contenedores

```bash
docker compose up --build -d
```

### 2. Probar la conexión con los nodos

```bash
ansible -i inventory.ini all -m ping
```

### 3. Ejecutar el playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

### 4. Verificar el resultado

```bash
curl http://localhost:2222
curl http://localhost:2223
```

## 📝 Notas

- Los contenedores simulan dos servidores (`node1` y `node2`) con Ubuntu 24.04 y SSH habilitado.
- El usuario SSH es `ansible` con contraseña `ansible`.
- Las advertencias de SSH están desactivadas via `StrictHostKeyChecking=no`.
