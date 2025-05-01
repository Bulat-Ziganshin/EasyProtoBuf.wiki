There are a few big features that I plan to implement

Library:
1. Modify API to support defining encode/decode functions for any C++ type
(now encode/decode are defined as class methods, which limits them to user-defined C++ classes)

2. Provide universal `put_map<KEY_TYPE, VALUE_TYPE>` and get_map templates,
and then use C-style preprocessor to define old-style methods, e.g. `put_map_int32_string == put_map<PB_INT32, PB_STRING>`

3. Decoder - include a pointer to the deallocation function (now the memory should be manually handled).
It will increase the size of the data passed to subdecoders, though - how can we improve that?

4. Encoder - allow to use any kind of internal memory buffer (string, vector<char>, custom type),
and return this object once encoding is finished (use std::any?)

0. And of course, finish docs!


Codegen:
1. Learn the ProtoBuf rules of using non-local type names

1. Support for maps, enums, and nested types. The library can already deal with them all.
The final goal is dog-feeding - Codegen should be able to generate descriptor.pb.cpp

2. Allow to specify C++ type for each message field individually

3. Own .proto parsing, which would allow to use Codegen directly w/o ProtoC

4. Develop a model for translation of one-of fields

5. Explore the generation of shared_ptr for nested data structures


