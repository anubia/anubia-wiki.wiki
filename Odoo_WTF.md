# Delightful "WTF?!" things about Odoo

- - -

## Whatever

Whatever description.

- - -

### XML

#### Attributes `states` and `attrs` don't work together

If you add the `attrs` attribute to a field which has already an attribute `states`, this last one will stop working.

> Example:

> `<button string="Move to coming" name="set_as_coming" states="invited" type="object" class="oe_highlight" attrs="{'invisible': [('payment', '=', False)]}"/>`

> In the above example, the attribute `states` will be ignored. A workaround to solve this will be:

> `<button string="Move to coming" name="set_as_coming" type="object" class="oe_highlight" attrs="{ 'invisible': ['|', ('payment', '=', False), ('state', '!=', 'invited')]}"/>`
