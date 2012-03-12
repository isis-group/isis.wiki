# The dynamic type system

Isis features a run-time type system based on the classes `util::Value` and `data::ValueArray`. These templated classes form objects which can store any of the data types known to isis. They then know their own type specified by an internal ID.

## known data types

type    |name (returned by Value::typeName())|notes
------------------------|---------|--------
int8_t                  |s8bit
uint8_t                 |u8bit
int16_t                 |s16bit
uint16_t                |u16bit
int32_t                 |s32bit
uint32_t                |u32bit
int64_t                 |s64bit
uint64_t                |u64bit
float                   |float
double                  |double
util::color24           |color    |struct{uint8_t r,g,b;}
util::color48           |color    |struct{uint16_t r,g,b;}
std::string             |string
util::ivector4          |ivector4 |typedef of vector4\<int32_t\>
util::fvector4          |fvector4 |typedef of vector4\<float\>
util::dvector4          |dvector4 |typedef of vector4\<double\>
boost::posix_time::ptime|timestamp|see [[ptime in boost|http://www.boost.org/doc/libs/1_35_0/doc/html/date_time/posix_time.html#date_time.posix_time.ptime_class]]
boost::gregorian::date  |date     |see [[date in boost|http://www.boost.org/doc/libs/1_35_0/doc/html/date_time/gregorian.html#date_time.gregorian.date_class]]

  * for the common integer types refer to [[int8_t(3)|http://linux.die.net/man/3/int8_t]]
    * you may also  have a look at chapter 3 of http://www.agner.org/optimize/calling_conventions.pdf
    * `long int` will be rejected by the type system because its size is inconsistent across compilers/platforms. Use `long long` (or, even better, `int64_t`).
  * for invalid floating point values use `-inf`, because `NaN` compares "not equal" to itself

## Value and ValueArray

As already mentioned the template classes `util::Value` and `data::ValueArray`
are the foundation of the type system of isis.
They are derived from the non templated type-free classes `ValueBase` and
`ValueArrayBase`. Thus, through polymorphy, pointers or references to 
`util::Value` or `data::ValueArray` can be used as pointers/references to these 
base classes. This makes them independent from their actual type. 

`ValueBase` and `ValueArrayBase` provide interface functions to, for example,
determine the ID and the according (human readable) name of the stored
data type.

While `util::Value`s can be used to store scalar values of a given type, 
`data::ValueArray` is designed as a smart pointer to arrays of the given type.
The elements of a `data::ValueArray` can be accessed via the `[]`-operator just 
like the elements of a normal c-array. And like for the c-arrays there is no 
boundary check. (OK ... actually there is one, if debug-logging was enabled for the compile.)

## Creation of Value objects

### Simple creation of `util::Value`

```c++
util::Value<int32_t> a=5;
```

### Creation of a specific `Value` from other types.
You can create `util::Value`s from other types, if they can be
interpreted as the type of these `util::Value`.

```c++
util::Value<float> a="5";
```

Trying to create a `util::Value` from a value which cannot be
interpreted as the requested type will result in an
`boost::bad_lexical_cast`-exception raised at run-time.
For example creating a `util::Value` of type `int32_t` from 5.5
will fail. 

```c++
util::Value<int32_t> a("5.5"); // will raise boost::bad_lexical_cast
util::Value<int32_t> a=5.5; // will raise boost::bad_lexical_cast as well
```

Note, that this is only an interpretation. No conversion/rounding is done 
in this initialisation. Thus trying to crate an ```int32_t``` from 5.5 as 
above results in the described exception. 

### Simple creation of `data::ValueArray`

Create a `data::ValueArray` from newly allocated memory.

```c++
int32_t *p=( int32_t * )calloc( 5, sizeof( int32_t ) );
data::ValueArray<int32_t> ptr(p , 5);
```
Or let the system do the allocation.

```c++
data::ValueArray<int32_t> ptr(5);
```

Creation of a `data::ValueArray` will allways be combined with a memory allocation 
(either done by you or the system).
You won't have to care for that memory once the `data::ValueArray` is created, it 
is handled automatically. Which includes automatic deallocation. So the following 
will lead to undefined behaviour.

```c++
int32_t array[5];
data::ValueArray<int32_t> ptr( array, 5); // will get you into double-free-hell
```

If you want to prevent automatic deallocation, specify `NonDeleter` as the
deleter for the created `data::ValueArray`. Technically the deallocator
will be run, but (because it's NonDeleter) it will not do anything.
But in this case of course it is, again, up to you to free that memory.

```c++
int32_t array[5];
// will be ok, because this ValueArray will not deallocate the handled memory
data::ValueArray<int32_t> ptr( array, 5, data::ValueArray<int32_t>::NonDeleter());
```

## using type objects

`util::Value`  and  `data::ValueArray`  can  always be  used  as  their
underlying basic types or their corresponding base.

### using `util::Value` as basic type

Each util::Value can be used as its type. This is done via an implicit
cast to this type implemented  for each `util::Value`.  

```c++
void foo(int bar){}

util::Value<int> five=5;
int f=five; // each util::Value can be used as its type
foo(five); // also as a parameter to functions
```

This  is using  an  `reinterpret_cast`  to the  basic  type. All  type
checking is done at compile time. So its a cheap operation.

Overloaded functions will work if they fit either the `util::Value` or the basic type (in this order)

```c++
void foo(float bar){} // will never be used
void foo(int bar){} // will be used if the next line is commented out
void foo(util::Value<int> bar){} // will be perferred


util::Value<int> five=5;
foo(five); // use as util::Value<int> or as int
```
### using `data::ValueArray` as basic array

`data::ValueArray` provides the `[]`-operator  to access the elements of
the underlying array. Although  `data::ValueArray` does know its length,
this operation is not range checked (like in the "normal" c-array)!

```c++
data::ValueArray<int> five(5); 
int x=five[4]; // just fine - get the last element
int y=five[5]; // might crash - or not - bad in any case
```

## references of type objects

There is a reference type for `util::Value` and `data::ValueArray`
objects. This can be used as a convenient type-free wrapper. 

Actually these references are safe pointers for classes derived from
`ValueBase` / `ValueArrayBase`. Because of that they:

 * have to be dereferenced before using them as
   `ValueBase`/`ValueArrayBase` 
 * can be empty (means they don't contain any value and don't have a
   type) 

### creating `util::ValueReference` from existing values

```c++
util::ValueReference ref=util::Value<int32_t>("5");

assert(not ref.isEmpty()); // there is a referenced value
assert(ref->is<int32_t>()); // its of the type int32_t
```
If not created from a value, references are empty and any value can be assigned.

```c++
util::ValueReference ref;
util::Value<int32_t> a="5";

assert(ref.isEmpty()); // an reference without a referenced value is empty

ref=a;

assert(not ref.isEmpty()); // now there is a referenced value
assert(ref->is<int32_t>()); // its of the type int32_t
assert(ref->as<uint8_t>() == (uint8_t)5); // but you can also use it as 8bit unsigned integer
assert(ref->as<std::string>() == "5"); // or as as string
```

`util::ValueReference`s (in contrast to c++-references) really do
store a copy of the values. So deleting `a` from the example above
will not have any effect on `ref`.

### creating `data::ValueArrayReference` from an existing ValueArray

`data::ValueArrayReference`s are used quite similar to `util::ValueReference`s.

```c++
data::ValueArrayReference ref=data::ValueArray<int32_t>(5);

assert(not ref.isEmpty()); // there is a referenced array pointer
assert(ref->is<int32_t>()); // its of the type int32_t
```
If not created from a value, references are empty and any pointer can be assigned.

```c++
data::ValueArrayReference ref;
data::ValueArray<int32_t> ptr(5);


assert(ref.isEmpty()); // an reference without a referenced pointer is empty

ref=ptr;

assert(not ref.isEmpty()); // now there is a referenced pointer
assert(ref->is<int32_t>()); // its of the type int32_t
```

Because `data::ValueArray` is a pointer, normal copy operations it will always be _cheap_. 
Thus, copying `data::ValueArrayReference` will also be a cheap operation (unlike for `util::ValueReference`). 
All copies share the same memory, so changing the elements of one will affect all.

