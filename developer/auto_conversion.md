# automatic conversion of value-objects (`util::Value` and `data::ValueArray`)

The  automatic conversion  is  used  each time  a  type conversion  is
explicitly requested for a value-object.

- This conversion  is allowed to change  the values if  necessary and 
  if the general meaning is not lost (eg. rounding is allowed here).  
- If an automatic conversion fails, an error is sent to the logging 
  system. But it will **not** raise an exception. 
    - Thus the program will not abort.
- Rounding will always be done to the nearest integer

## automatic conversion of `util::Value`

Automatic conversions of `util::Value` are allowed to change the value
through rounding. But  any further changing of the  data, like scaling
or offset is forbidden.

### extract values of a specific type from any `Value` via `ValueBase::as`

The most basic use of the automatic conversion on `Value`s is the member function `as`.

If the target type is the actual type of the `Value`-object, a simple static_cast to that type is done.
Otherwise, the automatic conversion described above will be used.

```c++
util::Value<std::string> x="500.51"; // so we have a floating point number stored as string

std::string s = x.as<std::string>(); // no conversion, just an implicit cast to std::string
float y = x.as<float>(); // conversion all fine, value can exactly be represented 
uint16_t y = x.as<uint16_t>(); // conversion allowed although it will loose precision
uint8_t  z = x.as<uint8_t>();  // conversion not allowed, the rounded 501 won't fit into 8 bits
```

Again,  as `as`  is  actually implemented  in  the type  free base  of
`util::Value` (`util::ValueBase`) you can use it without even knowing the type.

```c++
int int_foo(const util::ValueBase &ref){
	return ref.as<int>(); // return as int - regardless of what it was
}

util::Value<float> x=M_PI; // create a float-value
util::Value<short> y=5; // create a short-value
util::Value<std::string> z="Hello World"; // create a string

int_foo(x); // ok - rounding will be done
int_foo(y); // ok - no rounding necessary
int_foo(z); // cannot be converted into int without loosing "meaning"
```

Maybe right now you thought: "If that works for ``as<std::string>``, I
could ...". Sure, you can:

```
void print(const util::ValueBase &ref){
	std::cout <<  ref.as<std::string>() << std::endl; 
}

util::Value<float> x=M_PI; // create a float-value
util::Value<short> y=5; // create a short-value
util::Value<std::string> z="Hello World"; // create a string

print(x);
print(y);
print(z);
```

Et voila. You got an universal printing function for `util::Value`!


Of  course  you  could  have   just  used  the  ostream  function  for
`util::Value`:

```c++
std::cout << "x:" << x << " y:" << y << " z:" << z << std::endl;
```

But that would've been to easy ...

### creating a copy of a `Value` (maybe of another type) without knowing the source and the target type (at compile time)

If you as well do not know the target type, but can determine its typeid at runtime you can use `copyByID`.

```c++
util::ValueReference id_foo(const util::ValueBase &ref,unsigned short ID){
	return ref.copyByID(ID); // return as whatever is requested
}

util::Value<float> x=M_PI; // create a float-value
util::Value<short> y=5; // create a short-value
util::Value<std::string> z="255.1"; // create a string

std::cout << id_foo(x,util::Value<int>::staticID) << std::endl; // will be ok, rounding is allowed
std::cout << id_foo(y,util::Value<uint8_t>::staticID) << std::endl; // will be ok, "5" fits into 8bit
std::cout << id_foo(z,util::Value<uint8_t>::staticID) << std::endl; // will be ok, rounded 255 fits into 8bit
```

Notice that, as we don't know the return value at compile time, we have to use `util::ValueReference` instead of a "proper" `util::Value`.

Also notice that you can directly send `util::ValueReference` to an std::ostream.

### copy/convert the value from one `Value`-object to another without knowing anything about them

Using the static function `ValueBase::convert`, you can also copy the value of any existing `Value`-object to another existing `Value`-object independent of their type. 

The function will return false, if the conversion failed.

