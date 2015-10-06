Each `stock.picking` object has a `One2many` field, `move_lines`, pointing to `stock.move`. Each `stock.move` object has a `Many2one` field, `procurement_id`, pointing to `procurement.order`. Each `procurement.order` object has a `Many2one` field, `sale_line_id`, pointing to `sale.order.line`. And each `sale.order.line` object has a `Many2one` field, `order_id`, pointing to `sale.order`.

However, if `sale_stock` module is installed, then both models are connected by `sale_id`, a `function` field non-stored in the database.

***
Note: the module `stock_picking_invoice_link` generates a new field in `stock.picking`, `invoice_id`, which relates this model to `account.invoice`, one the invoice is validated.
