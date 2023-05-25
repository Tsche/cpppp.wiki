
palgen.util package
*******************

**class palgen.util.Pipeline(state=None)**

   Bases: https://docs.python.org/3/library/functions.html#object


Submodules
==========


palgen.util.ast_helper module
=============================

**class palgen.util.ast_helper.AST(tree: ast.Module)**

   Bases: https://docs.python.org/3/library/functions.html#object

   AST parsing utility Extracts:

      *  constants

      *  imports

      *  import aliases

      *  classes

   :Parameters:
      **tree** (``Module``) –

   **get_subclasses(base: type)**

      :Parameters:
         **base**
         (https://docs.python.org/3/library/functions.html#type) –

   **classmethod load(path: pathlib.Path | str, encoding='utf-8') ->
   `palgen.util.ast_helper.AST <#palgen.util.ast_helper.AST>`_**

      Parse AST from file

      :Parameters:
         *  **path** (``Path | str``) – Path to file

         *  **encoding** (``str, optional``) – Encoding to use.
            Defaults to ‘utf-8’.

      :Returns:
         parsed AST

      :Return type:
         `AST <#palgen.util.ast_helper.AST>`_

   **classmethod parse(text: str) -> `palgen.util.ast_helper.AST
   <#palgen.util.ast_helper.AST>`_**

      Parse AST from string

      :Parameters:
         **text**
         (https://docs.python.org/3/library/stdtypes.html#str) –
         String containing valid Python code.

      :Returns:
         parsed AST

      :Return type:
         `AST <#palgen.util.ast_helper.AST>`_

   **possible_names(base: type)**

      yields all possible symbols referring to the target type

      :Parameters:
         **base**
         (https://docs.python.org/3/library/functions.html#type) –

   **try_constant(target: ast.expr, value: ast.expr)**

      :Parameters:
         *  **target** (``expr``) –

         *  **value** (``expr``) –

   **visit(node: ast.AST) ->
   https://docs.python.org/3/library/constants.html#None**

      Generic node visitor

      :Parameters:
         **node** (https://docs.python.org/3/library/ast.html#ast.AST)
         –

      :Return type:
         https://docs.python.org/3/library/constants.html#None

   **visit_assign(node: ast.Assign)**

      Assign(expr* targets, expr value, string? type_comment)

      :Parameters:
         **node**
         (https://docs.python.org/3/library/ast.html#ast.Assign) –

   **visit_assign_annotated(node: ast.AnnAssign)**

      AnnAssign(expr target, expr annotation, expr? value, int simple)

      :Parameters:
         **node**
         (https://docs.python.org/3/library/ast.html#ast.AnnAssign) –

   **visit_class(node: ast.ClassDef)**

      ClassDef(identifier name,
         expr* bases, keyword* keywords, stmt* body, expr*
         decorator_list)

      :Parameters:
         **node**
         (https://docs.python.org/3/library/ast.html#ast.ClassDef) –

   **visit_import(node: ast.Import)**

      Import(alias* names)

      :Parameters:
         **node**
         (https://docs.python.org/3/library/ast.html#ast.Import) –

   **visit_import_from(node: ast.ImportFrom)**

      ImportFrom(identifier? module, alias* names, int? level)

      :Parameters:
         **node**
         (https://docs.python.org/3/library/ast.html#ast.ImportFrom) –

   **visit_module(node: ast.Module)**

      Module(stmt* body, type_ignore* type_ignores)

      :Parameters:
         **node** (``Module``) –

**class palgen.util.ast_helper.Class**

   Bases: https://docs.python.org/3/library/functions.html#object

   **_(node: ast.Name)**

      Name(identifier id, expr_context ctx)

      :Parameters:
         **node**
         (https://docs.python.org/3/library/ast.html#ast.Name) –

   **visit(node: ast.AST)**

      :Parameters:
         **node** (https://docs.python.org/3/library/ast.html#ast.AST)
         –

**class palgen.util.ast_helper.Import(name: str | None = None, module:
list[str] | None = None, alias: str | None = None)**

   Bases: https://docs.python.org/3/library/functions.html#object

   :Parameters:
      *  **name**
         (https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/stdtypes.html#str])
         –

      *  **module**
         (https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/stdtypes.html#str]])
         –

      *  **alias**
         (https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/stdtypes.html#str])
         –

   **full_name()**

   ``property name``

   ``property real_name``

**palgen.util.ast_helper.get_import_name(import_: type | module) ->
https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/stdtypes.html#str],
https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/stdtypes.html#str]]**

   :Parameters:
      **import_**
      (https://docs.python.org/3/library/functions.html#type |
      https://docs.python.org/3/library/types.html#types.ModuleType) –

   :Return type:
      https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/stdtypes.html#str],
      https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/stdtypes.html#str]]


palgen.util.cli module
======================

**class palgen.util.cli.DictParam**

   Bases: https://docs.python.org/3/library/abc.html#abc.ABC,
   ``ParamType``

   **convert(value, param, ctx)**

      Convert the value to the correct type. This is not called if the
      value is ``None`` (the missing value).

      This must accept string values from the command line, as well as
      values that are already the correct type. It may also convert
      other compatible types.

      The ``param`` and ``ctx`` arguments may be ``None`` in certain
      situations, such as when converting prompt input.

      If the value cannot be converted, call ``fail()`` with a
      descriptive message.

      :Parameters:
         *  **value** – The value to convert.

         *  **param** – The parameter that is using this type to
            convert its value. May be ``None``.

         *  **ctx** – The current context that arrived at this value.
            May be ``None``.

   ``key_t: https://docs.python.org/3/library/functions.html#type``

   ``name: str = 'dict'``

      the descriptive name of this type

   ``value_t: https://docs.python.org/3/library/functions.html#type``

**class palgen.util.cli.ListParam**

   Bases: https://docs.python.org/3/library/abc.html#abc.ABC,
   ``ParamType``

   **convert(value, *_)**

      Convert the value to the correct type. This is not called if the
      value is ``None`` (the missing value).

      This must accept string values from the command line, as well as
      values that are already the correct type. It may also convert
      other compatible types.

      The ``param`` and ``ctx`` arguments may be ``None`` in certain
      situations, such as when converting prompt input.

      If the value cannot be converted, call ``fail()`` with a
      descriptive message.

      :Parameters:
         *  **value** – The value to convert.

         *  **param** – The parameter that is using this type to
            convert its value. May be ``None``.

         *  **ctx** – The current context that arrived at this value.
            May be ``None``.

   ``inner_t: https://docs.python.org/3/library/functions.html#type``

   ``name: str = 'list'``

      the descriptive name of this type

**palgen.util.cli.extract_help(hint) ->
https://docs.python.org/3/library/stdtypes.html#str**

   :Return type:
      https://docs.python.org/3/library/stdtypes.html#str

**palgen.util.cli.pydantic_to_click(cls: type)**

   :Parameters:
      **cls** (https://docs.python.org/3/library/functions.html#type)
      –


palgen.util.filesystem module
=============================

**class palgen.util.filesystem.Sources(state=None)**

   Bases: `Pipeline <#palgen.util.pipeline.Pipeline>`_

**palgen.util.filesystem.gitignore(path: pathlib.Path)**

   :Parameters:
      **path**
      (https://docs.python.org/3/library/pathlib.html#pathlib.Path) –

**palgen.util.filesystem.walk(path: pathlib.Path, ignores:
pathspec.pathspec.PathSpec, jobs: int | None = None) ->
https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path]**

   :Parameters:
      *  **path**
         (https://docs.python.org/3/library/pathlib.html#pathlib.Path)
         –

      *  **ignores** (``PathSpec``) –

      *  **jobs**
         (https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/functions.html#int])
         –

   :Return type:
      https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path]


palgen.util.log module
======================

Palgen logging helpers

**class palgen.util.log.LogFormatter**

   Bases:
   https://docs.python.org/3/library/logging.html#logging.Formatter

   Custom log formatter

   ``colors = {10: '\x1b[36m', 20: ...  50: '\x1b[1m\x1b[31m'}``

   **format(record: logging.LogRecord) ->
   https://docs.python.org/3/library/stdtypes.html#str**

      Format the specified record as text.

      The record’s attribute dictionary is used as the operand to a
      string formatting operation which yields the returned string.
      Before formatting the dictionary, a couple of preparatory steps
      are carried out. The message attribute of the record is computed
      using LogRecord.getMessage(). If the formatting string uses the
      time (as determined by a call to usesTime(), formatTime() is
      called to format the event time. If there is exception
      information, it is formatted using formatException() and
      appended to the message.

      :Parameters:
         **record**
         (https://docs.python.org/3/library/logging.html#logging.LogRecord)
         –

      :Return type:
         https://docs.python.org/3/library/stdtypes.html#str

   **static get_format(color: str) ->
   https://docs.python.org/3/library/stdtypes.html#str**

      Returns a format string with the appropriate color.

      :Parameters:
         **color**
         (https://docs.python.org/3/library/stdtypes.html#str) – ANSI
         escape code

      :Returns:
         fmt string

      :Return type:
         https://docs.python.org/3/library/stdtypes.html#str

   ``time_fmt = '%Y-%m-%d %H:%M:%S'``

**palgen.util.log.set_min_level(level: int)**

   Disables output of messages below the given level

   :Parameters:
      **level** (https://docs.python.org/3/library/functions.html#int)
      – log level #TODO copy description from palliate

**palgen.util.log.setup_logger() ->
https://docs.python.org/3/library/constants.html#None**

   Enables this custom logger globally.

   :Return type:
      https://docs.python.org/3/library/constants.html#None


palgen.util.pipeline module
===========================

**class palgen.util.pipeline.Pipeline(state=None)**

   Bases: https://docs.python.org/3/library/functions.html#object

**class palgen.util.pipeline.PipelineMeta**

   Bases: https://docs.python.org/3/library/functions.html#type


palgen.util.schema module
=========================

**palgen.util.schema.check_schema_attribute(cls: type, name: str)**

   :Parameters:
      *  **cls**
         (https://docs.python.org/3/library/functions.html#type) –

      *  **name**
         (https://docs.python.org/3/library/stdtypes.html#str) –

**palgen.util.schema.print_validationerror(exception:
pydantic.error_wrappers.ValidationError)**

   :Parameters:
      **exception** (``ValidationError``) –


palgen.util.template module
===========================

**class palgen.util.template.Foo**

   Bases: https://docs.python.org/3/library/functions.html#object

   **bar()**

   ``environment = 'FOo'``

**class palgen.util.template.Template(filename: pathlib.Path | str,
**kwargs) ->
https://docs.python.org/3/library/typing.html#typing.Any**

   Bases: https://docs.python.org/3/library/functions.html#object

   :Parameters:
      **filename**
      (https://docs.python.org/3/library/pathlib.html#pathlib.Path |
      https://docs.python.org/3/library/stdtypes.html#str) –


palgen.util.transformations module
==================================

**palgen.util.transformations.compress(data, namespace=None,
separator='.')**
