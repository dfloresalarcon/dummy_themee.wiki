**Building themes**
===================


vamos a usar la herramienta que genera un tema básico (**SCAFFOLD**)  nos situamos en la carpeta source y ejecutamos el siguiente comando

     ..\runtime\python\python-oe.exe odoo.py scaffold -t theme "Dummy Theme" addons

esto crea una carpeta llamada **dummy_theme** dentro de la carpeta **addons**, y asimismo dentro de la carpeta creada podremos encontrar lo siguiente

    addons/dummy_theme
    |-- __init__.py
    |-- __openerp__.py
    |-- static
    |   `-- style
    |       `-- custom.css
    `-- views
        |-- options.xml
        |-- pages.xml
        `-- snippets.xml

*theme_dummy/views/pages.xml*

    <openerp>
      <data>
        <template id="dummy_theme_asset" name="website assete for Dummy theme" inherit_id="website.theme">
        <xpath expr="." position="inside">
            <link rel="stylesheet" href="/dummy_theme/static/style/custom.css"/>
        </xpath>
    </template>
    <template id="website.hello" name="Homepage" page="True">
        <t t-call="website.layout">
            <div id="wrap" class="oe_structure oe_empty">
              <section>
                    <div class="container">
                        <div class="row">
                            <h1>This is Your Content</h1>
                            <p>Isn't amazing to edit everything inline?</p>
                            <hr/>
                        </div>
                    </div>
                </section>
                <section>
        <div class="container">
            <div class="row">
                <div class="alert alert-primary" role="alert">
                    <a href="#" class="alert-link">dummylink</a>
                </div>
                <div class="col-md-6 bg-blue">
                    <h2>BLUE it!</h2>
                </div>
                <div class="col-md-6 bg-green">
                    <h2>GREEN THAT!</h2>
                </div>
            </div>
        </div>
    </section>
            </div>
        </t>
    </template>
    <record id="hello_menu" model="website.menu">
        <field name="name">Hello</field>
        <field name="url">/page/hello</field>
        <field name="parent_id" ref="website.main_menu"/>
        <field name="sequence" type="int">20</field>
    </record>
    </data>
    </openerp>


*a continuación el código dentro de openerp.py*

    theme_dummy/__openerp__.py
    {
        # Theme information
        'name': "Dummy Theme",
        'description': """
        """,
        'category': 'Theme',
        'version': '2.0',
        'depends': ['website'],
    
        # templates, pages, and snippets
        'data': [
            'views/pages.xml',
            #'views/options.xml',
            #'views/snippets.xml',
        ],
    
        # Your information
        'author': "Your Company",
        'website': "",
        'application':True,
    }

tenemos que crear un archivo llamado custom.css nuestra hoja de estilos en el que meteremos lo siguiente


    h1 {
      color: #215487;
    }
    span {
      border: 2px solid black;
      background-color: #eee;
    }
    #wrapwrap {
         background-color: #222;
         width: 80%;
         margin: 0 auto;
    }
    .bg-blue {
      background: #3498db;
    }
    .bg-green {
      background: #2ecc71;
    }
    .h2 {
      color: white;
    }


Con todo esto aparecerá en el frontend una nueva sección en el menú que pone Hello, al entrar aparece el contenido de template con los estilos de la hoja.css creado anteriormente.