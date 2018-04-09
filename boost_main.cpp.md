```cpp
#define BOOST_TEST_MAIN

#ifdef __WIN32__
#define BOOST_TEST_DYN_LINK
#endif
#define BOOST_TEST_MODULE CORE

/**

Вот так вот хитро генерируется main функция в которую подцепляються все автотесты

*/
#include <boost/test/included/unit_test.hpp>

#ifdef _DEBUG
/*


struct MyConfig {
    MyConfig() {
        
    }
};
BOOST_GLOBAL_FIXTURE(MyConfig);
*/
#endif
```