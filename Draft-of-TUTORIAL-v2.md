Продемонстрирую это на примере. Создадим proto-файл:
```proto
message Person
{
    string name = 1;
    int32 age = 2;
    repeated string pets = 3;
}
```

CodeGen сгенерирует по нему C++ struct и функции (де)сериализации:
```cpp
struct Person
{
    std::string name;
    int32_t age = 0;
    std::vector<std::string> pets;
...
};
```
... that follows the official ProtoBuf [guidelines][] on the ProtoBuf->C++ type mapping,
while enclosing the repeated type into `std::vector`.

And on top of that, [Codegen](codegen) generates two functions
that encode/decode Person in the ProtoBuf wire format:
```cpp
// Encode Person into a string buffer
std::string protobuf_msg = easypb::encode(person);

// Decode Person from a string buffer
Person person2 = easypb::decode<Person>(protobuf_msg);
```
