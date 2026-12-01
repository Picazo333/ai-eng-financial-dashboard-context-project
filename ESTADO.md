# ESTADO — ai-eng-financial-dashboard-context-project

_Actualizado: 30 nov 2026, 19:00 CDMX (UTC-6), por el Curador de Ramas (Ignacio Fuentes). Rama integradora `curaduria/integracion-30nov`._

## Qué es
Practice rules and context generation starting from a previous existing project

## Cómo arrancarlo
no hay script de arranque en la raíz; empezar por el README

## SHA de main previsto
- main antes del integrador: `bb5e431a28364211fd63a6ffa7c52400fb6055dc`
- punta del integrador sin este archivo: `d9ccd4a92ba3fcd0936d67ee3568fa82481b82a4`
- Al fusionar el PR integrador, main queda con el contenido de esta rama (el SHA final lo da el merge de Dominick).

## Qué entra a main con este integrador
- `feature/agent-skills` (fusionada)

## PRs y ramas que siguen vivos y por qué
- Ningún PR abierto se conserva.
- rama `feature/frontend-specs`: 4Geeks: rama citada por el LMS/TRACKER

## Pendiente de la decisión de Miguel (después de fusionar)
- cerrar PR #1: entra con este integrador
- borrar 1 ramas ya contenidas (cada una con tag `archivo/…-30nov`); lista en prs_30nov.csv / ramas_30nov.csv de la curaduría

## Qué secretos no van en el repo
- Claves de API (OpenAI, Anthropic, ElevenLabs, Google, etc.), tokens de GitHub y contraseñas: solo en variables de entorno o en el gestor de secretos.
- Archivos `.env` reales, correos personales, IDs de voz y audios de voces: fuera del repo.
- Si hace falta un ejemplo, `.env.example` con nombres de variables y sin valores.

## Dónde se retoma
- Dominick revisa y fusiona el PR integrador (sin force push).
- Después, con el sí de Miguel, se cierran/borran los elementos marcados; los que siguen vivos esperan lo indicado arriba.
