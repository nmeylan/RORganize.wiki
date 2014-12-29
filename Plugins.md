# Plugins
RORganize is a flexible application, allow you to add feature without touch the core app, a complete example is the [Agile board plugin](https://github.com/nmeylan/RORganize-Plugin-Agile-Board).

A RORganize plugin is a simple [Rails engine](http://guides.rubyonrails.org/engines.html), that include only **one** specificity, you have to create an *[init.rb](https://github.com/nmeylan/RORganize/wiki/Plugin-Init.rb)* file at the root of your rails engine.

As it is a rails engines you can access, from your plugin, to the RORganize core api.

Here a sample :

![](https://cloud.githubusercontent.com/assets/1909074/5569045/f86b6166-8f68-11e4-931f-e2b2295e4ed2.png)