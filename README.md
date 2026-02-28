# OpenClaw Global Hackathon - README

Este repositorio contiene una selección de skills para hackathons y una guía rápida de búsqueda web con Brave.

## Skills de hackathons.com.py
- hackathons-context: Define el contexto, objetivos y restricciones del hackathon.
- hackathons-create: Crear y estructurar proyectos/hackathons.
- hackathons-list: Listar hackathons disponibles, estados y resultados.

## Búsqueda Web con Brave
- Descripción: Usar el motor Brave Search a través de la API integrada en Moltbot para búsquedas rápidas sin sesgos de motores.
- Cómo usar:
  - Llamar a la función web_search con:
    - query: "<tu consulta>"
    - count: 5 (o el número deseado)
    - country: "US" (opcional)
    - search_lang: "en" (opcional)
    - ui_lang: "en" (opcional)
- Ejemplo:
  - web_search con { "query": "hackathons in Paraguay", "count": 5, "country": "PY", "search_lang": "es", "ui_lang": "es" }

> Nota: Brave Search es respetuoso con la privacidad y se puede usar desde la API de web_search de Moltbot.
