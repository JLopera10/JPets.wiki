# Generales

- Todo cambio debe pasar por un Pull Request; nada de push directo a main.

- El código debe cumplir con la guía de estilo definida en [[Guía de estilo de programación]]

- Todo cambio relevante debe venir acompañado de tests unitarios o de integración.

- Los mensajes de commit deben ser descriptivos.

# Rutas

- Cada ruta debe estar asociada a una vista.

- Agrupar rutas por aplicación usando include().

- Nombrar las rutas con name="app_viewname" para fácil referencia en templates.

# Vistas

- Ninguna vista debe tener lógica de negocio pesada; esa va en modelos o servicios.

- Usar messages de Django para feedback al usuario.

- Los formularios siempre deben validarse con form.is_valid().

# Modelos (models.py)

- Nombres en singular y en PascalCase.

- Definir __str__ obligatoriamente para cada modelo.

- La lógica relacionada al modelo debe implementarse en métodos del modelo, no en las vistas.

- Los campos con relaciones deben tener related_name.

# Templates

- Todos los templates deben ser HTML válido.

- Siempre deben estar en templates/<app_name>/.

- Nada de lógica compleja en templates; usar filtros o tags personalizados si hace falta.

# Formularios

- Validaciones personalizadas se hacen en clean() dentro de forms.py.

- No repetir validaciones en vistas y formularios.

- Los formularios deben pasar errores de validación a los templates.

# Tests

- Todo cambio en lógica (vistas, modelos) debe tener test asociado.

# Migrations

- Cada cambio en modelos debe tener migración asociada.

- No modificar migraciones aplicadas en producción.

# Seguridad

- Nunca subir credenciales al repo (Solo hacerlo en caso de que el profesor asi lo solicite en alguna de las entregas).

- Usar validaciones en formularios para evitar datos inválidos/inyecciones.