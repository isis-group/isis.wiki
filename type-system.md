# The dynamic type system

Isis features a runtime type system based on the classes Type and TypePtr. These templated classes form objects which can store any of the datatypes known to isis. They then know their own type specified by an internal ID.

## known datatypes

type    |name (returned by Type::typeName())|notes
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

## Type and TypePtr

As already mentioned the template classes `util::Type` and `data::TypePtr`
are the foundation of the type system of isis.
They are derived from the non templated type-free classes `TypeBase` and
`TypePtrBase`. Thus, through polymorphy, pointers or references to 
`util::Type` / `data::TypePtr` can be used as pointers/references to these 
base classes. Which makes them independent from their actual type. 

`TypeBase` and `TypePtrBase` provide interface functions to, for example,
determine the ID and the according (human readable) name of the stored
datatype.

While the `util::Type` stores scalar objects `data::TypePtr` is designed
as a smart pointer to arrays of the given type.

## Creation of Type objects

### Simple creation of an `util::Type` object

```c++
util::Type<int32_t> a(5); // or
util::Type<int32_t> a=5;
```

### Creation of a specific `Type` from other types.
You can create `util::Type` objects from other types, if they can be
converted into the type of these `util::Type`-object.

```c++
util::Type<float> a("5"); // or
util::Type<float> a="5";
```

Trying to create a `util::Type`-object from a value which cannot be
converted into the type of these object will result in an
`boost::bad_lexical_cast`-exception raised at runtime.
For example creating a `util::Type`-object of type `int32_t` from 5.5
will fail. 

```c++
util::Type<int32_t> a("5.5"); // will raise boost::bad_lexical_cast
util::Type<int32_t> a=5.5; // will raise boost::bad_lexical_cast as well
```

Note, that no rounding is done in this initialisation. Thus trying to
crate an ```int32_t``` from 5.5 as above results in the described
exception. 

### Simple creation of an `data::TypePtr` object

Create a `data::TypePtr` from newly allocated memory.

```c++
int32_t *p=( int32_t * )calloc( 5, sizeof( int32_t ) );
data::TypePtr<int32_t> ptr(p , 5);
// or
data::TypePtr<int32_t> ptr(( int32_t * )calloc( 5, sizeof( int32_t ) ) , 5);
```

Note, that `data::TypePtr` handles memory automatically. Which includes
automatic deallocation. So the following will lead to undefined
behaviour.

```c++
int32_t array[5];
data::TypePtr<int32_t> ptr( array, 5); // will get you into double-free-hell
```

If you want to prevent automatic deletion specify `NonDeleter` as the
deleter for the created `data::TypePtr`. Technically the deallocator
will be run, but (because it's NonDeleter) it will not do anything.

```c++
int32_t array[5];
// will be ok, because this TypePtr will not deallocate the handled memory
data::TypePtr<int32_t> ptr( array, 5, data::TypePtr<int32_t>::NonDeleter());
```

## references of type objects

There is a reference type for `util::Type` and `data::TypePtr`
objects, this can be used as a convenient type-free wrapper. 

Actually these references are safe pointers for classes derived from
`TypeBase` / `TypePtrBase`. Because of that they:

 * have to be dereferenced before using them as
   `TypeBase`/`TypePtrBase` 
 * can be empty (means they don't contain any value and don't have a
   type) 

### creating `util::TypeReference` from existing values

```c++
util::TypeReference ref=util::Type<int32_t>("5");

assert(not ref.empty()); // there is a referenced value
assert(ref->is<int32_t>()); // its of the type int32_t
```

```c++
util::TypeReference ref;
util::Type<int32_t> a="5";

assert(ref.empty()); // an reference without a referenced value is empty

ref=a;

assert(not ref.empty()); // now there is a referenced value
assert(ref->is<int32_t>()); // its of the type int32_t
assert(ref->as<uint8_t>() == (uint8_t)5); // but you can also use it as 8bit unsigned integer
assert(ref->as<std::string>() == "5"); // or as as string
```

Note, that these references (in contrast to c++-references) really do
store a copy of the values. So deleting `a` from the example above
will not have any effect on `ref`.
