# Type conversion 

There are two kinds of type conversions available in isis at runtime.
* The exact conversion used when creating value-objects from basic values. 
* The automatic conversion is used when copying data from one type to another.


# exact conversion at object creation (`util::Value` only)

This simple conversion is used always used when a `util::Value` is created from a basic c/c++ value. 
It tries to lexically map the value exactly into the type of the `util::Value`. 
No rounding or any other change to the "value" is allowed.

So apart from the direct creation

```c++
util::Value<int8_t> x=(int8_t)5;
```

a exact conversion is also allowed:

```c++
util::Value<int8_t> x="5";
```

But anything which would change the value like

```c++
util::Value<int8_t> x=5.5; // rounding would change the value
util::Value<int8_t> x="5.5"; // again rounding would change the value

util::Value<uint8_t> x=-5; // cannot be represented as unsigned 8 bit
util::Value<uint8_t> x="500"; // again cannot be represented as unsigned 8 bit
```

will throw an "bad lexical cast" exception because it would need the value to be changed to fit into the target type.

The technical base of that is `boost::lexical_cast` . Check the [boost documentation](http://www.boost.org/doc/libs/1_35_0/libs/conversion/lexical_cast.htm) if you're interested in the details.

As only `util::Value` can be directly created from an existing value, this conversion applies only to that.


# automatic conversion between typed objects (`util::Value` and `data::ValuePtr`)

The automatic conversion is used each time a value (or an array) is transferred between type-objects with different type. An when its explicitely requested, of course.
This conversion is allowed to change the values if neccessary and if the meaning is not lost (like rounding for example).

## automatic conversion of `util::Value`

The most basic use of the automatic conversion (and an example for the explicit usage of the conversion) is `util::Value::as`.

```c++
util::Value<std::string> x="500.51"; // so we have a float-Value stored as string
uint16_t y = x.as<uint16_t>(); // allowed although it will loose precission
uint8_t  z = x.as<uint8_t>();  // not allowed, value would loose its meaning
```

If in this case a conversion cannot be done (like the conversion to uint8_t) an error is sent to the logging system.


