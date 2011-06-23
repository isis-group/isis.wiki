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
without  knowing its  actual type.  This can  be usefull  for function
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

There is  also no conversion  into the basic  types.  The only  type a
value-object  can be  casted  to  is its  actual  base-type. But  some
implicit type conversions are done by c++ itself.

```c++
util::Value<float> v_float=M_PI; // create a float-value
float c_float=v_float; // there is an implicit cast from util::Value<float> to float
int c_int=v_float; // the same implicit cast from util::Value<float> to float (and then c++ casts from float to int)
std::string c_string=v_float; // c++ does not know a cast from float to string - won't compile
```

Remember that the  actual conversion is done at  runtime.  So, in many
cases, you will not get a conversion error until you run the programm.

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
int_foo(y); // ok - no rounding neccessary
int_foo(z); // cannot be convertet into int without loosing "meaning"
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

