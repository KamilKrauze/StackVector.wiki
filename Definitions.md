> [HOME](https://github.com/KamilKrauze/StackVector/wiki)

This is a reference guide that describes what each member variable, operator, function and macro does in the `stack_vector` class.

> NOTE: "T" referes to the `typename T` type as this class is templeted.

## Member Variables
|    Name    |   Type   | Visibility | Description                                |
|------------|----------|------------|--------------------------------------------|
|`m_values`  |   `T*`   | `private`  | Points to a dynamic stack allocated array. |
|`m_size`    | `size_t` | `private`  | Size of stack allocated array.             |
|`m_capacity`| `size_t` | `private`  | Total memory allocated by the array.       |

## Constructors / Destructors
> ### `stack_vector()`
> Constructs an empty array of size 0.

> ### `stack_vector(size_t size)`
> Constructs an array of specified size.

> ### `stack_vector(std::initializer_list<T> init_list)`
> Constructs the stack_vector of specific size and values specified, e.g.
> #### Example
> Code:
> ```cpp
> #include <iostream>
> #include "stack_vector.hpp"
>
> using namespace std;
>
> int main() {
> 	stack_vector<short> list = {
> 		1,2,3,4,5,6
> 	};
>
> 	for (size_t i = 0; i < list.size(); i++)
> 	{
> 		cout << list[i] << " ";
> 	}	cout << "\n" << endl;
> 	
> 	return 0;
> }
>
> ```
>
> Result:
> ```
> 1 2 3 4 5 6
> ```
***
> ### `~stack_vector()`
> Destructs the instanced object and free's the stack allocated data.

<br>
<br>

## Modifiers
> ### `void update_capacity()`
> Simple helper function that updates the `m_capacity` value.

***

> ### `void push_back(T value)`
> Adds a new element to the array, resulting in the array expanding to accomodate this value.
> #### Example
> Code:
> ```cpp
> #include <iostream>
> #include "stack_vector.hpp"
>
> using namespace std;
>
> int main() {
> 	stack_vector<int> list;
> 	list.push_back(21);
> 	list.push_back(22);
> 	list.push_back(23);
>
> 	for (size_t i = 0; i < list.size(); i++)
> 	{
> 		cout << list[i] << " ";
> 	}	cout << "\n" << endl;
> 	
> 	return 0;
> }
> ```
> Result:
> ```
> 21 22 23
> ```

***
> ### `T pop_back()`
> Returns the last value in the array of type `T`, and removes from the array
> causing it to shrink.
> #### Example
> Code:
> ```cpp
> #include <iostream>
> #include "stack_vector.hpp"
>
> using namespace std;
>
> int main() {
> 	stack_vector<int> list {
>       10,11,12,13,14    
>   }
>
>   cout << "Size: " << list.size() << endl; 
>   cout << "Value: " <<list.pop_back() << endl;
>   cout << "Size: " << list.size() << endl;
> 
>   return 0;
> }
> ```
> Result:
> ```
> Size: 5
> Value: 14
> Size: 4
> ```
***

> ### `void append(stack_vector<T>& vec)`
> Appends another `stack_vector<T>` to the end of this instanced `stack_vector<T>`.
> #### Example
> Code:
> ```cpp 
> #include <iostream>
> #include "stack_vector.hpp"
>
> using namespace std;
>
> int main() {
>   stack_vector<int> foo { 1,2,3 }
>   stack_vector<int> bar { 4,5,6 }
>
>   foo.append(bar);
>
>   for(size_t i = 0; i < foo.size(); i++) {
>       cout < foo[i] < " "; 
>   }   
> 
>   return 0;
> }
> ```
> Result:
> ```
> 1 2 3 4 5 6
> ```
***

> ### `void clear()`
> Clears all values of the instance `stack_vector<T>` and resizes to 0.
> #### Example
> Code:
> ```cpp 
> #include <iostream>
> #include "stack_vector.hpp"
>
> using namespace std;
>
> int main() {
>   stack_vector<int> foo { 1,2,3 }
>
>   foo.clear();
>
>   cout << foo.size() << endl;
> 
>   return 0;
> }
> ```
> Result:
> ```
> 0
> ```
***

> ### `void resize(size_t size)`
>Changes the size of the `stack_vector<T>` to either shrink or expand.
> > NOTE: If this does shrink, any values that exist over the specified size will cease to exist.
> #### Example
> Code:
> ```cpp 
> #include <iostream>
> #include "stack_vector.hpp"
>
> using namespace std;
>
> int main() {
>   stack_vector<int> foo { 1,2,3 }
>
>   foo.resize(2)
>
>   cout << foo.size() << endl;
> 
>   return 0;
> }
> ```
> Result:
> ```
> 2
> ```

<br>
<br>

## Element Access
> ### `T front()`
> Retrieves a copy of the first value stored in the list.
***

> ### `T back()`
> Retrieves a copy of the last value stored in the list.
***

> ### `T at(size_t index) const`
> Retrieves a copy of the indexed value stored in the list.

## Capacity
> ### `size_t size() const`
> Retrieves the total amount of elements stored in the list.
***

> ### `size_t capacity() const`
> Retrieves the total memory allocated for the array.
***

> ### `size_t total_capacity() const`
> Retrieves the total memory allocated of the whole `stack_vector<T>` instance.
***

> ### `bool is_empty() const`
> Checks if the `stack_vector<T>` is empty.

<br>
<br>

## Operator Overload
> ### `stack_vector<T>& operator= (const stack_vector<T>& rhs)`
> Moves all of the data from the `stack_vector<T>` instance on the right to this `stack_vector<T>` instance.
> #### Example
> Code:
> ```cpp
> #include <iostream>
> #include "stack_vector.hpp"
>
> using namespace std;
>
> int main() {
>   stack_vector<int> foo { 1,2,3 }
> 	stack_vector<int> bar { 4,5,6 }
>
>   foo = bar;
>
>   for (size_t i = 0; i < foo.size(); i++)
>   {
>       cout << foo[i] << " ";
>   }
> 
>   return 0;
> }
> ```
> Result:
> ```
> 4 5 6
> ```
***

> ### `T& operator[] (size_t index)`
> Allows for immediate access of the stack allocated array, allowing to modify values directly.
***

> ### `bool operator== (const stack_vector<T> rhs)`
> Compares two `stack_vector<T>`, if they are the same size and have the same elements.
***

> ### `bool operator!= (const stack_vector<T> rhs)`
> Compares two `stack_vector<T>`, if they are not the same size and not have the same elements.
***

> ### `bool operator<  (const stack_vector<T> rhs)`
> Compares two `stack_vector<T>`, if the second list is greater than or has at least one element which is greater than first list.
***

> ### `bool operator<= (const stack_vector<T> rhs)`
> Compares two `stack_vector<T>`, if the second list is greater than or equal to, or has at least one element which is greater than first list.
***

> ### `bool operator>  (const stack_vector<T> rhs)`
> Compares two `stack_vector<T>`, if the second list is lesser than, or has at least one element which is lesser than the first list.
***

> ### `bool operator>= (const stack_vector<T> rhs)`
> Compares two `stack_vector<T>`, if the second list is lesser than or equal to, or has at least one element which is lesser than or equal to the first list.
***
