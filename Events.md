```cpp
void on_new_dialog_element_event(std::string author, std::string text)
```
A new DialogElement got received.

---

```cpp
void on_voice_line_play_event(std::string voice_line)
```
A voice-line should be played based on Config-Data.

---

```cpp
void on_user_input_required_event(std::string choices[])
```
Received some new choices for the user to choose from.

---

```cpp
void on_chapter_start_event(std::string chapter)
```
A new chapter started.

---

```cpp
void on_chapter_end_event(std::string chapter)
```
The current chapter is complete.

---

```cpp
void on_loading_start_event()
```
Show a loading screen instead of game.

---

```cpp
void on_loading_end_event()
```
Loading screen can be hidden, at least the engine is done loading.