
palgen.schemas package
**********************


Submodules
==========


palgen.schemas.palgen module
============================

**class palgen.schemas.palgen.ModuleSettings(**data: Any) ->
https://docs.python.org/3/library/constants.html#None**

   Bases: ``BaseModel``

   :Parameters:
      **data**
      (https://docs.python.org/3/library/typing.html#typing.Any) –

   ``dependencies:
   https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/pathlib.html#pathlib.Path]``

   ``extra_folders:
   https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/pathlib.html#pathlib.Path]``

   ``inherit: https://docs.python.org/3/library/functions.html#bool``

   ``manifest: https://docs.python.org/3/library/functions.html#bool``

   ``python: https://docs.python.org/3/library/functions.html#bool``

**class palgen.schemas.palgen.PalgenSettings(**data: Any) ->
https://docs.python.org/3/library/constants.html#None**

   Bases: ``BaseModel``

   :Parameters:
      **data**
      (https://docs.python.org/3/library/typing.html#typing.Any) –

   ``folders:
   https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/stdtypes.html#str]``

   ``modules: `ModuleSettings
   <#palgen.schemas.palgen.ModuleSettings>`_``

   ``output:
   https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/stdtypes.html#str]``


palgen.schemas.project module
=============================

**class palgen.schemas.project.ProjectSettings(**data: Any) ->
https://docs.python.org/3/library/constants.html#None**

   Bases: ``BaseModel``

   :Parameters:
      **data**
      (https://docs.python.org/3/library/typing.html#typing.Any) –

   ``description:
   https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/stdtypes.html#str]``

   ``folders:
   https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/pathlib.html#pathlib.Path]``

   ``name: https://docs.python.org/3/library/stdtypes.html#str``

   ``output:
   https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/stdtypes.html#str]``

   ``version: https://docs.python.org/3/library/stdtypes.html#str``


palgen.schemas.root module
==========================

**class palgen.schemas.root.RootSettings(**data: Any) ->
https://docs.python.org/3/library/constants.html#None**

   Bases: ``BaseModel``

   :Parameters:
      **data**
      (https://docs.python.org/3/library/typing.html#typing.Any) –

   **get(key, default=None)**

   **items()**

   **keys()**

   **classmethod validate(value)**
