# Joomla Content - Authorlinks plugin
This is the Content - Authorlinks plugin for Joomla 3.2+.

This plugin has been created as an alternative to Joomla's core **Content - Contacts** plugin. Instead of simply link the author name to the associated contact page, it let you choose to link directly to the webpage or to the email of the associated contact.

## How to enable
Please remember that for this plugin to work correctly you should disable the **Content - Contacts** plugin. You can do that by the _Extensions -> Plugins_ menu.

You must also enable the _Show Author_ and _Link Author_ options in articles settings (for global configuration) or specifically for each category or article.

You should also create a new contact in Component -> Contacts menu and associate it to a user. Remember to associate only one contact per user!

Please be advised that if you use a third-party template it can override these settings and the plugin may not work correctly.

## Parameters
**URL to link to**

* **Internal contact page** (default): this works just like the Joomla's Content - Contact plugin. It will link the author name to the internal associated contact page. If no contact is associated to the user, no link will be set.
* **Webpage**: it will link the author name to the webpage set in the associated contact. If no contact is associated to the user or the _webpage_ field is blank, no link will be set.
* **Email**: it will link the author name to the email set in the associated contact. If no contact is associated to the user or the _email_ field is blank, no link will be set.

**Apply link also to alias name**

If the Alias field of the article has been populated you can choose if the system should apply the link or not. If you choose Yes, the alias name will be linked to URLs associated to the real user who created the article.