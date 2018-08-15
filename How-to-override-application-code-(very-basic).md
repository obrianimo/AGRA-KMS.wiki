### How To Override Application Code

The AGRA KMS application contains code which extends a basic Samvera/Hyrax application with several customizations.  Although most of that code is in the this repository, and thus can be edited and changed, when some functionality that is provided by Hyrax/Samvera is required or needs to be changed, that functionality is provide by existing code in the Hyrax "gem". A "gem" is a bunch of code packaged together to provide some functionality used in a ruby application.  In this case, Hyrax provide the user interface for curators to create and manage collections and documents loaded in the AGRA KMS. 

As an example of how to override code that exists in Hyrax, I will use a recent example of a change request.  It was requested that the radio button which allows users to select "Public" as a visibility option be hidden.  This
is an example of code that is in the Hyrax "gem" that is use as the default implementation for rendering a list of options.  We need to override that implementation such that the Public option is not availalbe.

* Finding the code that needs to be overriden

There is no magic formula for locating the code which needs to be overriden but generally if it involves changing how something is being displayed on the curators pages (e.g. Add/Edit a Document), then it can be found in the Hyrax "gem" and specifically in the `app/views` section of the code.

* Locating the Hyrax gem

1. Go to the AGRA KMS application directory (`/cul/web/agra-kms.agra.org/rails-app/agra-kms`).
2. From this directory use the `bundle` command to list the location of the Hyrax (or any gem used in the system)
3. type: `bundle list hyrax`  this will display the location of the hyrax gem used in the application.  In this case it will find it in `/home/jaf30/.rvm/gems/ruby-2.5.1/gems/hyrax-2.1.0`

* Find the file which implements the functionality you need to change.  
In this example,  we are looking for some code which renders a portion of the form for Creating or Editing a document, and specifically the section which displays the Visibility options.  One way to discover what needs to be changed is to "view source" on the page that needs to be changed.  When doing so, one can discover a table with renders the visibility options.  To discover the file which needs to be changed the "grep" command can be used to search for files in the Hyrax gem which contain that string.  Typically you need to search, recursively in the `app` directory.  For example, go to the Hyrax gem director (`cd /home/jaf30/.rvm/gems/ruby-2.5.1/gems/hyrax-2.1.0`) then:

type: `grep -R legend-save-work app`

This will reveal that a file called app/views/hyrax/base/_form_visibility_component.html.erb contains that string and an examination of the file indicates that this file is being used to render the visibility options.

3.  Copy the file to be overriden to the AGRA KMS application directory.

The file to be modified needs to be copied from the Hyrax gem into the AGRA KMS application directory. For example:

`cp app/views/hyrax/base/_form_visibility_component.html.erb /cul/web/agra-kms.agra.org/rails-app/agra-kms/app/views/hyrax/base`

4.  Edit the file to override the functionality

A copy of the file now exists in `/cul/web/agra-kms.agra.org/rails-app/agra-kms/app/views/hyrax/base`.  "cd" to that directory and edit the _form_visibility_component.html.erb file.

In this case, we simply need to comment out a section of the code, as shown here:

```
<!--  Hide Public visibility button
        <li class="radio">
          <label>
            <%= f.radio_button :visibility, Hydra::AccessControls::AccessRight::VISIBILITY_TEXT_VALUE_PUBLIC, data: { 'target': '#collapsePublic' } %>
            <%= visibility_badge(Hydra::AccessControls::AccessRight::VISIBILITY_TEXT_VALUE_PUBLIC) %>
            <br />
            <%= t('hyrax.visibility.open.note_html', type: f.object.human_readable_type) %>
            <div class="collapse" id="collapsePublic">
              <%= t('hyrax.visibility.open.warning_html', label: visibility_badge(Hydra::AccessControls::AccessRight::VISIBILITY_TEXT_VALUE_PUBLIC)) %>
            </div>
          </label>
        </li>
        -->
```
5.  Save the file and reload the page which has changed to see the results.  