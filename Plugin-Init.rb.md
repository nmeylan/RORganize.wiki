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
    
      Rorganize::ACTION_ICON.merge!({epic_id: 'sword', point_id: 'coin', sprint_id: 'sprint'})
    end


Explanation :

`plugin.menu(:project_menu, :agile_board, 'Agile', {controller: 'boards', action: 'index'}, {id: 'menu-boards', after: 'roadmaps', glyph: 'scrum'})`

* First parameter, it the menu's name, a *[symbol](http://ruby-doc.org/core-2.2.0/Symbol.html)*, this should be one of the following, values => **:project_menu**, **:admin_menu**, **:top_menu**

#### What is :project_menu ?
This a is the menu displayed in project context :
![](https://cloud.githubusercontent.com/assets/1909074/5568769/44d4c598-8f63-11e4-91cd-029af9fb2cd2.png)

#### What is :admin_menu ?
This a is the menu displayed in administration context :
![](https://cloud.githubusercontent.com/assets/1909074/5568767/44b113a0-8f63-11e4-9305-1b3d88c38da1.png)

#### What is :top_menu?
This a is the menu displayed on top of each page, that is selected depending on the context :
![](https://cloud.githubusercontent.com/assets/1909074/5568768/44ca29e4-8f63-11e4-8ebc-dfbe41d37b91.png)