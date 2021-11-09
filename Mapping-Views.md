When you do a `.keys()`, a `.values()` or `.items()` what are you actually getting?

Most think they're just getting an iterable over the keys, values or (key, value) pairs. 
This is true, but you're actually getting more. You're getting a **Mapping View** instance. 
This object is _Iterable_ (and _Sized_), yes, but is also a _Container_ (which means you can do a
`x in container` on it, and in the case of subclasses `KeysView` and `ItemsView`, even has the 
`Set` interface (think of the core of the builtin `set` type, though the builtin `set` has a few 
extra methods). 

(TODO: Include some links to a tutorial about them, and recipes around them). 

You can take that for granted most of the time,
but you may need to, or want to, customize behavior here too. 
You might want to change how an existing functionality works (say, implement database-specific optimizations of 
the iteration, or containment) or add some functionality. 
ou'll need to know a little bit about what these `MappingViews` must be like. 


Looking into the code of CPython, you'll end up in C code, so I looked at `pypy` code. 

Here's what I found [here](https://foss.heptapod.net/pypy/pypy/-/blob/branch/py3.8/lib-python/3/_collections_abc.py#L694).


```python
class MappingView(Sized):

    __slots__ = '_mapping',

    def __init__(self, mapping):
        self._mapping = mapping

    def __len__(self):
        return len(self._mapping)

    def __repr__(self):
        return '{0.__class__.__name__}({0._mapping!r})'.format(self)


class KeysView(MappingView, Set):

    __slots__ = ()

    @classmethod
    def _from_iterable(self, it):
        return set(it)

    def __contains__(self, key):
        return key in self._mapping

    def __iter__(self):
        yield from self._mapping


class ItemsView(MappingView, Set):

    __slots__ = ()

    @classmethod
    def _from_iterable(self, it):
        return set(it)

    def __contains__(self, item):
        key, value = item
        try:
            v = self._mapping[key]
        except KeyError:
            return False
        else:
            return v is value or v == value

    def __iter__(self):
        for key in self._mapping:
            yield (key, self._mapping[key])


class ValuesView(MappingView, Collection):

    __slots__ = ()

    def __contains__(self, value):
        for key in self._mapping:
            v = self._mapping[key]
            if v is value or v == value:
                return True
        return False

    def __iter__(self):
        for key in self._mapping:
            yield self._mapping[key]

```


# Notes

Note that the views' `__contains__` and `__iter__` really pass on the work to the wrapped `_mapping`'s 
`__contains__` and `__iter__`.
So if you're here to optimize those, you should really optimize them at the level of your mapping 
(i.e. your `KvReader`/`KvPersister`, often just called "store" here). 


