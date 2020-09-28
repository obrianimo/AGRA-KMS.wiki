This wiki page documents the application files in the repository that were created or modified specifically for AGRA's KMS. There are four types of files:

1. Files generated when the app is created.
2. Files created specifically for the KMS to add new features or enhancements.
3. Hyrax application files that were customized for the KMS.

Files that are generated when the application is created are not included here if they were not modified.

Note: Configuration files (located in the /config directory) and scripts, such as run-rails.sh are not included here.

## Files generated when the app is created

```app/assets/javascript/application.js

app/assets/stylesheets/application.scss
                    ../hyrax.scss
```
```app/controllers/application_controller.rb
             ../catalog_controller.rb
```
## Files created specifically for the KMS

```app/assets/images/*
app/assets/javascript/agra-collections.js
        ../groups_autocomplete.js
        ../homepage.js
        ../reporting.js
        ../search_form.js
        ../work_metadata_display.js

app/assets/stylesheets/agra-kms/*

app/controllers/collection_report_controller.rb
             ../deposit_history_controller.rb
             ../file_downloads_controller.rb
             ../pages_controller.rb
             ../roles_controller.rb
             ../search_history_controller.rb
             ../usage_reports_controller.rb
             ../user_roles_controller.rb
             ../users_controller.rb

app/helpers/application_helper.rb
         ../display_helper.rb
         ../hyrax_helper.rb

app/mailers/agra_kms/*

app/models/collection.rb
        ../public_usage_stats.rb
        ../qa.rb
        ../search_builder.rb
        ../searches.rb
        ../solr_document.rb
        ../user.rb

app/models/concerns/*
app/models/qa/*

app/prepends/*

app/services/*

app/views/_custom_login.html.erb

app/views/catalog/_collection_facet_limit.html.erb

app/views/collection_report/*

app/views/deposit_history/*

app/views/devise/*

app/views/group_memberships/*

app/views/groups/*

app/views/layouts/homepage.html.erb
               ../hyrax.html.erb

app/views/pages/*

app/views/records/edit_fields/_commodities.html.erb
                           ../_keyword.html.erb
                           ../_language.html.erb
                           ../_value_chain.html.erb

app/views/records/show_fields/*

app/views/roles/*

app/views/search_history/*

app/views/usage_reports/*

app/views/users/*
```
## Hyrax application files that were customized for the KMS

```app/controllers/hyrax/datasets_controller.rb
                   ../generic_works_controller.rb
                   ../homepage_controller.rb
                   ../images_controller.rb
                   ../users_controller.rb

app/forms/hyrax/forms/batch_upload_form.rb

app/views/_controls.html.erb
       ../_logo.html.erb
       ../_masthead.html.erb
       ../_user_util_links.html.erb

app/views/catalog/_search_form.html.erb

app/views/hyrax*

app/views/records/edit_fields/_based_near.html.erb

app/views/shared/*
```