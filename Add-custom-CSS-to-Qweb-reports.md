**Previous note:** Take a look at https://github.com/anubia/anubia-wiki/wiki/wkhtmltopdf


For official documentation on Qweb reports see here: https://www.odoo.com/documentation/8.0/reference/reports.html

But there are some undocumented "details" you should know:

If you define your own CSS styles in a CSS file and you want it to be effective in your customized Qweb reports, you need to add it to both `report.layout` and `report.layout`

```xml
<template id="layout" inherit_id="report.llayout">
    <xpath expr="//style" position="after">
        <link href="/custom_reports_module/static/src/css/style.css" rel="stylesheet"/>
    </xpath>
</template>

<template id="minimal_layout" inherit_id="report.minimal_layout">
    <xpath expr="//style" position="after">
        <link href="/custom_reports_module/static/src/css/style.css" rel="stylesheet"/>
    </xpath>
</template>
```

As read in https://github.com/odoo/odoo/issues/4359
>1) putting your css in assets will not work (report does not use assets at all at the moment)
>2) altering report.layout only will not impact your pdf, you have also to alter report.minimal_layout (counterintuitive, sorry about that)
>3) report.style should contain only the inner of the <style tag (not the root tag)

>All of that in 8.0.
>I advise you to add your link tag in report.layout and report.minimal_layout. Also, note that the rules in report.style are noted as !important.