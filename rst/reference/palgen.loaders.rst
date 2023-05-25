
palgen.loaders package
**********************

**class palgen.loaders.Loader**

   Bases: https://docs.python.org/3/library/functions.html#object

   **abstract static ingest(sources: list[pathlib.Path])**

      :Parameters:
         **sources**
         (https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

   **abstract static load(path: pathlib.Path)**

      :Parameters:
         **path**
         (https://docs.python.org/3/library/pathlib.html#pathlib.Path)
         –

**palgen.loaders.get_loader(name: str) ->
https://docs.python.org/3/library/typing.html#typing.Type[`palgen.loaders.Loader
<#palgen.loaders.Loader>`_]**

   :Parameters:
      **name** (https://docs.python.org/3/library/stdtypes.html#str) –

   :Return type:
      https://docs.python.org/3/library/typing.html#typing.Type[`Loader
      <#palgen.loaders.Loader>`_]


Submodules
==========


palgen.loaders.command module
=============================

**class palgen.loaders.command.CommandLoader(name: str | None = None,
commands: Dict[str, click.core.Command] | Sequence[click.core.Command]
| None = None, **attrs: Any) ->
https://docs.python.org/3/library/constants.html#None**

   Bases: ``Group``

   :Parameters:
      *  **name**
         (https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/stdtypes.html#str])
         –

      *  **commands**
         (https://docs.python.org/3/library/typing.html#typing.Union[https://docs.python.org/3/library/typing.html#typing.Dict[https://docs.python.org/3/library/stdtypes.html#str,
         ``Command``],
         https://docs.python.org/3/library/typing.html#typing.Sequence[``Command``],
         https://docs.python.org/3/library/constants.html#None]) –

      *  **attrs**
         (https://docs.python.org/3/library/typing.html#typing.Any) –

   **get_command(ctx: click.core.Context, cmd_name: str)**

      Given a context and a command name, this returns a ``Command``
      object if it exists or returns *None*.

      :Parameters:
         *  **ctx** (``Context``) –

         *  **cmd_name**
            (https://docs.python.org/3/library/stdtypes.html#str) –

   **list_commands(ctx: click.core.Context) ->
   https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/stdtypes.html#str]**

      Returns a list of subcommand names in the order they should
      appear.

      :Parameters:
         **ctx** (``Context``) –

      :Return type:
         https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/stdtypes.html#str]

**palgen.loaders.command.init_context(ctx, config: str | pathlib.Path
= PosixPath('/home/che/src/palliate-workspace/palgen'))**

   :Parameters:
      **config** (https://docs.python.org/3/library/stdtypes.html#str
      | https://docs.python.org/3/library/pathlib.html#pathlib.Path) –


palgen.loaders.manifest module
==============================

**class palgen.loaders.manifest.Manifest**

   Bases: `Loader <#palgen.loaders.Loader>`_

   **static generate(modules: Modules, basepath: pathlib.Path | None =
   None)**

      :Parameters:
         *  **modules** (`Modules
            <palgen.rst#palgen.modules.Modules>`_) –

         *  **basepath**
            (https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
            –

   **static ingest(sources: list[pathlib.Path])**

      :Parameters:
         **sources**
         (https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

   **static load(path: pathlib.Path)**

      :Parameters:
         **path**
         (https://docs.python.org/3/library/pathlib.html#pathlib.Path)
         –

**class palgen.loaders.manifest.ManifestSchema(**data: Any) ->
https://docs.python.org/3/library/constants.html#None**

   Bases: ``BaseModel``

   :Parameters:
      **data**
      (https://docs.python.org/3/library/typing.html#typing.Any) –

   **items()**


palgen.loaders.python module
============================

**class palgen.loaders.python.Python**

   Bases: `Loader <#palgen.loaders.Loader>`_

   **static ingest(sources: list[pathlib.Path], project:
   palgen.schemas.project.ProjectSettings | None = None)**

      :Parameters:
         *  **sources**
            (https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
            –

         *  **project**
            (https://docs.python.org/3/library/typing.html#typing.Optional[`ProjectSettings
            <palgen.schemas.rst#palgen.schemas.project.ProjectSettings>`_])
            –

   **static load(path: pathlib.Path, project:
   palgen.schemas.project.ProjectSettings | None = None, import_name:
   str | None = None)**

      :Parameters:
         *  **path**
            (https://docs.python.org/3/library/pathlib.html#pathlib.Path)
            –

         *  **project**
            (https://docs.python.org/3/library/typing.html#typing.Optional[`ProjectSettings
            <palgen.schemas.rst#palgen.schemas.project.ProjectSettings>`_])
            –

         *  **import_name**
            (https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/stdtypes.html#str])
            –

   **static parse_init(path: pathlib.Path, module_name: list[str])**

      :Parameters:
         *  **path**
            (https://docs.python.org/3/library/pathlib.html#pathlib.Path)
            –

         *  **module_name**
            (https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/stdtypes.html#str])
            –
