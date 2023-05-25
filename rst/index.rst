
Welcome to palgen’s documentation!
**********************************

*  `Index <genindex.rst>`_

*  `Module Index <py-modindex.rst>`_

*  `Search Page <search.rst>`_


Modules
*******

*  `Installation <installation.rst>`_
*  `Usage <usage/index.rst>`_
   *  `Quickstart <usage/quickstart.rst>`_
*  `palgen package <reference/palgen.rst>`_
   *  `Palgen <reference/palgen.rst#palgen.Palgen>`_
      *  `Palgen.files <reference/palgen.rst#palgen.Palgen.files>`_
      *  `Palgen.generate_manifest()
         <reference/palgen.rst#palgen.Palgen.generate_manifest>`_
      *  `Palgen.modules
         <reference/palgen.rst#palgen.Palgen.modules>`_
      *  `Palgen.run() <reference/palgen.rst#palgen.Palgen.run>`_
   *  `Subpackages <reference/palgen.rst#subpackages>`_
      *  `palgen.commands package <reference/palgen.commands.rst>`_
         *  `Submodules <reference/palgen.commands.rst#submodules>`_
         *  `palgen.commands.info module
            <reference/palgen.commands.rst#module-palgen.commands.info>`_
         *  `palgen.commands.manifest module
            <reference/palgen.commands.rst#module-palgen.commands.manifest>`_
      *  `palgen.ingest package <reference/palgen.ingest.rst>`_
         *  `Ingest
            <reference/palgen.ingest.rst#palgen.ingest.Ingest>`_
            *  `Ingest.ingest()
               <reference/palgen.ingest.rst#palgen.ingest.Ingest.ingest>`_
         *  `Nothing
            <reference/palgen.ingest.rst#palgen.ingest.Nothing>`_
            *  `Nothing.ingest()
               <reference/palgen.ingest.rst#palgen.ingest.Nothing.ingest>`_
         *  `Submodules <reference/palgen.ingest.rst#submodules>`_
         *  `palgen.ingest.file module
            <reference/palgen.ingest.rst#module-palgen.ingest.file>`_
            *  `Empty
               <reference/palgen.ingest.rst#palgen.ingest.file.Empty>`_
               *  `Empty.ingest()
                  <reference/palgen.ingest.rst#palgen.ingest.file.Empty.ingest>`_
            *  `Raw
               <reference/palgen.ingest.rst#palgen.ingest.file.Raw>`_
               *  `Raw.ingest()
                  <reference/palgen.ingest.rst#palgen.ingest.file.Raw.ingest>`_
         *  `palgen.ingest.filter module
            <reference/palgen.ingest.rst#module-palgen.ingest.filter>`_
            *  `Extension
               <reference/palgen.ingest.rst#palgen.ingest.filter.Extension>`_
               *  `Extension.ingest()
                  <reference/palgen.ingest.rst#palgen.ingest.filter.Extension.ingest>`_
            *  `Filter
               <reference/palgen.ingest.rst#palgen.ingest.filter.Filter>`_
               *  `Filter.ingest()
                  <reference/palgen.ingest.rst#palgen.ingest.filter.Filter.ingest>`_
               *  `Filter.match_files()
                  <reference/palgen.ingest.rst#palgen.ingest.filter.Filter.match_files>`_
               *  `Filter.match_str()
                  <reference/palgen.ingest.rst#palgen.ingest.filter.Filter.match_str>`_
            *  `Name
               <reference/palgen.ingest.rst#palgen.ingest.filter.Name>`_
               *  `Name.ingest()
                  <reference/palgen.ingest.rst#palgen.ingest.filter.Name.ingest>`_
            *  `Pattern
               <reference/palgen.ingest.rst#palgen.ingest.filter.Pattern>`_
            *  `Stem
               <reference/palgen.ingest.rst#palgen.ingest.filter.Stem>`_
               *  `Stem.ingest()
                  <reference/palgen.ingest.rst#palgen.ingest.filter.Stem.ingest>`_
         *  `palgen.ingest.json5 module
            <reference/palgen.ingest.rst#module-palgen.ingest.json5>`_
         *  `palgen.ingest.toml module
            <reference/palgen.ingest.rst#module-palgen.ingest.toml>`_
            *  `Toml
               <reference/palgen.ingest.rst#palgen.ingest.toml.Toml>`_
               *  `Toml.ingest()
                  <reference/palgen.ingest.rst#palgen.ingest.toml.Toml.ingest>`_
               *  `Toml.parse()
                  <reference/palgen.ingest.rst#palgen.ingest.toml.Toml.parse>`_
      *  `palgen.integrations package
         <reference/palgen.integrations.rst>`_
         *  `Subpackages
            <reference/palgen.integrations.rst#subpackages>`_
            *  `palgen.integrations.cmake package
               <reference/palgen.integrations.cmake.rst>`_
               *  `Submodules
                  <reference/palgen.integrations.cmake.rst#submodules>`_
               *  `palgen.integrations.cmake.cli module
                  <reference/palgen.integrations.cmake.rst#module-palgen.integrations.cmake.cli>`_
            *  `palgen.integrations.conan package
               <reference/palgen.integrations.conan.rst>`_
               *  `dependency_manifest()
                  <reference/palgen.integrations.conan.rst#palgen.integrations.conan.dependency_manifest>`_
               *  `Submodules
                  <reference/palgen.integrations.conan.rst#submodules>`_
               *  `palgen.integrations.conan.cli module
                  <reference/palgen.integrations.conan.rst#module-palgen.integrations.conan.cli>`_
            *  `palgen.integrations.jinja2 package
               <reference/palgen.integrations.jinja2.rst>`_
               *  `Template
                  <reference/palgen.integrations.jinja2.rst#palgen.integrations.jinja2.Template>`_
                  *  `Template.default_environment()
                     <reference/palgen.integrations.jinja2.rst#palgen.integrations.jinja2.Template.default_environment>`_
               *  `Submodules
                  <reference/palgen.integrations.jinja2.rst#submodules>`_
               *  `palgen.integrations.jinja2.template module
                  <reference/palgen.integrations.jinja2.rst#module-palgen.integrations.jinja2.template>`_
                  *  `Template
                     <reference/palgen.integrations.jinja2.rst#palgen.integrations.jinja2.template.Template>`_
                     *  `Template.default_environment()
                        <reference/palgen.integrations.jinja2.rst#palgen.integrations.jinja2.template.Template.default_environment>`_
      *  `palgen.loaders package <reference/palgen.loaders.rst>`_
         *  `Loader
            <reference/palgen.loaders.rst#palgen.loaders.Loader>`_
            *  `Loader.ingest()
               <reference/palgen.loaders.rst#palgen.loaders.Loader.ingest>`_
            *  `Loader.load()
               <reference/palgen.loaders.rst#palgen.loaders.Loader.load>`_
         *  `get_loader()
            <reference/palgen.loaders.rst#palgen.loaders.get_loader>`_
         *  `Submodules <reference/palgen.loaders.rst#submodules>`_
         *  `palgen.loaders.command module
            <reference/palgen.loaders.rst#module-palgen.loaders.command>`_
            *  `CommandLoader
               <reference/palgen.loaders.rst#palgen.loaders.command.CommandLoader>`_
               *  `CommandLoader.get_command()
                  <reference/palgen.loaders.rst#palgen.loaders.command.CommandLoader.get_command>`_
               *  `CommandLoader.list_commands()
                  <reference/palgen.loaders.rst#palgen.loaders.command.CommandLoader.list_commands>`_
            *  `init_context()
               <reference/palgen.loaders.rst#palgen.loaders.command.init_context>`_
         *  `palgen.loaders.manifest module
            <reference/palgen.loaders.rst#module-palgen.loaders.manifest>`_
            *  `Manifest
               <reference/palgen.loaders.rst#palgen.loaders.manifest.Manifest>`_
               *  `Manifest.generate()
                  <reference/palgen.loaders.rst#palgen.loaders.manifest.Manifest.generate>`_
               *  `Manifest.ingest()
                  <reference/palgen.loaders.rst#palgen.loaders.manifest.Manifest.ingest>`_
               *  `Manifest.load()
                  <reference/palgen.loaders.rst#palgen.loaders.manifest.Manifest.load>`_
            *  `ManifestSchema
               <reference/palgen.loaders.rst#palgen.loaders.manifest.ManifestSchema>`_
               *  `ManifestSchema.items()
                  <reference/palgen.loaders.rst#palgen.loaders.manifest.ManifestSchema.items>`_
         *  `palgen.loaders.python module
            <reference/palgen.loaders.rst#module-palgen.loaders.python>`_
            *  `Python
               <reference/palgen.loaders.rst#palgen.loaders.python.Python>`_
               *  `Python.ingest()
                  <reference/palgen.loaders.rst#palgen.loaders.python.Python.ingest>`_
               *  `Python.load()
                  <reference/palgen.loaders.rst#palgen.loaders.python.Python.load>`_
               *  `Python.parse_init()
                  <reference/palgen.loaders.rst#palgen.loaders.python.Python.parse_init>`_
      *  `palgen.schemas package <reference/palgen.schemas.rst>`_
         *  `Submodules <reference/palgen.schemas.rst#submodules>`_
         *  `palgen.schemas.palgen module
            <reference/palgen.schemas.rst#module-palgen.schemas.palgen>`_
            *  `ModuleSettings
               <reference/palgen.schemas.rst#palgen.schemas.palgen.ModuleSettings>`_
               *  `ModuleSettings.dependencies
                  <reference/palgen.schemas.rst#palgen.schemas.palgen.ModuleSettings.dependencies>`_
               *  `ModuleSettings.extra_folders
                  <reference/palgen.schemas.rst#palgen.schemas.palgen.ModuleSettings.extra_folders>`_
               *  `ModuleSettings.inherit
                  <reference/palgen.schemas.rst#palgen.schemas.palgen.ModuleSettings.inherit>`_
               *  `ModuleSettings.manifest
                  <reference/palgen.schemas.rst#palgen.schemas.palgen.ModuleSettings.manifest>`_
               *  `ModuleSettings.python
                  <reference/palgen.schemas.rst#palgen.schemas.palgen.ModuleSettings.python>`_
            *  `PalgenSettings
               <reference/palgen.schemas.rst#palgen.schemas.palgen.PalgenSettings>`_
               *  `PalgenSettings.folders
                  <reference/palgen.schemas.rst#palgen.schemas.palgen.PalgenSettings.folders>`_
               *  `PalgenSettings.modules
                  <reference/palgen.schemas.rst#palgen.schemas.palgen.PalgenSettings.modules>`_
               *  `PalgenSettings.output
                  <reference/palgen.schemas.rst#palgen.schemas.palgen.PalgenSettings.output>`_
         *  `palgen.schemas.project module
            <reference/palgen.schemas.rst#module-palgen.schemas.project>`_
            *  `ProjectSettings
               <reference/palgen.schemas.rst#palgen.schemas.project.ProjectSettings>`_
               *  `ProjectSettings.description
                  <reference/palgen.schemas.rst#palgen.schemas.project.ProjectSettings.description>`_
               *  `ProjectSettings.folders
                  <reference/palgen.schemas.rst#palgen.schemas.project.ProjectSettings.folders>`_
               *  `ProjectSettings.name
                  <reference/palgen.schemas.rst#palgen.schemas.project.ProjectSettings.name>`_
               *  `ProjectSettings.output
                  <reference/palgen.schemas.rst#palgen.schemas.project.ProjectSettings.output>`_
               *  `ProjectSettings.version
                  <reference/palgen.schemas.rst#palgen.schemas.project.ProjectSettings.version>`_
         *  `palgen.schemas.root module
            <reference/palgen.schemas.rst#module-palgen.schemas.root>`_
            *  `RootSettings
               <reference/palgen.schemas.rst#palgen.schemas.root.RootSettings>`_
               *  `RootSettings.get()
                  <reference/palgen.schemas.rst#palgen.schemas.root.RootSettings.get>`_
               *  `RootSettings.items()
                  <reference/palgen.schemas.rst#palgen.schemas.root.RootSettings.items>`_
               *  `RootSettings.keys()
                  <reference/palgen.schemas.rst#palgen.schemas.root.RootSettings.keys>`_
               *  `RootSettings.validate()
                  <reference/palgen.schemas.rst#palgen.schemas.root.RootSettings.validate>`_
      *  `palgen.util package <reference/palgen.util.rst>`_
         *  `Pipeline
            <reference/palgen.util.rst#palgen.util.Pipeline>`_
         *  `Submodules <reference/palgen.util.rst#submodules>`_
         *  `palgen.util.ast_helper module
            <reference/palgen.util.rst#module-palgen.util.ast_helper>`_
            *  `AST
               <reference/palgen.util.rst#palgen.util.ast_helper.AST>`_
               *  `AST.get_subclasses()
                  <reference/palgen.util.rst#palgen.util.ast_helper.AST.get_subclasses>`_
               *  `AST.load()
                  <reference/palgen.util.rst#palgen.util.ast_helper.AST.load>`_
               *  `AST.parse()
                  <reference/palgen.util.rst#palgen.util.ast_helper.AST.parse>`_
               *  `AST.possible_names()
                  <reference/palgen.util.rst#palgen.util.ast_helper.AST.possible_names>`_
               *  `AST.try_constant()
                  <reference/palgen.util.rst#palgen.util.ast_helper.AST.try_constant>`_
               *  `AST.visit()
                  <reference/palgen.util.rst#palgen.util.ast_helper.AST.visit>`_
               *  `AST.visit_assign()
                  <reference/palgen.util.rst#palgen.util.ast_helper.AST.visit_assign>`_
               *  `AST.visit_assign_annotated()
                  <reference/palgen.util.rst#palgen.util.ast_helper.AST.visit_assign_annotated>`_
               *  `AST.visit_class()
                  <reference/palgen.util.rst#palgen.util.ast_helper.AST.visit_class>`_
               *  `AST.visit_import()
                  <reference/palgen.util.rst#palgen.util.ast_helper.AST.visit_import>`_
               *  `AST.visit_import_from()
                  <reference/palgen.util.rst#palgen.util.ast_helper.AST.visit_import_from>`_
               *  `AST.visit_module()
                  <reference/palgen.util.rst#palgen.util.ast_helper.AST.visit_module>`_
            *  `Class
               <reference/palgen.util.rst#palgen.util.ast_helper.Class>`_
               *  `Class._()
                  <reference/palgen.util.rst#palgen.util.ast_helper.Class.\_>`_
               *  `Class.visit()
                  <reference/palgen.util.rst#palgen.util.ast_helper.Class.visit>`_
            *  `Import
               <reference/palgen.util.rst#palgen.util.ast_helper.Import>`_
               *  `Import.full_name()
                  <reference/palgen.util.rst#palgen.util.ast_helper.Import.full_name>`_
               *  `Import.name
                  <reference/palgen.util.rst#palgen.util.ast_helper.Import.name>`_
               *  `Import.real_name
                  <reference/palgen.util.rst#palgen.util.ast_helper.Import.real_name>`_
            *  `get_import_name()
               <reference/palgen.util.rst#palgen.util.ast_helper.get_import_name>`_
         *  `palgen.util.cli module
            <reference/palgen.util.rst#module-palgen.util.cli>`_
            *  `DictParam
               <reference/palgen.util.rst#palgen.util.cli.DictParam>`_
               *  `DictParam.convert()
                  <reference/palgen.util.rst#palgen.util.cli.DictParam.convert>`_
               *  `DictParam.key_t
                  <reference/palgen.util.rst#palgen.util.cli.DictParam.key_t>`_
               *  `DictParam.name
                  <reference/palgen.util.rst#palgen.util.cli.DictParam.name>`_
               *  `DictParam.value_t
                  <reference/palgen.util.rst#palgen.util.cli.DictParam.value_t>`_
            *  `ListParam
               <reference/palgen.util.rst#palgen.util.cli.ListParam>`_
               *  `ListParam.convert()
                  <reference/palgen.util.rst#palgen.util.cli.ListParam.convert>`_
               *  `ListParam.inner_t
                  <reference/palgen.util.rst#palgen.util.cli.ListParam.inner_t>`_
               *  `ListParam.name
                  <reference/palgen.util.rst#palgen.util.cli.ListParam.name>`_
            *  `extract_help()
               <reference/palgen.util.rst#palgen.util.cli.extract_help>`_
            *  `pydantic_to_click()
               <reference/palgen.util.rst#palgen.util.cli.pydantic_to_click>`_
         *  `palgen.util.filesystem module
            <reference/palgen.util.rst#module-palgen.util.filesystem>`_
            *  `Sources
               <reference/palgen.util.rst#palgen.util.filesystem.Sources>`_
            *  `gitignore()
               <reference/palgen.util.rst#palgen.util.filesystem.gitignore>`_
            *  `walk()
               <reference/palgen.util.rst#palgen.util.filesystem.walk>`_
         *  `palgen.util.log module
            <reference/palgen.util.rst#module-palgen.util.log>`_
            *  `LogFormatter
               <reference/palgen.util.rst#palgen.util.log.LogFormatter>`_
               *  `LogFormatter.colors
                  <reference/palgen.util.rst#palgen.util.log.LogFormatter.colors>`_
               *  `LogFormatter.format()
                  <reference/palgen.util.rst#palgen.util.log.LogFormatter.format>`_
               *  `LogFormatter.get_format()
                  <reference/palgen.util.rst#palgen.util.log.LogFormatter.get_format>`_
               *  `LogFormatter.time_fmt
                  <reference/palgen.util.rst#palgen.util.log.LogFormatter.time_fmt>`_
            *  `set_min_level()
               <reference/palgen.util.rst#palgen.util.log.set_min_level>`_
            *  `setup_logger()
               <reference/palgen.util.rst#palgen.util.log.setup_logger>`_
         *  `palgen.util.pipeline module
            <reference/palgen.util.rst#module-palgen.util.pipeline>`_
            *  `Pipeline
               <reference/palgen.util.rst#palgen.util.pipeline.Pipeline>`_
            *  `PipelineMeta
               <reference/palgen.util.rst#palgen.util.pipeline.PipelineMeta>`_
         *  `palgen.util.schema module
            <reference/palgen.util.rst#module-palgen.util.schema>`_
            *  `check_schema_attribute()
               <reference/palgen.util.rst#palgen.util.schema.check_schema_attribute>`_
            *  `print_validationerror()
               <reference/palgen.util.rst#palgen.util.schema.print_validationerror>`_
         *  `palgen.util.template module
            <reference/palgen.util.rst#module-palgen.util.template>`_
            *  `Foo
               <reference/palgen.util.rst#palgen.util.template.Foo>`_
               *  `Foo.bar()
                  <reference/palgen.util.rst#palgen.util.template.Foo.bar>`_
               *  `Foo.environment
                  <reference/palgen.util.rst#palgen.util.template.Foo.environment>`_
            *  `Template
               <reference/palgen.util.rst#palgen.util.template.Template>`_
         *  `palgen.util.transformations module
            <reference/palgen.util.rst#module-palgen.util.transformations>`_
            *  `compress()
               <reference/palgen.util.rst#palgen.util.transformations.compress>`_
   *  `Submodules <reference/palgen.rst#submodules>`_
   *  `palgen.cli module <reference/palgen.rst#module-palgen.cli>`_
   *  `palgen.module module
      <reference/palgen.rst#module-palgen.module>`_
      *  `Module <reference/palgen.rst#palgen.module.Module>`_
         *  `Module.Schema
            <reference/palgen.rst#palgen.module.Module.Schema>`_
         *  `Module.Settings
            <reference/palgen.rst#palgen.module.Module.Settings>`_
         *  `Module.environment
            <reference/palgen.rst#palgen.module.Module.environment>`_
         *  `Module.get_template()
            <reference/palgen.rst#palgen.module.Module.get_template>`_
         *  `Module.ingest
            <reference/palgen.rst#palgen.module.Module.ingest>`_
         *  `Module.module
            <reference/palgen.rst#palgen.module.Module.module>`_
         *  `Module.name
            <reference/palgen.rst#palgen.module.Module.name>`_
         *  `Module.path
            <reference/palgen.rst#palgen.module.Module.path>`_
         *  `Module.pipeline
            <reference/palgen.rst#palgen.module.Module.pipeline>`_
         *  `Module.private
            <reference/palgen.rst#palgen.module.Module.private>`_
         *  `Module.render()
            <reference/palgen.rst#palgen.module.Module.render>`_
         *  `Module.run()
            <reference/palgen.rst#palgen.module.Module.run>`_
         *  `Module.transform()
            <reference/palgen.rst#palgen.module.Module.transform>`_
         *  `Module.validate()
            <reference/palgen.rst#palgen.module.Module.validate>`_
         *  `Module.write()
            <reference/palgen.rst#palgen.module.Module.write>`_
      *  `Sources <reference/palgen.rst#palgen.module.Sources>`_
   *  `palgen.modules module
      <reference/palgen.rst#module-palgen.modules>`_
      *  `Modules <reference/palgen.rst#palgen.modules.Modules>`_
         *  `Modules.exportables
            <reference/palgen.rst#palgen.modules.Modules.exportables>`_
         *  `Modules.runnables
            <reference/palgen.rst#palgen.modules.Modules.runnables>`_
   *  `palgen.palgen module
      <reference/palgen.rst#module-palgen.palgen>`_
      *  `Palgen <reference/palgen.rst#palgen.palgen.Palgen>`_
         *  `Palgen.files
            <reference/palgen.rst#palgen.palgen.Palgen.files>`_
         *  `Palgen.generate_manifest()
            <reference/palgen.rst#palgen.palgen.Palgen.generate_manifest>`_
         *  `Palgen.modules
            <reference/palgen.rst#palgen.palgen.Palgen.modules>`_
         *  `Palgen.run()
            <reference/palgen.rst#palgen.palgen.Palgen.run>`_
*  `Glossary <glossary.rst>`_