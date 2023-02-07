One really important aspect of Seek is that what is available through the interface generally match the model of Seek, and the elements you see in the Browse or Create menu, and their organization are the main components of the models.

Most other models are used by these main models: for instance Sample_attribute can be defined in a sample_type, while Controlled_Vocabulary can be used by Sample_attribute.

A lot of the work is done by concerns, act_as_, together with parent classes - mainly <strong><code><em>ApplicationRecord</em></code></strong> for the models, <strong><code><em>ApplicationControllers</em></code></strong> for the controllers - and common classes used via include and generally part of the Seek library, and so in the Lib folder.

Where are the other things:

The common elements are in libs, while the apps contains the application by itself, the MVC elements, the helpers, but also the different jobs, the serialisers (to JSON), the sweeper (typically to clean-up, for instance a cache)...

Authorizations:

Main families in DB (entityname_auth_lookup) and <code><em>acts_as_authorized</em></code>

Sub-families in **<code><em>Translator </em></code></strong>found in application_controller.rb-><code><em>find_and_authorize_requested_item</em></code>
