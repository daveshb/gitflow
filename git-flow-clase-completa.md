# Clase Completa de Git Flow

## 1. Introducción
Git Flow es un modelo de ramificación que define un flujo claro de trabajo en proyectos colaborativos. Su objetivo es mantener el código estable, ordenar el desarrollo y reducir errores en producción.

![Git Flow Diagram](flow.webp)

---

## 2. Ramas principales

### main
- Contiene únicamente versiones estables listas para producción.
- No se trabaja directamente sobre esta rama.
- Solo recibe merges desde ramas `release` o `hotfix`.

### develop
- Rama donde se integra todo el desarrollo activo.
- Es la base para crear ramas de nuevas funcionalidades.
- Representa la próxima versión del producto.

---

## 3. Feature Branches

### Propósito
Se utilizan para desarrollar funcionalidades nuevas sin afectar el trabajo del resto del equipo.

### Creación
```bash
git checkout develop
git pull
git checkout -b feature/nueva-funcionalidad
```

### Convenciones de nombres
- feature/login-page
- feature/JIRA-102-add-auth

Reglas:
- Minúsculas
- Descriptivas
- Usar guiones

---

## 4. Pull Requests (PR)

Un Pull Request permite revisar el código antes de integrarlo a `develop`.

### Qué debe incluir un PR
- Título claro
- Descripción del objetivo
- Pasos para probarlo
- Link al ticket asociado

Ejemplo:
```md
## Qué se hizo
Se añadió validación de login

## Cómo probar
1. Ir a /login
2. Ingresar credenciales
3. Verificar redirección
```

---

## 5. Code Review

La revisión de código garantiza calidad y consistencia.

### Checklist
- Código funciona correctamente
- No rompe funcionalidades existentes
- Buen naming y estructura
- No hay duplicación
- Hay tests si aplica

### Tipos de feedback
- Comentarios de mejora
- Cambios obligatorios
- Reconocimiento positivo

---

## 6. Mensajes de Commit

Se recomienda usar Conventional Commits:

Formato:
```
tipo: descripción breve
```

### Tipos comunes
- feat: nueva funcionalidad
- fix: corrección de bug
- refactor: mejora interna
- docs: documentación
- chore: tareas menores

Ejemplos:
```bash
feat: add search component
fix: resolve crash on payment
refactor: simplify auth logic
```

---

## 7. Release Branch

Se usa cuando `develop` está listo para preparar un release.

```bash
git checkout develop
git checkout -b release/1.0.0
```

Aquí solo se permiten:
- Correcciones menores
- Ajustes de versión
- Documentación

Luego se mergea a:
- main
- develop

---

## 8. Hotfix Branch

Para arreglos urgentes en producción:

```bash
git checkout main
git checkout -b hotfix/fix-critical-bug
```

Luego se mergea a:
- main
- develop

---

## 9. Buenas prácticas recomendadas
- No trabajar directamente en main
- Mantener PR pequeños
- Commits frecuentes y claros
- Siempre pasar tests antes de mergear
- Revisiones obligatorias antes de integrar

---

## Resumen del flujo

main: producción estable  
develop: integración del equipo  
feature: nuevas funcionalidades  
release: preparar versiones  
hotfix: arreglos urgentes  

---
