EasyProtoBuf - это реализация классического подхода к сериализации для формата ProtoBuf: в своём коде вы работаете с привычными типами C++, а вся ProtoBuf-специфичная часть выносится в отдельный код, сериализующий C++ данные в бинарные буфера и обратно.

При использовании этой библиотеки, вы:
1. Используете типы C++ как обычно
2. (Де)сериализуете их в бинарные буфера в формате ProtoBuf, используя очень простое и удобное API

Утилита CodeGen генерирует готовый код (де)сериализации. С ней работы ещё меньше:
1. Пишете proto-файл, описывающий типы сообщений
2. CodeGen генерирует для каждого типа сообщений обычную C++ struct с функциями encode/decode
3. Работаете с этими структурами
4. Вызываете их функции encode/decode для преобразования в/из формата ProtoBuf


# Example

Продемонстрирую это на примере. Создадим proto-файл:
```
msg Person
{
    str name;
    int age;
    [str] pets
}
```

CodeGen генерирует по нему C++ struct и функции (де)сериализации:
```C++
struct Person
{
    std::string name;
    int age;
    std::vector<std::string> pets;
}

void encode(const Person& a) {...}
void decode(Person& a) {...}
```

Как видите, Person - это та структура, которую вы бы сами написали для этого proto-определения.
И работаете вы с ней в C++ коде как обычно.
Но теперь у вас появилась супер-сила - вы можете вызвать encode, чтобы превратить её в PB буфер,
или decode чтобы воссоздать её из буфера

(В своём коде вы работаете со структурой Person, вызывая encode/decode когда вам надо создать/распарсить бинарные данные.)

Например, если вы давно хотели братика, то можете сделать свой клон парой строчек кода:
```C++
// Clone AKA deep copy
Person clone(Person me)
{
    buf = encode(me);    // хранит вашу Person в бинарном буфере в формате ProtoBuf
    Person metoo = buf.decode
    return metoo;
}
```

Собственно, на этом всё - теперь вы знаете минимум, необходимый для использования EasyProtoBuf через CodeGen.
Хотя код, генерируемый CodeGen, поддаётся кастомизации - это описано ЗДЕСЬ.

***

Но теперь представим, что вы не хотите использовать CodeGen, а хотите вручную написать код, использующий библиотеку EasyProtoBuf.
И для того чтобы понять, как это делать, проще всего заглянуть под капот сгенерированным им функциям encode и decode.

Немножечко упрощая, encode выглядит так:

И тут всё очевидно - название каждого вызываемого метода put соответствует PB-типу поля сообщения, а первый параметр - это id поля.




# ...

EasyProtoBuf API was almost exactly copied from [protozero](https://github.com/mapbox/protozero).
Compared to it, my lib:
* implements (de)serialization of ProtoBuf map types
* lacks many small features like customizable buffer type
* adds CodeGen (but it can be easily modified to generate protozero-compatible code)
* but completely lacks the test suite

