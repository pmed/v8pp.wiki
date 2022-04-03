Welcome to the v8pp wiki!

### Build with Ninja and run  tests in one line

```bash
$ mkdir build && cd build && cmake -GNinja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON .. && cmake --build . && ctest -V
```