> [HOME](https://github.com/KamilKrauze/StackVector/wiki)

This is a reference guide that describes what each operator, function and macro does in the `stack_vector` class.

## Constructors / Destructors
### `stack_vector()`
### `stack_vector(size_t size)`
### `stack_vector(std::initializer_list<T> init_list)`
### `~stack_vector()`

## Modifiers
### `void push_back(T value)`
### `T pop_back()`
### `void append(stack_vector<T>& vec)`
### `void clear()`
### `void resize(size_t size)`

## Element Access
### `T front()`
### `T back()`
### `T at(size_t index) const`

## Capacity
### `size_t size() const`
### `size_t capacity() const`
### `size_t total_capacity() const`
### `bool is_empty() const`

## Operator Overload
### `stack_vector<T>& operator= (const stack_vector<T>& rhs)`
### `T& operator[] (size_t index)`
### `bool operator== (const stack_vector<T> rhs)`
### `bool operator!= (const stack_vector<T> rhs)`
### `bool operator<  (const stack_vector<T> rhs)`
### `bool operator<= (const stack_vector<T> rhs)`
### `bool operator>  (const stack_vector<T> rhs)`
### `bool operator>= (const stack_vector<T> rhs)`
