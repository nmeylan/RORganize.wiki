# Menu are flexible.
In RORganize it exists three defaults groups of menu :
* Project menu
* Administration menu
* Top menu

Find below screenshot that should let you understand it.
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

***

## How to add an item into project menu?
Here a code sample, that append **My menu 2** item to the project menu bar (place after the roadmap menu item)

    Rorganize::Managers::MenuManager.map :project_menu do |menu|
           menu.add(:my_menu_2, 'My menu 2', {controller: 'tests', action: 'my_action_2'}, {id: 'menu-test-my_action_2', glyph: 'test', after: :roadmaps})
    end
Find more examples into the rorganize configuration file : ```lib/rorganize.rb```.

## How to tell RORganize you should activate a menu item?
As you should figured out, when we create a menu item we specify the action and the controller name that are attached to this menu.

To activate the previously defined menu item :
Place this on top of your controller

    before_filter { |c| c.menu_context :project_menu } # indicate that the menu item is in the project menu bar
    before_filter { |c| c.menu_item('tests') } # indicate that the menu item 'tests' should be activated. 
    # Note : for more generics code you could replace 'tests' by params[:controller]
    before_filter { |c| c.top_menu_item('projects') } # indicate that the projects top menu should be activated