```cpp
std::string* load_file(std::string file_name)
```
Gets called by the engine to read files.

---

```cpp
void override_file(std::string file_name, std::string* content)
```
Gets called by the engine to override files or create new files.

---

```cpp
void append_to_file(std::string file_name, std::string* content)
```
Gets called by the engine to append to existing files.