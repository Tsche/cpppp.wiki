
palgen package
**************

**class palgen.Palgen(config_file: str | pathlib.Path)**

   Bases: https://docs.python.org/3/library/functions.html#object

   :Parameters:
      **config_file**
      (https://docs.python.org/3/library/stdtypes.html#str |
      https://docs.python.org/3/library/pathlib.html#pathlib.Path) –

   ``property files:
   https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/pathlib.html#pathlib.Path]``

      List of all files considered as module imports. This is
         pre-filtered to exclude everything ignored through .gitignore
         files.

         First access to this can be slow, since it has to walk the
         entire source tree once. After that it’ll be in cache.

      :Returns:
         list[Path]

   **generate_manifest(basepath: pathlib.Path | None = None)**

      :Parameters:
         **basepath**
         (https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

   ``property modules: `Modules <#palgen.modules.Modules>`_``

   **run()**


Subpackages
===========

*  `palgen.commands package <palgen.commands.rst>`_
   *  `Submodules <palgen.commands.rst#submodules>`_
   *  `palgen.commands.info module
      <palgen.commands.rst#module-palgen.commands.info>`_
   *  `palgen.commands.manifest module
      <palgen.commands.rst#module-palgen.commands.manifest>`_
*  `palgen.ingest package <palgen.ingest.rst>`_
   *  `Ingest <palgen.ingest.rst#palgen.ingest.Ingest>`_
      *  `Ingest.ingest()
         <palgen.ingest.rst#palgen.ingest.Ingest.ingest>`_
   *  `Nothing <palgen.ingest.rst#palgen.ingest.Nothing>`_
      *  `Nothing.ingest()
         <palgen.ingest.rst#palgen.ingest.Nothing.ingest>`_
   *  `Submodules <palgen.ingest.rst#submodules>`_
   *  `palgen.ingest.file module
      <palgen.ingest.rst#module-palgen.ingest.file>`_
      *  `Empty <palgen.ingest.rst#palgen.ingest.file.Empty>`_
         *  `Empty.ingest()
            <palgen.ingest.rst#palgen.ingest.file.Empty.ingest>`_
      *  `Raw <palgen.ingest.rst#palgen.ingest.file.Raw>`_
         *  `Raw.ingest()
            <palgen.ingest.rst#palgen.ingest.file.Raw.ingest>`_
   *  `palgen.ingest.filter module
      <palgen.ingest.rst#module-palgen.ingest.filter>`_
      *  `Extension
         <palgen.ingest.rst#palgen.ingest.filter.Extension>`_
         *  `Extension.ingest()
            <palgen.ingest.rst#palgen.ingest.filter.Extension.ingest>`_
      *  `Filter <palgen.ingest.rst#palgen.ingest.filter.Filter>`_
         *  `Filter.ingest()
            <palgen.ingest.rst#palgen.ingest.filter.Filter.ingest>`_
         *  `Filter.match_files()
            <palgen.ingest.rst#palgen.ingest.filter.Filter.match_files>`_
         *  `Filter.match_str()
            <palgen.ingest.rst#palgen.ingest.filter.Filter.match_str>`_
      *  `Name <palgen.ingest.rst#palgen.ingest.filter.Name>`_
         *  `Name.ingest()
            <palgen.ingest.rst#palgen.ingest.filter.Name.ingest>`_
      *  `Pattern <palgen.ingest.rst#palgen.ingest.filter.Pattern>`_
      *  `Stem <palgen.ingest.rst#palgen.ingest.filter.Stem>`_
         *  `Stem.ingest()
            <palgen.ingest.rst#palgen.ingest.filter.Stem.ingest>`_
   *  `palgen.ingest.json5 module
      <palgen.ingest.rst#module-palgen.ingest.json5>`_
   *  `palgen.ingest.toml module
      <palgen.ingest.rst#module-palgen.ingest.toml>`_
      *  `Toml <palgen.ingest.rst#palgen.ingest.toml.Toml>`_
         *  `Toml.ingest()
            <palgen.ingest.rst#palgen.ingest.toml.Toml.ingest>`_
         *  `Toml.parse()
            <palgen.ingest.rst#palgen.ingest.toml.Toml.parse>`_
*  `palgen.integrations package <palgen.integrations.rst>`_
   *  `Subpackages <palgen.integrations.rst#subpackages>`_
      *  `palgen.integrations.cmake package
         <palgen.integrations.cmake.rst>`_
         *  `Submodules <palgen.integrations.cmake.rst#submodules>`_
         *  `palgen.integrations.cmake.cli module
            <palgen.integrations.cmake.rst#module-palgen.integrations.cmake.cli>`_
      *  `palgen.integrations.conan package
         <palgen.integrations.conan.rst>`_
         *  `dependency_manifest()
            <palgen.integrations.conan.rst#palgen.integrations.conan.dependency_manifest>`_
         *  `Submodules <palgen.integrations.conan.rst#submodules>`_
         *  `palgen.integrations.conan.cli module
            <palgen.integrations.conan.rst#module-palgen.integrations.conan.cli>`_
      *  `palgen.integrations.jinja2 package
         <palgen.integrations.jinja2.rst>`_
         *  `Template
            <palgen.integrations.jinja2.rst#palgen.integrations.jinja2.Template>`_
         *  `Submodules <palgen.integrations.jinja2.rst#submodules>`_
         *  `palgen.integrations.jinja2.template module
            <palgen.integrations.jinja2.rst#module-palgen.integrations.jinja2.template>`_
*  `palgen.loaders package <palgen.loaders.rst>`_
   *  `Loader <palgen.loaders.rst#palgen.loaders.Loader>`_
      *  `Loader.ingest()
         <palgen.loaders.rst#palgen.loaders.Loader.ingest>`_
      *  `Loader.load()
         <palgen.loaders.rst#palgen.loaders.Loader.load>`_
   *  `get_loader() <palgen.loaders.rst#palgen.loaders.get_loader>`_
   *  `Submodules <palgen.loaders.rst#submodules>`_
   *  `palgen.loaders.command module
      <palgen.loaders.rst#module-palgen.loaders.command>`_
      *  `CommandLoader
         <palgen.loaders.rst#palgen.loaders.command.CommandLoader>`_
         *  `CommandLoader.get_command()
            <palgen.loaders.rst#palgen.loaders.command.CommandLoader.get_command>`_
         *  `CommandLoader.list_commands()
            <palgen.loaders.rst#palgen.loaders.command.CommandLoader.list_commands>`_
      *  `init_context()
         <palgen.loaders.rst#palgen.loaders.command.init_context>`_
   *  `palgen.loaders.manifest module
      <palgen.loaders.rst#module-palgen.loaders.manifest>`_
      *  `Manifest
         <palgen.loaders.rst#palgen.loaders.manifest.Manifest>`_
         *  `Manifest.generate()
            <palgen.loaders.rst#palgen.loaders.manifest.Manifest.generate>`_
         *  `Manifest.ingest()
            <palgen.loaders.rst#palgen.loaders.manifest.Manifest.ingest>`_
         *  `Manifest.load()
            <palgen.loaders.rst#palgen.loaders.manifest.Manifest.load>`_
      *  `ManifestSchema
         <palgen.loaders.rst#palgen.loaders.manifest.ManifestSchema>`_
         *  `ManifestSchema.items()
            <palgen.loaders.rst#palgen.loaders.manifest.ManifestSchema.items>`_
   *  `palgen.loaders.python module
      <palgen.loaders.rst#module-palgen.loaders.python>`_
      *  `Python <palgen.loaders.rst#palgen.loaders.python.Python>`_
         *  `Python.ingest()
            <palgen.loaders.rst#palgen.loaders.python.Python.ingest>`_
         *  `Python.load()
            <palgen.loaders.rst#palgen.loaders.python.Python.load>`_
         *  `Python.parse_init()
            <palgen.loaders.rst#palgen.loaders.python.Python.parse_init>`_
*  `palgen.schemas package <palgen.schemas.rst>`_
   *  `Submodules <palgen.schemas.rst#submodules>`_
   *  `palgen.schemas.palgen module
      <palgen.schemas.rst#module-palgen.schemas.palgen>`_
      *  `ModuleSettings
         <palgen.schemas.rst#palgen.schemas.palgen.ModuleSettings>`_
         *  `ModuleSettings.dependencies
            <palgen.schemas.rst#palgen.schemas.palgen.ModuleSettings.dependencies>`_
         *  `ModuleSettings.extra_folders
            <palgen.schemas.rst#palgen.schemas.palgen.ModuleSettings.extra_folders>`_
         *  `ModuleSettings.inherit
            <palgen.schemas.rst#palgen.schemas.palgen.ModuleSettings.inherit>`_
         *  `ModuleSettings.manifest
            <palgen.schemas.rst#palgen.schemas.palgen.ModuleSettings.manifest>`_
         *  `ModuleSettings.python
            <palgen.schemas.rst#palgen.schemas.palgen.ModuleSettings.python>`_
      *  `PalgenSettings
         <palgen.schemas.rst#palgen.schemas.palgen.PalgenSettings>`_
         *  `PalgenSettings.folders
            <palgen.schemas.rst#palgen.schemas.palgen.PalgenSettings.folders>`_
         *  `PalgenSettings.modules
            <palgen.schemas.rst#palgen.schemas.palgen.PalgenSettings.modules>`_
         *  `PalgenSettings.output
            <palgen.schemas.rst#palgen.schemas.palgen.PalgenSettings.output>`_
   *  `palgen.schemas.project module
      <palgen.schemas.rst#module-palgen.schemas.project>`_
      *  `ProjectSettings
         <palgen.schemas.rst#palgen.schemas.project.ProjectSettings>`_
         *  `ProjectSettings.description
            <palgen.schemas.rst#palgen.schemas.project.ProjectSettings.description>`_
         *  `ProjectSettings.folders
            <palgen.schemas.rst#palgen.schemas.project.ProjectSettings.folders>`_
         *  `ProjectSettings.name
            <palgen.schemas.rst#palgen.schemas.project.ProjectSettings.name>`_
         *  `ProjectSettings.output
            <palgen.schemas.rst#palgen.schemas.project.ProjectSettings.output>`_
         *  `ProjectSettings.version
            <palgen.schemas.rst#palgen.schemas.project.ProjectSettings.version>`_
   *  `palgen.schemas.root module
      <palgen.schemas.rst#module-palgen.schemas.root>`_
      *  `RootSettings
         <palgen.schemas.rst#palgen.schemas.root.RootSettings>`_
         *  `RootSettings.get()
            <palgen.schemas.rst#palgen.schemas.root.RootSettings.get>`_
         *  `RootSettings.items()
            <palgen.schemas.rst#palgen.schemas.root.RootSettings.items>`_
         *  `RootSettings.keys()
            <palgen.schemas.rst#palgen.schemas.root.RootSettings.keys>`_
         *  `RootSettings.validate()
            <palgen.schemas.rst#palgen.schemas.root.RootSettings.validate>`_
*  `palgen.util package <palgen.util.rst>`_
   *  `Pipeline <palgen.util.rst#palgen.util.Pipeline>`_
   *  `Submodules <palgen.util.rst#submodules>`_
   *  `palgen.util.ast_helper module
      <palgen.util.rst#module-palgen.util.ast_helper>`_
      *  `AST <palgen.util.rst#palgen.util.ast_helper.AST>`_
         *  `AST.get_subclasses()
            <palgen.util.rst#palgen.util.ast_helper.AST.get_subclasses>`_
         *  `AST.load()
            <palgen.util.rst#palgen.util.ast_helper.AST.load>`_
         *  `AST.parse()
            <palgen.util.rst#palgen.util.ast_helper.AST.parse>`_
         *  `AST.possible_names()
            <palgen.util.rst#palgen.util.ast_helper.AST.possible_names>`_
         *  `AST.try_constant()
            <palgen.util.rst#palgen.util.ast_helper.AST.try_constant>`_
         *  `AST.visit()
            <palgen.util.rst#palgen.util.ast_helper.AST.visit>`_
         *  `AST.visit_assign()
            <palgen.util.rst#palgen.util.ast_helper.AST.visit_assign>`_
         *  `AST.visit_assign_annotated()
            <palgen.util.rst#palgen.util.ast_helper.AST.visit_assign_annotated>`_
         *  `AST.visit_class()
            <palgen.util.rst#palgen.util.ast_helper.AST.visit_class>`_
         *  `AST.visit_import()
            <palgen.util.rst#palgen.util.ast_helper.AST.visit_import>`_
         *  `AST.visit_import_from()
            <palgen.util.rst#palgen.util.ast_helper.AST.visit_import_from>`_
         *  `AST.visit_module()
            <palgen.util.rst#palgen.util.ast_helper.AST.visit_module>`_
      *  `Class <palgen.util.rst#palgen.util.ast_helper.Class>`_
         *  `Class._()
            <palgen.util.rst#palgen.util.ast_helper.Class.\_>`_
         *  `Class.visit()
            <palgen.util.rst#palgen.util.ast_helper.Class.visit>`_
      *  `Import <palgen.util.rst#palgen.util.ast_helper.Import>`_
         *  `Import.full_name()
            <palgen.util.rst#palgen.util.ast_helper.Import.full_name>`_
         *  `Import.name
            <palgen.util.rst#palgen.util.ast_helper.Import.name>`_
         *  `Import.real_name
            <palgen.util.rst#palgen.util.ast_helper.Import.real_name>`_
      *  `get_import_name()
         <palgen.util.rst#palgen.util.ast_helper.get_import_name>`_
   *  `palgen.util.cli module
      <palgen.util.rst#module-palgen.util.cli>`_
      *  `DictParam <palgen.util.rst#palgen.util.cli.DictParam>`_
         *  `DictParam.convert()
            <palgen.util.rst#palgen.util.cli.DictParam.convert>`_
         *  `DictParam.key_t
            <palgen.util.rst#palgen.util.cli.DictParam.key_t>`_
         *  `DictParam.name
            <palgen.util.rst#palgen.util.cli.DictParam.name>`_
         *  `DictParam.value_t
            <palgen.util.rst#palgen.util.cli.DictParam.value_t>`_
      *  `ListParam <palgen.util.rst#palgen.util.cli.ListParam>`_
         *  `ListParam.convert()
            <palgen.util.rst#palgen.util.cli.ListParam.convert>`_
         *  `ListParam.inner_t
            <palgen.util.rst#palgen.util.cli.ListParam.inner_t>`_
         *  `ListParam.name
            <palgen.util.rst#palgen.util.cli.ListParam.name>`_
      *  `extract_help()
         <palgen.util.rst#palgen.util.cli.extract_help>`_
      *  `pydantic_to_click()
         <palgen.util.rst#palgen.util.cli.pydantic_to_click>`_
   *  `palgen.util.filesystem module
      <palgen.util.rst#module-palgen.util.filesystem>`_
      *  `Sources <palgen.util.rst#palgen.util.filesystem.Sources>`_
      *  `gitignore()
         <palgen.util.rst#palgen.util.filesystem.gitignore>`_
      *  `walk() <palgen.util.rst#palgen.util.filesystem.walk>`_
   *  `palgen.util.log module
      <palgen.util.rst#module-palgen.util.log>`_
      *  `LogFormatter
         <palgen.util.rst#palgen.util.log.LogFormatter>`_
         *  `LogFormatter.colors
            <palgen.util.rst#palgen.util.log.LogFormatter.colors>`_
         *  `LogFormatter.format()
            <palgen.util.rst#palgen.util.log.LogFormatter.format>`_
         *  `LogFormatter.get_format()
            <palgen.util.rst#palgen.util.log.LogFormatter.get_format>`_
         *  `LogFormatter.time_fmt
            <palgen.util.rst#palgen.util.log.LogFormatter.time_fmt>`_
      *  `set_min_level()
         <palgen.util.rst#palgen.util.log.set_min_level>`_
      *  `setup_logger()
         <palgen.util.rst#palgen.util.log.setup_logger>`_
   *  `palgen.util.pipeline module
      <palgen.util.rst#module-palgen.util.pipeline>`_
      *  `Pipeline <palgen.util.rst#palgen.util.pipeline.Pipeline>`_
      *  `PipelineMeta
         <palgen.util.rst#palgen.util.pipeline.PipelineMeta>`_
   *  `palgen.util.schema module
      <palgen.util.rst#module-palgen.util.schema>`_
      *  `check_schema_attribute()
         <palgen.util.rst#palgen.util.schema.check_schema_attribute>`_
      *  `print_validationerror()
         <palgen.util.rst#palgen.util.schema.print_validationerror>`_
   *  `palgen.util.template module
      <palgen.util.rst#module-palgen.util.template>`_
      *  `Foo <palgen.util.rst#palgen.util.template.Foo>`_
         *  `Foo.bar()
            <palgen.util.rst#palgen.util.template.Foo.bar>`_
         *  `Foo.environment
            <palgen.util.rst#palgen.util.template.Foo.environment>`_
      *  `Template <palgen.util.rst#palgen.util.template.Template>`_
   *  `palgen.util.transformations module
      <palgen.util.rst#module-palgen.util.transformations>`_
      *  `compress()
         <palgen.util.rst#palgen.util.transformations.compress>`_

Submodules
==========


palgen.cli module
=================


palgen.module module
====================

**class palgen.module.Module(root_path: pathlib.Path, out_path:
pathlib.Path, settings: dict | None = None)**

   Bases: https://docs.python.org/3/library/functions.html#object

   :Parameters:
      *  **root_path**
         (https://docs.python.org/3/library/pathlib.html#pathlib.Path)
         –

      *  **out_path**
         (https://docs.python.org/3/library/pathlib.html#pathlib.Path)
         –

      *  **settings**
         (https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/stdtypes.html#dict])
         –

   ``Schema``

      alias of ``BaseModel``

   ``Settings``

      alias of ``BaseModel``

   ``environment: ``Environment````

   **get_template(name: str, **kwargs)**

      :Parameters:
         **name**
         (https://docs.python.org/3/library/stdtypes.html#str) –

   ``ingest: `Pipeline
   <palgen.util.rst#palgen.util.pipeline.Pipeline>`_``

   ``module: https://docs.python.org/3/library/stdtypes.html#str``

   ``name: https://docs.python.org/3/library/stdtypes.html#str``

   ``path:
   https://docs.python.org/3/library/pathlib.html#pathlib.Path``

   ``pipeline: `Pipeline
   <palgen.util.rst#palgen.util.pipeline.Pipeline>`_``

   ``private: https://docs.python.org/3/library/functions.html#bool``

   **render(data: Iterable[tuple[pathlib.Path, pydantic.main.BaseModel
   | Any]]) ->
   https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
   https://docs.python.org/3/library/stdtypes.html#str]]**

      Render the prepared data.

      :Parameters:
         **data** (``Iterable[tuple[str, Meta, BaseModel]]``) –
         Generator producing full name, meta information and verifies
         data against our schema

      :Yields:
         ``Iterable[tuple[Path, str]]`` – Yields relative output path
         and content for generated files

      :Return type:
         https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
         https://docs.python.org/3/library/stdtypes.html#str]]

   **run(files: list[pathlib.Path]) ->
   https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/pathlib.html#pathlib.Path]**

      Runs the module’s pipeline

      :Parameters:
         **files** (``list[Path]``) – possibly pre-filtered list of
         paths to consider for ingest.

      :Returns:
         List of paths to generated files

      :Return type:
         https://docs.python.org/3/library/stdtypes.html#list[Path]

   **transform(data: Iterable[tuple[pathlib.Path, Any]]) ->
   https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
   https://docs.python.org/3/library/typing.html#typing.Any]]**

      :Parameters:
         **data**
         (https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
         https://docs.python.org/3/library/typing.html#typing.Any]]) –

      :Return type:
         https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
         https://docs.python.org/3/library/typing.html#typing.Any]]

   **validate(data: Iterable[tuple[pathlib.Path, Any]]) ->
   https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
   pydantic.main.BaseModel |
   https://docs.python.org/3/library/typing.html#typing.Any]]**

      :Parameters:
         **data**
         (https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
         https://docs.python.org/3/library/typing.html#typing.Any]]) –

      :Return type:
         https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/stdtypes.html#tuple[https://docs.python.org/3/library/pathlib.html#pathlib.Path,
         ``BaseModel`` |
         https://docs.python.org/3/library/typing.html#typing.Any]]

   **write(output: Iterable[tuple[pathlib.Path, str]]) ->
   https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path]**

      Write the rendered files back to disk.

      :Parameters:
         *  **out_path** (``Path``) – Root output path

         *  **output** (``Iterable[tuple[Path, str]]``) – Generator
            producing file content

      :Yields:
         ``Iterable[Path]`` – Paths of generated files

      :Return type:
         https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path]

**class palgen.module.Sources(state=None)**

   Bases: `Pipeline <palgen.util.rst#palgen.util.pipeline.Pipeline>`_


palgen.modules module
=====================

**class palgen.modules.Modules(project:
palgen.schemas.project.ProjectSettings, settings:
palgen.schemas.palgen.ModuleSettings, files: Iterable[pathlib.Path])
-> https://docs.python.org/3/library/constants.html#None**

   Bases: https://docs.python.org/3/library/functions.html#object

   :Parameters:
      *  **project** (`ProjectSettings
         <palgen.schemas.rst#palgen.schemas.project.ProjectSettings>`_)
         –

      *  **settings** (`ModuleSettings
         <palgen.schemas.rst#palgen.schemas.palgen.ModuleSettings>`_)
         –

      *  **files**
         (https://docs.python.org/3/library/typing.html#typing.Iterable[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

   ``property exportables``

   ``property runnables``


palgen.palgen module
====================

**class palgen.palgen.Palgen(config_file: str | pathlib.Path)**

   Bases: https://docs.python.org/3/library/functions.html#object

   :Parameters:
      **config_file**
      (https://docs.python.org/3/library/stdtypes.html#str |
      https://docs.python.org/3/library/pathlib.html#pathlib.Path) –

   ``property files:
   https://docs.python.org/3/library/stdtypes.html#list[https://docs.python.org/3/library/pathlib.html#pathlib.Path]``

      List of all files considered as module imports. This is
         pre-filtered to exclude everything ignored through .gitignore
         files.

         First access to this can be slow, since it has to walk the
         entire source tree once. After that it’ll be in cache.

      :Returns:
         list[Path]

   **generate_manifest(basepath: pathlib.Path | None = None)**

      :Parameters:
         **basepath**
         (https://docs.python.org/3/library/typing.html#typing.Optional[https://docs.python.org/3/library/pathlib.html#pathlib.Path])
         –

   ``property modules: `Modules <#palgen.modules.Modules>`_``

   **run()**
