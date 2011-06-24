# lexical mapping at object creation (`util::Value` only)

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
util::Value<std::string> v_string=v_float; // but isis does ...
```

Remember that the  actual conversion is done at  runtime.  So, in many
cases, you will not get a conversion error until you run the program.

The technical base of that is `boost::lexical_cast`. Check the
[boost documentation](http://www.boost.org/doc/libs/1_35_0/libs/conversion/lexical_cast.htm)
if you're interested in the details. 

