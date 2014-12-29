As all rails engines you'll have to mount your routes :

    YourEngineName::Engine.routes.draw do

     RORganize::Application.routes.draw do

      mount YourEngineName::Engine => '/', as: 'the_namespace_you_want' # e.g in AgileBoardPlugin => 'agile_board_plugin', this is a bit too long.

     end
    #....
    # Here your route definition as all rails app.
    end