# C++

## The Rule of Three

The Rule of Three is a guideline for classes that directly own resources, such as dynamically allocated memory (heap), file handles, or sockets. If a class needs a custom destructor, copy constructor, or copy assignment operator, it will usually need all three:

1. **Destructor** (`~T()`)
2. **Copy constructor** (`T(const T&)`)
3. **Copy assignment operator** (`T& operator=(const T&)`)

### Copy construction and copy assignment

The copy constructor initializes a new object from an existing one:

```cpp
Cat original("Milo");
Cat copy = original;  // Calls the copy constructor
```

The copy assignment operator updates an object that has already been constructed:

```cpp
Cat original("Milo");
Cat existing("Luna");
existing = original;  // Calls the copy assignment operator
```

### Why it matters

Unless custom or deleted, compiler-generated copy operations copy data members individually. If a raw pointer represents ownership, copying it copies only its address, not the resource. The two objects can then try to release the same resource, causing a double deletion or a dangling pointer.

The rule applies to the class as a whole; it does not mean every member needs custom resource management. Value members such as `std::string` manage their own resources, while non-owning pointers must not be deleted by the class.

### Destruction and allocation

When an object's lifetime ends, C++ calls its destructor. Destroying a raw pointer does not release the resource it points to, so a class that owns a resource through a raw pointer must release it in its destructor.

This destructor assumes `age_` owns one object allocated with scalar `new`:

```cpp
class Cat {
public:
    ~Cat() {
        delete age_;
    }

private:
    int* age_ = nullptr;
};
```

- `new T` pairs with `delete`.
- `new T[n]` pairs with `delete[]`.


---
## The Rule of Five

Since C++11, a resource-owning class may also define move operations. The Rule of Five extends the Rule of Three with:

4. **Move constructor** (`T(T&&)`)
5. **Move assignment operator** (`T& operator=(T&&)`)

### Move constructor

`std::move` does not move resources by itself. The move constructor implements the transfer and should leave the source object valid for destruction or reassignment.

```cpp
Cat cat1(1000000);
Cat cat2 = std::move(cat1);

Cat(Cat&& other) noexcept
    : name(std::move(other.name)),
      toys(other.toys),
      size(other.size) {
    other.toys = nullptr;
    other.size = 0;
}
```

For primitive types like `int`, copying is preferred because moving provides no performance benefit.

For types like `std::string`, moving is generally preferred when the original value is no longer needed, because it can transfer ownership of the dynamically allocated character storage instead of copying all the characters.

### Move assignment

Move assignment must release resources currently owned by the destination before taking ownership from the source. It should also handle self-assignment and leave the source valid:

```cpp
Cat cat1(100);
Cat cat2(500);

cat2 = std::move(cat1);

Cat& operator=(Cat&& other) noexcept {
    if (this != &other) {
        delete[] toys;

        name = std::move(other.name);
        toys = other.toys;
        size = other.size;

        other.toys = nullptr;
        other.size = 0;
    }

    return *this;
}
```

`noexcept` declares that the function will not throw.

A move operation need not manually transfer every member. Scalar values can be copied, and members with their own move or copy operations can use those.

## Modern C++ guidance


The Rule of Three is still useful when a class directly manages a resource. In modern C++, prefer the **Rule of Zero**: use resource-managing types such as `std::vector` and smart pointers so the class usually needs no custom destructor or copy/move operations. If custom resource management is necessary, consider all five special member functions.

# Pointers and references

```cpp
string name = "Dan";
string* pName = &name;
```

The `*` may appear in different positions between the type and the name:

```cpp
int* ptr;
int * ptr;
int *ptr;
```

The `&` operator obtains the address of a variable. Use `*` to obtain the value stored at a pointer:

```cpp
cout << *pName;
```

Dereferencing `pName` also allows the pointed-to value to be changed.

Pointers store memory addresses. A pointer to an array can access the array through pointer arithmetic:

```cpp
int arr[3] = {10, 20, 30};
int (*ptr)[3] = &arr;
```

Access an element through the pointer to the array as follows:

```cpp
cout << (*ptr)[i];
```

Without parentheses, `int* ptr(int, int)` declares a function named `ptr` that returns `int*`. Parentheses distinguish that declaration from a pointer to a function:

```cpp
int (*ptr)(int, int) = sm;
```

Call a function pointer with either of these forms:

```cpp
(*ptr)(3, 5);
ptr(3, 5);
```

The expression `*ptr(3, 5)` is incorrect because function-call parentheses have higher precedence than the dereference operator. It is interpreted as `*(ptr(3, 5))`, which attempts to dereference the function's return value.

## References

A reference is an alias for an existing object:

```cpp
string& meal = food;
```

The `&` may appear in different positions between the type and the name:

```cpp
int& ref = x;
int & ref = x;
int &ref = x;
```

A reference cannot be null and cannot be reseated to refer to a different object.

References are useful for passing objects to functions:

```cpp
void modify(int& x) {
    x = 100;
}

modify(a);
```

A pointer can provide a similar behavior:

```cpp
void modify(int* x) {
    *x = 100;
}

modify(&a);
```

The following syntax declares a reference to an array of three `int` values:

```cpp
int (&ref)[3];
```

An array of references is invalid in C++:

```cpp
int &ref[3];
```

The following syntax declares a reference to a function:

```cpp
int (&ref)(int, int) = sum;
```

A reference cannot be created without initialization.
