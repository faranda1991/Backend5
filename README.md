# Ruta · Copiloto de viajes

Web app móvil estática con interfaz inspirada en AgilTienda: fondo claro, acento naranja, tipografía Figtree, navegación inferior y acciones directas.

## Funciones
- Evaluación manual de ofertas por ingreso, comisión, combustible, kilómetros y tiempo.
- Cálculo de neto estimado y neto por hora.
- Registro de viajes y observaciones de ofertas vistas en la segunda cuenta.
- Estadísticas por zona basadas exclusivamente en observaciones propias.
- Prioridad: rentabilidad por hora, continuidad de demanda y regreso hacia Burzaco.
- Configuración inicial: Peugeot 208 1.5 TU4M 2014, mínimo $20.000, objetivo bruto diario $60.000, radio 3 km.
- Exportación de registros en JSON; datos locales en el dispositivo.

## Límites explícitos
- No está conectado a Uber ni lee automáticamente ninguna de las dos cuentas.
- No acepta viajes ni promete demanda futura.
- La comisión se ingresa por oferta; combustible y consumo son parámetros editables.
- No se precargan índices de demanda inventados. El historial se construye con observaciones reales ingresadas por el usuario.
- No incluye aún mapas reales, overlay sobre Uber ni ubicación en segundo plano.

## Migración futura
La lógica y los registros se mantienen en JSON para trasladarlos a Flutter. La versión Android podrá implementar un servicio flotante y permisos de ubicación cuando se desarrolle esa etapa.
