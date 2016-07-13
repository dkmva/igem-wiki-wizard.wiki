#Creating a theme
The theme functionality is supplied by the [Flask-Themes2](http://flask-themes2.readthedocs.io/en/latest/) package.
A theme is a folder that contains the styles and markup files. In order for the files to be correctly recognized by the WikiWizard, the files must be split into specific subfolders in the following structure.

    my_theme
    ├──info.json
    ├──includes
    ├──templates
    │  ├──pages
    │  └──sections
    └──static
       ├──css
       ├──fonts
       ├──images
       ├──js
       └──preview.png

##info.json
The [info.json](http://flask-themes2.readthedocs.io/en/latest/#info-json-fields) file contains information about the theme. Some fields a required and some are optional, as can be seen in the link. The identifier should be identical to the foldername of the theme, and name, description are shown in the administration panel when selecting between themes.

    {
        "identifier":   "<theme_folder>",
        "application":  "WikiWizard",
        "name":         "<theme_name>",
        "description":  "<theme_description>",
        "author":       "<author_name>",
        "website":      "",
        "license":      "",
        "preview":      "preview.png",
        "doctype":      "html5",
        "version":      "1.0.0"
    }

##Templates
This subfolder contains three subfolders, includes, pages, and sections. The HTML files for the theme should be placed in these folders. They can then be selected from the administration panel. The template engine is (http://jinja.pocoo.org/)[Jinja2]. Templates are written in a mix of HTML and python. More information can be found on the Jinja2 website. The following sections will contain some examples of this syntax.

###Pages
HTML files put in the pages folder can be selected as page templates. They should contain markup that loads the section templates into the page. As an example, the following code will load the sections rendering the chosen template, with a fallback to a default section template called _section.html_

    {% for section in page.sections %}
      {% include theme(section.template or 'sections/section.html') %}
    {% endfor %}

###Sections
HTML files put in the sections folder can be selected as section templates. These templates are nested into the page as described above. Therefore they should only contain partial markup for the section. Templates in this folder could be a default section template, as well as templates for listing members, advisors or sponsors. A template for a reference list should also be included in order to use the automatic reference system.

The section template should include the section content. This is included by putting `{{ section.html | safe }}` somewhere in the markup.

####Members etc
In order to dynamically include eg. members or advisors, a loop should be included in the template that loads these. They are included by looping over the _entities_ and including those with a specific role. eg. member. For example:

    {% for member in entities if member.role and member.role.lower() == 'member' %}
      <div class="row">
        <div class="col-md-12">
          <h3>{{ member.name }}</h3>
        </div>
        <div class="col-md-2">
          {% if member.image %}<img src="{{ url_for('static', filename=member.image) }}">{% endif %}
        </div>
        <div class="col-md-10">
          {{ member.description | safe}}
        </div>
      </div>
    {% endfor %}

####References
The reference section template should include markup to list the references. For example:

    {% for reference in references %}
      <li>{{reference | safe}}</li>
    {% endfor %}

##Static
Inside the static folder are the fonts, sylesheets, images, and javascript files that are used by the theme. By placing the css and js files in corresponding subfolders, they can be edited from the administration panel with syntax highlighting.

##Advanced
###Template inheritance
An advantage of the Jinja2 engine is, that it allows inheritance from other templates. This can be used to eg. create a master template for pages, that specific page templates can inherit from, thus keeping generic information in a single file. The same can be done with sections. More information on this can be found on the Jinja2 and Flask-Themes2 websites.

If the first character of a template file is '_', it will not be shown in the dropdown for template selection, but it can still be used for template inheritance.