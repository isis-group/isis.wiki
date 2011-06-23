# Type conversion 

There are two kinds of type conversions available in isis at runtime.

* the exact conversion used when implicitly converting or creating value-objects
* the automatic conversion is used when a conversion is explicitly requested


## exact conversion at object creation (`util::Value` only)

This simple  conversion is  used always used  when a  `util::Value` is
copy-created  from a basic  c/c++ value  or another  `util::Value`. It
tries  to  lexically  map the  value  exactly  into  the type  of  the
`util::Value`.   No rounding  or any  other change  to the  "value" is
allowed.

So, apart from the direct creation

```c++
util::Value<int8_t>  x=(int8_t)5; // create from the basic type
```

a exact conversion is also allowed:

```c++
util::Value<int8_t>  x="5"; // create from a different basic type
util::Value<int16_t> y=x; // create from a different util::Value
```

The  copy-creation  of `util::Value`  can  also  use  any instance  of
`ValueBase`. So  you can  create an `util::Value`-object  from another
without  knowing its  actual type.  This can  be useful  for function
parameters.

```c++
int int_foo(const util::_internal::ValueBase &ref){
	util::Value<int> ret=ref; // convert-create from whatever it is
	return ret; // return as int
}

util::Value<float> x=5; // create a float-value
util::Value<short> y=5; // create a short-value

int_foo(x); // use it as its base
int_foo(y); // use it as its base
```

But anything which would change the value like

```c++
util::Value<int8_t> x=5.5; // rounding would change the value
util::Value<int8_t> x="5.5"; // again rounding would change the value

util::Value<uint8_t> x=-5; // cannot be represented as unsigned 8 bit
util::Value<uint8_t> x="500"; // again cannot be represented as unsigned 8 bit

util::Value<uint16_t> x(500); // this is ok
util::Value<uint8_t>  y=x // this isn't - 500 cannot be represented as unsigned 8 bit

int_foo(util::Value<float>(M_PI)); // 3.14 cannot be represented as int
```

will throw a "bad lexical cast" exception because it would need the
value to be changed to fit into the target type. 

There is  also no general conversion  into the basic  types.  The only
basic  type   a  value-object  can   be  casted  to,  is   its  actual
base-type. But some implicit type conversions are done by c++ itself.

```c++
util::Value<float> v_float=M_PI; // create a float-value
float c_float=v_float; // there is an implicit cast from util::Value<float> to float
int c_int=v_float; // the same implicit cast from util::Value<float> to float (and c++ casts from float to int)
std::string c_string=v_float; // c++ does not know a cast from float to string - won't compile
```

Remember that the  actual conversion is done at  runtime.  So, in many
cases, you will not get a conversion error until you run the program.

The technical base of that is `boost::lexical_cast`. Check the
[boost documentation](http://www.boost.org/doc/libs/1_35_0/libs/conversion/lexical_cast.htm)
if you're interested in the details. 


## automatic conversion of value-objects (`util::Value` and `data::ValuePtr`)

The  automatic conversion  is  used  each time  a  type conversion  is
explicitly requested for a value-object.

This conversion  is allowed to change  the values if  necessary and if
the general meaning is not lost (eg. rounding is allowed here).  If an
automatic conversion fails an error is sent to the logging system. But
it will **not** raise an exception. Thus the program will not abort.

### automatic conversion of `util::Value`

Automatic conversions of `util::Value` are allowed to change the value
through rounding. But  any further changing of the  data, like scaling
or offset is forbidden.

The most basic use of the automatic conversion is `util::Value::as`.

```c++
util::Value<std::string> x="500.51"; // so we have a floating point number stored as string
float y = x.as<float>(); // all fine, value can exactly be represented
uint16_t y = x.as<uint16_t>(); // allowed although it will loose precision
uint8_t  z = x.as<uint8_t>();  // not allowed, the rounded 501 won't fit into 8 bits
```

Again,  as `as`  is  actually implemented  in  the type  free base  of
`util::Value` you can use it without even knowing the type.


```c++
int int_foo(const util::_internal::ValueBase &ref){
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
void print(const util::_internal::ValueBase &ref){
	std::cout <<  ref.as<std::string>() << std::endl; 
}

util::Value<float> x=M_PI; // create a float-value
util::Value<short> y=5; // create a short-value
util::Value<std::string> z="Hello World"; // create a string

print(x);
print(y);
print(z);
```

Et voilà. You got an universal printing function for `util::Value`!


Of  course  you  could  have   just  used  the  ostream  function  for
`util::Value`:

```c++
std::cout << "x:" << x << " y:" << y << " z:" << z << std::endl;
```

But that would've been to easy ...


### automatic conversion of `data::ValuePtr`

Besides rounding, the automatic  conversion of `data::ValuePtr` is also
allowed to  use global scaling  and offset to  fit an array  of values
into another type.

The general rules are:

- currently only real numbers,  `std::complex` out of real numbers and
  `bool` are supported
- if  possible scaling  is always  done  _around zero_  (zero in  the
  source will also become zero in the target)
- if  converting from  signed to  unsigned the  values will  be offset
  (minimum of the source will become zero in the target)
- if downscaling is done, a warning will be sent to the logging system
- a conversion to floating point will never scale or offset
- a conversion from  floating point to integral will  always scale up
  to fill the whole range of the target type
- a conversion from  integral to integral will never  scale up, and it
  will only scale down if the source range does not fit into the range
  of the target type
- converting from real numbers  to std::complex is allowed, converting
  from std::complex to real numbers isn't
- when converting from `bool` "1" will be used for true, "0" for false
- when converting  to `bool`,  anything but "0"  will become  true (no
  scaling will be used)

As  `data::ValuePtr`-objects are never  directly created  from values,
there is no conversion at creation.

The  most  basic  conversion function  is  `data::ValuePtr::copyToNew`
which  actually creates  a new  `data::ValuePtr` of  a given  type and
converts the data from the calling  `data::ValuePtr` into that.

And again this is a member of the type-free base class. So you can use
it without knowing the type of the source.

```c++
data::ValuePtr<int8_t> toInt8(const data::_internal::ValuePtrBase &src){
	return src.copyToNew<int8_t>();//convert into an 8bit array regardless of the current type
}

data::ValuePtr<short> x(3); // create an array for short-values
x[0]=std::numeric_limits<short>::min();
x[1]=0;
x[2]=std::numeric_limits<short>::max();

data::ValuePtr<int> y(3); // create an array for int-values
y[0]=std::numeric_limits<int>::min();
y[1]=0;
y[2]=std::numeric_limits<int>::max();

std::cout << toInt8(x) << std::endl; // 3#-127|0|127
std::cout << toInt8(y) << std::endl; // 3#-127|0|127
```
