# The dynamic type system

Isis features a run-time type system based on the classes `util::Value` and `data::ValuePtr`. These templated classes form objects which can store any of the data types known to isis. They then know their own type specified by an internal ID.

## known data types

type    |name (returned by Value::typeName())|notes
------------------------|---------|--------
int8_t                  |s8bit
uint8_t                 |u8bit
int16_t                 |s16bit
uint16_t                |u16bit
int32_t                 |s32bit
uint32_t                |u32bit
float                   |float
double                  |double
util::rgb_color         |color    |struct{int8_t r,g,b;}
std::string             |string
util::ivector4          |ivector4 |typedef of vector4\<int_32\>
util::fvector4          |fvector4 |typedef of vector4\<float\>
util::dvector4          |dvector4 |typedef of vector4\<double\>
boost::posix_time::ptime|timestamp|see [[ptime in boost|http://www.boost.org/doc/libs/1_35_0/doc/html/date_time/posix_time.html#date_time.posix_time.ptime_class]]
boost::gregorian::date  |date     |see [[date in boost|http://www.boost.org/doc/libs/1_35_0/doc/html/date_time/gregorian.html#date_time.gregorian.date_class]]

 * for the common integer types refer to [[int8_t(3)|http://linux.die.net/man/3/int8_t]]
 * for invalid floating point values use `-inf`, because `NaN` compares "not equal" to itself

## Value and ValuePtr

As already mentioned the template classes `util::Value` and `data::ValuePtr`
are the foundation of the type system of isis.
They are derived from the non templated type-free classes `ValueBase` and
`ValuePtrBase`. Thus, through polymorphy, pointers or references to 
`util::Value` or `data::ValuePtr` can be used as pointers/references to these 
base classes. This makes them independent from their actual type. 

`ValueBase` and `ValuePtrBase` provide interface functions to, for example,
determine the ID and the according (human readable) name of the stored
data type.

While `util::Value`s can be used to store scalar values of a given type, 
`data::ValuePtr` is designed as a smart pointer to arrays of the given type.
The elements of a `data::ValuePtr` can be accessed via the `[]`-operator just 
like the elements of a normal c-array. And like for the c-arrays there is no 
boundary check. (OK ... actually there is one, if debug-logging was enabled for the compile.)

## Creation of Value objects

### Simple creation of `util::Value`

```c++
util::Value<int32_t> a(5); // or
util::Value<int32_t> a=5;
```

### Creation of a specific `Value` from other types.
You can create `util::Value`s from other types, if they can be
interpreted as the type of these `util::Value`.

```c++
util::Value<float> a("5"); // or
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

### Simple creation of `data::ValuePtr`

Create a `data::ValuePtr` from newly allocated memory.

```c++
int32_t *p=( int32_t * )calloc( 5, sizeof( int32_t ) );
data::ValuePtr<int32_t> ptr(p , 5);
// or
data::ValuePtr<int32_t> ptr(( int32_t * )calloc( 5, sizeof( int32_t ) ) , 5);
```

You will always have to allocate memory in order to create a `data::ValuePtr` 
but you won't have to care for that memory once the `data::ValuePtr` is created.
`data::ValuePtr` handles the memory automatically. Which includes automatic 
deallocation. So the following will lead to undefined behaviour.

```c++
int32_t array[5];
data::ValuePtr<int32_t> ptr( array, 5); // will get you into double-free-hell
```

If you want to prevent automatic deallocation, specify `NonDeleter` as the
deleter for the created `data::ValuePtr`. Technically the deallocator
will be run, but (because it's NonDeleter) it will not do anything.
But in this case of course it is, again, up to you to free that memory.

```c++
int32_t array[5];
// will be ok, because this ValuePtr will not deallocate the handled memory
data::ValuePtr<int32_t> ptr( array, 5, data::ValuePtr<int32_t>::NonDeleter());
```

## references of type objects

There is a reference type for `util::Value` and `data::ValuePtr`
objects. This can be used as a convenient type-free wrapper. 

Actually these references are safe pointers for classes derived from
`ValueBase` / `ValuePtrBase`. Because of that they:

 * have to be dereferenced before using them as
   `ValueBase`/`ValuePtrBase` 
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

### creating `data::ValuePtrReference` from an existing ValuePtr

`data::ValuePtrReference`s are used quite similar to `util::ValueReference`s.

```c++
data::ValuePtrReference ref=data::ValuePtr<int32_t>(( int32_t * )calloc( 5, sizeof( int32_t ) ) , 5);

assert(not ref.isEmpty()); // there is a referenced array pointer
assert(ref->is<int32_t>()); // its of the type int32_t
```
If not created from a value, references are empty and any pointer can be assigned.

```c++
data::ValuePtrReference ref;
data::ValuePtr<int32_t> ptr(( int32_t * )calloc( 5, sizeof( int32_t ) ) , 5);


assert(ref.isEmpty()); // an reference without a referenced pointer is empty

ref=ptr;

assert(not ref.isEmpty()); // now there is a referenced pointer
assert(ref->is<int32_t>()); // its of the type int32_t
```

Because `data::ValuePtr` is a pointer, normal copy operations it will always be _cheap_. 
Thus, copying `data::ValuePtrReference` will also be a cheap operation (unlike for `util::ValueReference`). 
All copies share the same memory, so changing the elements of one will affect all.

