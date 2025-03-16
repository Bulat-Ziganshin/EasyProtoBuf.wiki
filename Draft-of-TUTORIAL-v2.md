Let me demonstrate this with an example. Let’s create the following `tutorial.proto` file:
```proto
message Person
{
    string name = 1;
    int32 age = 2;
    repeated string pets = 3;
}
```

Then use `protoc` and `CodeGen` to "compile" it:
```
protoc tutorial.proto -otutorial.pbs
codegen tutorial.pbs >tutorial.pb.cpp
```

`CodeGen` will generate a C++ struct and (de)serialization functions from it:
```cpp
struct Person
{
    std::string name;
    int32_t age = 0;
    std::vector<std::string> pets;

    void encode(easypb::Encoder &pb) const;
    void decode(easypb::Decoder pb);
};
// ... implementation of Person::encode/decode
```
... where the types of scalar fields follow the official ProtoBuf [guidelines][] on the ProtoBuf->C++ type mapping, while the repeated type is enclosed in `std::vector`.

The generated `Person::encode`/`Person::decode` functions implement all the logic for (de)serializing the `Person` type. However, if you simply need to create/decode a memory buffer, it’s more convenient to use these two high-level functions, which internally call the aforementioned ones:
```cpp
// Encode Person into a string buffer
std::string protobuf_msg = easypb::encode(person);

// Decode Person from a string buffer
Person person2 = easypb::decode<Person>(protobuf_msg);
```

You can make `CodeGen` use other types instead of `string`/`vector`. For example, with the options `-s std::string_view -r std::list`, you’ll get:
```cpp
    std::string_view name;
    int32_t age = 0;
    std::list<std::string_view> pets;
```
... but be careful with `string_view` — when decoding, these fields will contain references to parts of the string you passed to `easypb::decode`. On the one hand, this is much more efficient — the decoder won’t allocate a separate memory buffer for each `std::string`. On the other hand, you must ensure that the string passed to `easypb::decode` is not deleted/moved while these `string_view` references are in use. By the way, `CodeGen` itself uses this trick.

In the future, we plan to add per-field type customization.

**To do:**
1. Add a map field to the basic example (once they are implemented by `CodeGen`).
2. Add `Department{Person, repeated Department}` as the next step.
3. Setting default values, and there is always a default value
4. Working with has_ fields
5. Requirements for the types used in -s and -r (or just write them in full docs)


***


Продемонстрирую это на примере. Создадим такой proto-файл:
```proto
message Person
{
    string name = 1;
    int32 age = 2;
    repeated string pets = 3;
}
```

Используем protoc и CodeGen для его "компиляции":
```
protoc ...
codegen ...
```

CodeGen сгенерирует по нему C++ struct и функции (де)сериализации:
```cpp
struct Person
{
    std::string name;
    int32_t age = 0;
    std::vector<std::string> pets;

    void encode(easypb::Encoder &pb) const;
    void decode(easypb::Decoder pb);
};
// ... реализация Person::encode/decode
```
.. где типы скалярных полей follows the official ProtoBuf [guidelines][] on the ProtoBuf->C++ type mapping,
while the repeated type is enclosed in `std::vector`.

Сгенерированные функции Person::encode/decode реализуют всю логику (де)сериализации типа Person,
но если вам нужно просто создать/декодировать a memory buffer, удобнее использовать вот эти две высокоуровневые функции,
которые внутри себя вызывают вышеназванные:
```cpp
// Encode Person into a string buffer
std::string protobuf_msg = easypb::encode(person);

// Decode Person from a string buffer
Person person2 = easypb::decode<Person>(protobuf_msg);
```

Вы можете заставить CodeGen использовать другие типы вместо string/vector, например
с опциями `-s std::string_view  -r std::list` получим:
```cpp
    std::string_view name;
    int32_t age = 0;
    std::list<std::string_view> pets;
```
... но будьте осторожны со string_view - при декодировании
в эти поля запишутся ссылки на части той строки, которую вы передали в easypb::decode.
С одной стороны, это гораздо эффективней - декодер не будет выделять отдельную память
для каждой std::string. С другой стороны, при этом вы должны сами проследить,
чтобы исходная строка не была удалена/перемещена пока используются эти string_view.
Кстати, и сам CodeGen использует этот трюк.

В будущем мы планируем добавить per-field type customization.

to do:
1. add a map field to the basic example (once they are implemented by CodeGen)
2. add Department{Person, repeated Department} as the next step