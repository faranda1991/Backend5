# Copiloto · Radar de viajes

Web app móvil estática para evaluar ofertas y planificar una jornada de conducción.

## Estructura
- `index.html`: interfaz flotante y lógica frontend.
- `config.json`: criterios iniciales editables.
- `data/zonas.json`: datos de zonas de ejemplo (ficticios).

## Estado actual
- Demo funcional con carga manual de ofertas.
- Calcula comisión estimada, combustible, neto y neto/hora.
- Permite configurar tarifa mínima, objetivo, radio, combustible, consumo y comisión.
- Guarda ajustes en localStorage del dispositivo.
- No inicia sesión en Uber, no lee cuentas, no extrae ofertas ni acepta viajes.
- Los índices de demanda son ficticios: no deben usarse para decidir viajes reales.

## Próxima integración
Sustituir el archivo JSON de ejemplo por datos legítimamente disponibles (exportación/registro manual o API autorizada), guardar observaciones por zona y franja horaria, y crear un motor de puntuación que priorice ganancia neta por hora, demanda observada, kilómetros vacíos y regreso hacia Burzaco.

## Migración a Flutter
Mantener los mismos contratos JSON. En Flutter, mover el cálculo a una clase de dominio pura y reemplazar localStorage por almacenamiento local (por ejemplo, SQLite/SharedPreferences). La interfaz puede reconstruirse como overlay solo si Android concede los permisos correspondientes.
