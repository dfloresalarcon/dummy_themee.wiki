Welcome to the dummy_themee wiki!

# Building themes

usamos la siguiente linea para crear dentro de la carpeta addons, una carpeta llamada dummy_theme con la estructura siguiente

addons/dummy_theme
|-- __init__.py
|-- __openerp__.py
|-- static
|   `-- style
|       `-- custom.less
`-- views
    |-- options.xml
    |-- pages.xml
    `-- snippets.xml

#creamos una template
creamos un archivo nuevo pages.xml

odoo/addons/theme_dummy/views/pages.xml

posteriormente pegamos lo siguiente en esa página

<template id="website.hello" name="Homepage" page="True">
    <t t-call="website.layout">
        <div id="wrap" class="oe_structure oe_empty">
        </div>
    </t>
</template>

comentamos en el archivo anterior las partes "options.xml, pages.xml y __openerp__.py

ejecutamos y actualizamos el tema nuevo de la siguiente manera

./odoo.py -u dummy_theme

despues vamos a http://localhost:8069/pages/hello