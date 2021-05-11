To compile adas' examples you should have installed `CMake`.

I suppose that you are in the root of `adas` repository.

```bash
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Debug --log-level=debug .. 
# You will have an output like this
... MORE OUTPUT
-- Compiling multi-thread algorithm examples
-- Adding mt_max_element executable
-- Adding mt_min_element executable
... MORE OUTPUT
-- Compiling serial algorithms examples
-- Adding max_element executable
-- Adding min_element executable
... MORE OUTPUT
-- Compiling benchmark tests
-- Adding bm_bibubble executable
-- Adding bm_bubble executable
-- Adding bm_insertion executable
-- Adding bm_selection executable
... MORE OUTPUT
``` 

As you can see the below output, it list some tags to compile with `make` to generate executables. 
For example to compile `bm_bibubble` you run simply:
```bash
make bm_bibubble
```
And a executable file `bm_bibbuble` will be create inside the `test` directory. If you prefer compile all the tags you will run `make all`.


**NOTE**:
* If you are a windows user, you will replace `make` by `mingw32-make.exe`. Check [dependency installation](https://github.com/glozanoa/adas/wiki/Dependencies) guide's section `Windows Users`