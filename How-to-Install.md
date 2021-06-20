- Get the latest release [here](https://github.com/GamingCrafthd/ChoiceEngine/releases)
- Move the `*.cpp` File and the `*.h` File into your codebase.
- Import using 
  ```cpp
  #include "ChoiceEngine.h"
  #include "ChoiceEngine.cpp"
  ```
- Create a implementation<br>
  **Example:**
  ```cpp
  namespace your_game
  {
    class engine_impl : public implementation
    {
      // TODO: Implement all events and file managment functions.
      //       For more informations, visit the wiki.
    }
  }
  ```
Every function on [the events](https://github.com/GamingCrafthd/ChoiceEngine/wiki/Events) wiki page and on [the file management](https://github.com/GamingCrafthd/ChoiceEngine/wiki/File-Management) wiki page needs to be implemented or else the engine won't work properly.

  **Note** This is only pseudo code. Please don't copy&paste.<br>For a list with events, visit [this wiki page](https://github.com/GamingCrafthd/ChoiceEngine/wiki/Events).
- Start engine
  ```cpp
  int main() {
    choice_engine::engine ce_instance = choice_engine::engine_impl(..., ..., your_game::ce_impl);
  }
  ```
  **Note** This is only pseudo code. Please don't copy&paste.