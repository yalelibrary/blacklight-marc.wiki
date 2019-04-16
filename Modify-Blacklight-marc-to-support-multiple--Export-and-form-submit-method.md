### The Change is to fix issue #2 

  To:

    1.  Allow export multiple RefWorks records or single record in MARC format

    2.  Direct import using implement form post


    Changes are in QuickSearch (yalelibrary/search-frontend#676) and Blacklight-marc gem. 
    
**This instruction focuses on the changes in the blacklight-marc Gem. **

    1. app/helpers/blacklight_marc_helper.rb
     add function: single_refworks_catalog_path opts = {}
         to merge multiple refworks_marc_txt records into one file
    
    2. lib/blacklight/marc/catalog.rb
     add function: refworks
        to grap a bunch of refworks_marc_txt
      in add_show_tools_partial(:refworks, if: :render_refworks_action?, modal: false, path: :single_refworks_catalog_path, define_method: false) allows to render to merged file

     3. lib/blacklight/marc/routes.rb
      config the path: get "catalog/refworks", :as => "refworks_solr_document"

     4. lib/blacklight/marc/engine.rb
      Mime::Type.register_alias "text/html", :refworks_marc_txt
      change the type from "text/plain" to "text/html" to allow the use html in view file 
      Mime::Type.register_alias "text/html", :refworks_marc_txt'

     5. add view file: app/views/catalog/refworks.refworks_marc_txt.erb
       To generate [form post](http://www.refworks.com/DirectExport.htm#DEFormPost), a view file was created. 
       window.onload is implement to allow automatically submit the form. With javascript, 
       http://localhost:3000/catalog/refworks.refworks_marc_txt?id[]=11842948&id[]=12014937 will direct to 
         RefWorks account and post the content. 
        In the view file: A message was added in the file in case the javascript did not work. 
        "refworks_export_url" grabs the form post url such as http://www.refworks.com/express/expressimport.asp?vendor=YUL&filter=MARC+Format&database=ALL%20MARC%20FORMATS&encoding=65001
       render_refworks_texts(@documents) is the content of merged RefWorks marc records. It is the textarea of the form.

**How it works with QuickSearch**

     1. route.rb
       add: get "catalog/refworks", :as => "refworks_catalog"

     2. application_controller.rb
      add: fullpath =~ //catalog/.*.refworks/ or

     3. views/saved_lists/_list_action_widget.html.haml or views/catalog/_selections_widget.html.haml add:
     app/views/_formats/clio/_catalog_show_toolbar.html.haml 
     add: link and javascript function to render 

     4. saved_lists.js.coffee
    add appendIdToUrl to get a single RefWorks URL which is different from the multiple RefWorks URL.
