There are a few big features that I plan to implement

Library:
1. Modify API to support defining encode/decode functions for any C++ type
(now encode/decode are defined as class methods, which limits them to user-defined C++ classes)

2. Provide universal `put_map<KEY_TYPE, VALUE_TYPE>` and get_map templates,
and then use C-style preprocessor to define old-style methods, e.g. `put_map_int32_string == put_map<PB_INT32, PB_STRING>`

0. And of course, finish docs!


Codegen:
1. Support for maps, enums, and one-of fields. The library can already deal with them all.
The final goal is dog-feeding - Codegen should be able to generate descriptor.pb.cpp

2. Allow to specify C++ type for each message field individually

3. Own .proto parsing, which would allow to use Codegen directly w/o ProtoC


