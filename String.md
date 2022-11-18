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
  string phrase = "The Priates King, Joy Boy";
  cout << phrase.length();
  cout << phrase[2];
  cout << phrase.find("Joy", 0);
  cout << phrase.substr(12, 4);
  
  return 0;
}