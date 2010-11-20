# The dynamic type system

Isis features a runtime type system based on the classes util::Type and data::TypePtr. These templated classes form objects which can store any of the datatypes known to isis. They then know their own type specified by an internal ID.

## known datatypes

type|name (returned by Type<>::typeName()) |notes
--------------|---------------------------------------------------|--------
int8_t|s8bit
uint8_t|u8bit
int16_t|s16bit
uint16_t|u16bit
int32_t|s32bit
uint32_t|u32bit
float|float
double|double
util::rgb_color|color|struct{int8_t r,g,b;}
std::string|string
util::ivector4|ivector4|typedef of vector4<int_32>
util::fvector4|fvector4|typedef of vector4<float>
util::dvector4|dvector4|typedef of vector4<double>
boost::posix_time::ptime|timestamp|see [http://www.boost.org/doc/libs/1_35_0/doc/html/date_time/posix_time.html#date_time.posix_time.ptime_class ptime in boost]
boost::gregorian::date|date|see [http://www.boost.org/doc/libs/1_35_0/doc/html/date_time/gregorian.html#date_time.gregorian.date_class date in boost]
