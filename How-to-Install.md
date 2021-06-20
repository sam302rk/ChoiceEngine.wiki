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
    class ce_impl : public implementation
    {
    public:
        void on_..._event(...) override
        {
        // ...
        }
    }
  }
  ```
  **Note** This is only pseudo code. Please don't copy&paste.<br>For a list with events, visit [this wiki page](https://github.com/GamingCrafthd/ChoiceEngine/wiki/How-to-Install/events).
- Start engine
  ```cpp
  int main() {
    choice_engine::engine ce_instance = choice_engine::engine_impl(..., ..., your_game::ce_impl);
  }
  ```
  **Note** This is only pseudo code. Please don't copy&paste.