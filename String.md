# print

```cpp
#include <iostream>
#include <string>

using namespace std;

int main(){
    int Age;
    Age = 13;

    cout << "He is " << Age << " years old." << endl;
    return 0;
}
```

# String
```cpp
int main(){
  string phrase = "The Priates King, Joy Boy" << endl;
  cout << phrase.length() << endl;
  cout << phrase[2] << endl;
  cout << phrase.find("Joy", 0) << endl;
  cout << phrase.substr(12, 4) << endl;
  
  return 0;
}