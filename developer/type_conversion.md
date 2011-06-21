# Type conversion 

There are two kinds of type conversions available in isis at runtime.
* the exact conversion used when implicitely converting or creating value-objects
* the automatic conversion is used when a conversion is explicitely requested


## exact conversion at object creation (`util::Value` only)

This simple  conversion is  used always used  when a  `util::Value` is
created from  a basic c/c++ value or  another `util::Value`. It
tries  to  lexically  map the  value  exactly  into  the type  of  the
`util::Value`.  No rounding  or any  other  change to  the "value"  is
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

But anything which would change the value like

```c++
util::Value<int8_t> x=5.5; // rounding would change the value
util::Value<int8_t> x="5.5"; // again rounding would change the value

util::Value<uint8_t> x=-5; // cannot be represented as unsigned 8 bit
util::Value<uint8_t> x="500"; // again cannot be represented as unsigned 8 bit

util::Value<uint16_t> x(500); // this is ok
util::Value<uint8_t>  y=x // this isn't - 500 cannot be represented as unsigned 8 bit
```

will throw an "bad lexical cast" exception because it would need the
value to be changed to fit into the target type. 

There is  also no conversion  into the basic  types.  The only  type a
value-object  can be  casted  to  is its  actual  base-type. But  some
implicit type conversions are done by c++ itself.

```c++
util::Value<float> v_float=M_PI; // create a float-value
float c_float=v_float; // there is an implicit cast from util::Value<float> to float
int c_int=v_float; // this also does an implicit cast from util::Value<float> to float (and then c++ does cast from float to int)
// std::string c_string=v_float; // c++ does not know a cast from float to string - won't compile
util::Value<std::string> v_string=static_cast<util::_internal::ValueBase&>(v_float); // but util::Value does (this is an implicit conversion at creation)
util::Value<int> v_int=v_float; // so this will fail at runtime (conversion at creation cannot change values)
```

The technical base of that is `boost::lexical_cast`. Check the
[boost documentation](http://www.boost.org/doc/libs/1_35_0/libs/conversion/lexical_cast.htm)
if you're interested in the details. 


## automatic conversion of value-objects (`util::Value` and `data::ValuePtr`)

The  automatic conversion  is  used  each time  a  type conversion  is
explicitly requested for a value-object.

This conversion  is allowed to change  the values if  necessary and if
the  meaning  is not  lost  (eg. rounding  is  allowed  here).  If  an
automatic conversion fails an error is sent to the logging system. But
it will **not** raise an exception.

### automatic conversion of `util::Value`

Automatic conversions of `util::Value` are allowed to change the value
through rounding. But any further changing of the data, like scaling or
offset is not allowed.

The most basic use of the automatic conversion is `util::Value::as`.

```c++
util::Value<std::string> x="500.51"; // so we have a floating point number stored as string
float y = x.as<float>(); // all fine, value can exactly be represented
uint16_t y = x.as<uint16_t>(); // allowed although it will loose precision
uint8_t  z = x.as<uint8_t>();  // not allowed, the rounded 501 won't fit into 8 bits
```