```c++

void from_to(const util::ValueBase &from,util::ValueBase &to){
	if(util::ValueBase::convert(from,to)){
		std::cout 
			<< "All is good, converted " << from.toString(true) 
			<< " to " << to.toString(true) << std::endl;
	} else {
		std::cout 
			<< "Whoops, could not convert " << from.toString(true) 
			<< " to " << to.getTypeName() << std::endl;
	}
	
}

util::Value<float> x; // create a float-value
util::Value<short> y; // create a short-value
util::Value<std::string> z; // create a string

from_to(util::Value<int>(5),x); //ok
from_to(util::Value<int>(5),y); //ok
from_to(util::Value<int>(5),z); //ok

from_to(util::Value<int>(50000),x);//ok
from_to(util::Value<int>(50000),y);//will fail - if logging is enabled you will also get an error from the core
from_to(util::Value<int>(50000),z);//ok
```

## automatic conversion of `data::ValueArray`

Besides rounding, the automatic  conversion of `data::ValueArray` is also
allowed to  use global scaling  and offset to  fit an array  of values
into one of another type.

The general rules are:

- currently only real numbers,  `std::complex` out of real numbers and
  `bool` are supported
- if possible, scaling  is always  done  _around zero_  (zero in  the
  source will also become zero in the target)
- if  converting from  signed to  unsigned the  values will  be offset
  (minimum of the source will become zero in the target)
- if downscaling is done, a warning will be sent to the logging system
- a conversion to floating point will never scale or offset
- a conversion from  floating point to integral will  always scale (up 
  or down) to fill the whole range of the target type
- a conversion from  integral to integral will never  scale up, and it
  will only scale down if the source range does not fit into the range
  of the target type
- converting from real numbers  to std::complex is allowed, converting
  from std::complex to real numbers isn't
- when converting from `bool`, "1" will be used for true and "0" for false
  - but when converting to string the words "true"/"false" will be used
- when converting  to `bool`,  anything but "0"  will become  true (no
  scaling will be used)
  - but when converting from string "true","yes" and "y" will be interpret
    as true, everything else will be false

### copy convert an array from one `data::ValueArray` to another when the target type is known

The most basic conversion function is `data::ValueArray::copyToNew`.  It
creates a new  `data::ValueArray` of a given type  and converts the data
from the calling `data::ValueArray` into that.

And again this is a member of the type-free base class. So you can use
it without knowing the type of the source.

```c++
data::ValueArray<int8_t> toInt8(const data::ValueArrayBase &src){
	return src.copyToNew<int8_t>();//convert into an 8bit array regardless of the current type
}

data::ValueArray<short> x(3); // create an array for short-values
x[0]=std::numeric_limits<short>::min();
x[1]=0;
x[2]=std::numeric_limits<short>::max();

data::ValueArray<int> y(3); // create an array for int-values
y[0]=std::numeric_limits<int>::min();
y[1]=0;
y[2]=std::numeric_limits<int>::max();

std::cout << toInt8(x) << std::endl; // 3#-127|0|127
std::cout << toInt8(y) << std::endl; // 3#-127|0|127
```

### copy convert an array from one `data::ValueArray` to another when the type is not known


If  you don't  know the  type of  both, the  target and  the  source at
compile time  you can use  `copyToNewByID`.  Because this  function is
completely independent of the  type, it cannot return `data::ValueArray`
directly  (To instantiate a  `data::ValueArray` you  have to  specify the
type).   So instead  this function  returns `data::ValueArrayReference`.
Instead of  the type itself this  functions expects the  runtime id of
the type. This can be requested via `data::ValueArray::staticID`. Do not
use the number itself, it might change between the compiles.

```c++
data::ValueArrayReference all2(const data::ValueArrayBase &src,unsigned short ID){
	return src.copyToNewByID(ID); // convert from whatever to whatever
}

static const unsigned short int8_ID=data::ValueArray<int8_t>::staticID;

data::ValueArray<short> x(3); // create an array for short-values
x[0]=std::numeric_limits<short>::min();
x[1]=0;
x[2]=std::numeric_limits<short>::max();

data::ValueArray<int> y(3); // create an array for int-values
y[0]=std::numeric_limits<int>::min();
y[1]=0;
y[2]=std::numeric_limits<int>::max();

std::cout << all2(x,int8_ID) << std::endl;
std::cout << all2(y,int8_ID) << std::endl;
```

