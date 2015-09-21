En los informes, cuando se le quiere meter un widget o así a un campo, se hace a través del atributo t-field-options. Pues se ve que hay que tener cuidado con el tipo de comillas que se ponen en el diccionario que se le pasa, ya que:

- Esto funciona:
```xml
<span t-field="l.price_unit" t-field-options='{"widget": "monetary", "display_currency": "o.currency_id"}'/>
```
- Esto NO funciona:
```xml
<span t-field="l.price_unit" t-field-options="{'widget': 'monetary', 'display_currency': 'o.currency_id'}"/>
```
En el interior del diccionario, las claves y sus valores no me funcionan si van entre comillas simples, sin embargo si las pongo entre comillas dobles, sí.
Para ponerlo de la segunda forma creo que tienes que escapar las comillas simples poniendo `&quot;`