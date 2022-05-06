Welcome to the dataclasses-json wiki!
```
import typing
from dataclasses import field
from dataclasses import make_dataclass
from typing import Dict
from typing import List
from typing import Union

import dataclasses_json

SERDE_TYPE_FIELD_NAME = '__dataclass_json_type__'


def dataclass_json_typed_subclass(_cls: type = None, *, type_in_json: str = None):
    """

    @dataclass_json_typed_subclass(type_in_json="lol")
    @dataclass_json
    class Example:
        ...
    """

    def wrap(cls):
        return _process_subclass(cls, type_in_json)

    if _cls is None:
        return wrap
    return wrap(_cls)


# Dict[superclass type, Dict[type in json str, subclass type]]
_subclasses: Dict[type, Dict[str, type]] = dict()

# Dict[type in json str, subclass type]
_registered_type_in_json: Dict[str, type] = dict()


def _process_subclass(cls: type, type_in_json: str = None):
    if type_in_json is None:
        type_in_json = cls.__name__

    if type_in_json in _registered_type_in_json:
        raise Exception(f"Dataclass_json: type to serialize `{type_in_json}` has already been registered "
                        f"for class `{_registered_type_in_json[type_in_json].__name__}`")

    # creating a class dynamically adding the SERDE file. Trick to avoid having to change the
    # serialization on the fly (since dataclasses_json is structured in a way we can't)
    cls_with_serialization = make_dataclass(cls.__name__,
                                            fields=[(SERDE_TYPE_FIELD_NAME, str, field(default=type_in_json))],
                                            bases=(cls,))

    _registered_type_in_json[type_in_json] = cls_with_serialization

    # add decoders to super class
    for base in cls.__mro__:
        _subclasses.setdefault(base, dict()).setdefault(type_in_json, cls_with_serialization)

        types = [
            base,
            List[base],
            typing.Mapping[str, base],
            typing.Mapping[float, base],
            typing.Mapping[int, base]
        ]

        types_with_null = [Union[base_type, type(None)] for base_type in types] + types

        for type_with_null in types_with_null:
            dataclasses_json.global_config.decoders.setdefault(type_with_null, decode_subclass_recursive(base))

    return cls_with_serialization


def decode_subclass_recursive(superclass: type):
    def decode_object_contains_dataclass(obj):
        if obj is None:
            return None
        if isinstance(obj, typing.Mapping) and SERDE_TYPE_FIELD_NAME in obj:
            return _subclasses[superclass].get(obj.get(SERDE_TYPE_FIELD_NAME)).from_dict(obj)
        elif isinstance(obj, typing.Mapping) and SERDE_TYPE_FIELD_NAME not in obj:
            return dict((decode_object_contains_dataclass(k),
                         decode_object_contains_dataclass(v)) for k, v in
                        obj.items())
        elif isinstance(obj, typing.Collection) and not isinstance(obj, str) \
                and not isinstance(obj, bytes):
            return list(decode_object_contains_dataclass(v) for v in obj)
        else:
            return obj

    return decode_object_contains_dataclass
```


```
import dataclasses

from dataclasses_json import dataclass_json
from typing import List

from dataclasses_json_typed.dataclasses_json_typed import dataclass_json_typed_subclass


@dataclass_json
@dataclasses.dataclass
class MySuperClass:
    pass


@dataclass_json_typed_subclass(type_in_json='MySubClass')
@dataclass_json
@dataclasses.dataclass
class MySubClass(MySuperClass):
    myInt: int


@dataclass_json
@dataclasses.dataclass
class MySuperClassContainer:
    values: List[MySuperClass]


class TestDataclassJsonSerde:
    def test_serde_with_superclass_subclass(self):
        subclass = MySuperClassContainer(values=[MySubClass(myInt=1)])
        subclass_dict = subclass.to_dict()
        subclass_deserialized = MySuperClassContainer.from_dict(subclass_dict)
        assert subclass == subclass_deserialized
        assert isinstance(subclass_deserialized, MySuperClassContainer)

```
