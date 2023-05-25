
palgen.ingest package
*********************

**class palgen.ingest.Ingest**

   Bases: https://docs.python.org/3/library/functions.html#object

   **abstract ingest(files: Iterable[pathlib.Path]) ->
   https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
   https://docs.python.org/3/library/typing.html#typing.Any]]**

      :Parameters:
         **files**
         (https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

      :Return type:
         https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
         https://docs.python.org/3/library/typing.html#typing.Any]]

**class palgen.ingest.Nothing**

   Bases: `Ingest <#palgen.ingest.Ingest>`_

   **ingest(files: Iterable[pathlib.Path]) ->
   https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
   https://docs.python.org/3/library/typing.html#typing.Any]]**

      :Parameters:
         **files**
         (https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

      :Return type:
         https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
         https://docs.python.org/3/library/typing.html#typing.Any]]


Submodules
==========


palgen.ingest.file module
=========================

**class palgen.ingest.file.Empty**

   Bases: `Ingest <#palgen.ingest.Ingest>`_

   **ingest(files: Iterable[pathlib.Path]) ->
   https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
   https://docs.python.org/3/library/constants.html#None]]**

      :Parameters:
         **files**
         (https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

      :Return type:
         https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
         https://docs.python.org/3/library/constants.html#None]]

**class palgen.ingest.file.Raw**

   Bases: `Ingest <#palgen.ingest.Ingest>`_

   **ingest(files: Iterable[pathlib.Path]) ->
   https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
   https://docs.python.org/3/library/stdtypes.html#bytes]]**

      :Parameters:
         **files**
         (https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

      :Return type:
         https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
         https://docs.python.org/3/library/stdtypes.html#bytes]]


palgen.ingest.filter module
===========================

**class palgen.ingest.filter.Extension(*needles: str | re.Pattern,
regex: bool = False, unix: bool = False) ->
https://docs.python.org/3/library/constants.html#None**

   Bases: `Filter <#palgen.ingest.filter.Filter>`_

   :Parameters:
      *  **needles**
         (https://docs.python.org/3/library/stdtypes.html#str |
         ``Pattern``) –

      *  **regex**
         (https://docs.python.org/3/library/functions.html#bool) –

      *  **unix**
         (https://docs.python.org/3/library/functions.html#bool) –

   **ingest(files: Iterable[pathlib.Path]) ->
   https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path]**

      :Parameters:
         **files**
         (https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

      :Return type:
         https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path]

**class palgen.ingest.filter.Filter(*needles: str | re.Pattern, regex:
bool = False, unix: bool = False) ->
https://docs.python.org/3/library/constants.html#None**

   Bases: https://docs.python.org/3/library/functions.html#object

   Generic filter

   :Parameters:
      *  **needles**
         (https://docs.python.org/3/library/stdtypes.html#str |
         ``Pattern``) –

      *  **regex**
         (https://docs.python.org/3/library/functions.html#bool) –

      *  **unix**
         (https://docs.python.org/3/library/functions.html#bool) –

   **ingest(files: Iterable[pathlib.Path | str]) ->
   https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path]**

      :Parameters:
         **files**
         (https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path
         | https://docs.python.org/3/library/stdtypes.html#str]) –

      :Return type:
         https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path]

   **match_files(files: Iterable[pathlib.Path], attribute=None)**

      :Parameters:
         **files**
         (https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

   **match_str(other: str)**

      :Parameters:
         **other**
         (https://docs.python.org/3/library/stdtypes.html#str) –

**class palgen.ingest.filter.Name(*needles: str | re.Pattern, regex:
bool = False, unix: bool = False) ->
https://docs.python.org/3/library/constants.html#None**

   Bases: `Filter <#palgen.ingest.filter.Filter>`_

   :Parameters:
      *  **needles**
         (https://docs.python.org/3/library/stdtypes.html#str |
         ``Pattern``) –

      *  **regex**
         (https://docs.python.org/3/library/functions.html#bool) –

      *  **unix**
         (https://docs.python.org/3/library/functions.html#bool) –

   **ingest(files: Iterable[pathlib.Path]) ->
   https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path]**

      :Parameters:
         **files**
         (https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

      :Return type:
         https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path]

**class palgen.ingest.filter.Pattern(*patterns: str, unix: bool =
False) -> https://docs.python.org/3/library/constants.html#None**

   Bases: `Filter <#palgen.ingest.filter.Filter>`_

   :Parameters:
      *  **patterns**
         (https://docs.python.org/3/library/stdtypes.html#str) –

      *  **unix**
         (https://docs.python.org/3/library/functions.html#bool) –

**class palgen.ingest.filter.Stem(*needles: str | re.Pattern, regex:
bool = False, unix: bool = False) ->
https://docs.python.org/3/library/constants.html#None**

   Bases: `Filter <#palgen.ingest.filter.Filter>`_

   :Parameters:
      *  **needles**
         (https://docs.python.org/3/library/stdtypes.html#str |
         ``Pattern``) –

      *  **regex**
         (https://docs.python.org/3/library/functions.html#bool) –

      *  **unix**
         (https://docs.python.org/3/library/functions.html#bool) –

   **ingest(files: Iterable[pathlib.Path]) ->
   https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path]**

      :Parameters:
         **files**
         (https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

      :Return type:
         https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path]


palgen.ingest.json5 module
==========================


palgen.ingest.toml module
=========================

**class palgen.ingest.toml.Toml**

   Bases: `Ingest <#palgen.ingest.Ingest>`_

   **ingest(files: Iterable[pathlib.Path])**

      :Parameters:
         **files**
         (https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

   **parse(path: pathlib.Path)**

      :Parameters:
         **path**
         (https://docs.python.org/3/library/pathlib.html#pathlib.Path)
         –
