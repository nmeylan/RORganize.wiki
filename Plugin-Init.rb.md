*init.rb* sample : 
 
    require 'rorganize'

    Rorganize::Managers::PluginManager.register :agile_board do |plugin|
      plugin.author = 'Nicolas Meylan'
      plugin.menu(:project_menu, :agile_board, 'Agile', 
                  {controller: 'boards', action: 'index'}, 
                  {id: 'menu-boards', after: 'roadmaps', glyph: 'scrum'})
    
      plugin.add_to_always_enabled_modules([
          {controller: 'story_points', action: 'index'},
          {controller: 'story_statuses', action: 'index'},
          {controller: 'user_stories', action: 'index'},
          {controller: 'sprints', action: 'index'},
          {controller: 'agile_board_reports', action: 'index'},
          {controller: 'epics', action: 'index'}])
    
      plugin.add_controllers_groups([
                                    Rorganize::Managers::PermissionManager::ControllerGroup.new(
                                      :agile, 'Agile', 'scrum',
                                      %w(story_points story_statuses user_stories sprints agile_board_reports epics boards)
                                   )
                                ])
      Rorganize::ACTION_ICON.merge!({epic_id: 'sword', point_id: 'coin', sprint_id: 'sprint'})
    end


Explanation :

`plugin.menu(:project_menu, :agile_board, 'Agile', 
             {controller: 'boards', action: 'index'}, 
             {id: 'menu-boards', after: 'roadmaps', glyph: 'scrum'})`

* **First parameter**, is the menu's name, a *[Symbol](http://ruby-doc.org/core-2.2.0/Symbol.html)*, this should be one of the following, values => **:project_menu**, **:admin_menu**, **:top_menu**
* **Second parameter**, is the menu item's name, a *[Symbol](http://ruby-doc.org/core-2.2.0/Symbol.html)*, this is the **identifier of the menu item**
* **Third parameter**, is the menu item label, a String (can be a I18n value)
* **Fourth parameter**, is Hash, that contains `{controller: 'boards', action: 'index'}` the name of the controller and the action that will be perform when you will click on the menu item (this a transform into a url afterwards)
* **Fifth parameter**, is also a Hash, that contains some options for the menu item 
 * `{id: 'menu-boards', after: 'roadmaps', glyph: 'scrum'}` :
  * *:id* this is the client id (id in the html page) of the menu item.
  * *:after* or *:before* options are here to indicated after(or before) which other menu item we place this menu item. The value is the other **menu item's identifier**.
  * *:glyph* the name of the glyph to display for the menu item (see /app/assets/stylesheets/partials/_icons.scss)

***
Optional : 

`plugin.add_to_always_enabled_modules...`

See the [Module API](https://github.com/nmeylan/RORganize/wiki/External-API-Modules) explanations.

`Rorganize::ACTION_ICON.merge!({epic_id: 'sword', point_id: 'coin', sprint_id: 'sprint'})`

_ACTION_ICON_ is a CONSTANT that contains all aliases between actions and icons. (this is use for when journals are display, if the epic_id was changed so we display the icon of a Epic...)

***
#### What is :project_menu ?
This is the menu displayed in project context :
![](https://cloud.githubusercontent.com/assets/1909074/5568769/44d4c598-8f63-11e4-91cd-029af9fb2cd2.png)

***
#### What is :admin_menu ?
This is the menu displayed in administration context :
![](https://cloud.githubusercontent.com/assets/1909074/5568767/44b113a0-8f63-11e4-9305-1b3d88c38da1.png)

***
#### What is :top_menu?
This is the menu displayed on top of each page, that is selected depending on the context :
![](https://cloud.githubusercontent.com/assets/1909074/5568768/44ca29e4-8f63-11e4-8ebc-dfbe41d37b91.png)