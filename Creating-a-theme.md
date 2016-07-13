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
       └──js

##Templates
This subfolder contains three subfolders, includes, pages, and sections. The HTML files for the theme should be placed in these folders. They can then be selected from the administration panel.
###Pages
HTML files put in the pages folder can be selected as page templates. They should contain markup that loads the section templates into the page. As an example, the following code will load the sections rendering the chosen template, with a fallback to a default section template called _section.html_

    {% for section in page.sections %}
        {% include theme(section.template or 'sections/section.html') %}
    {% endfor %}

##Static