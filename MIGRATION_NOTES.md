# Migration Notes

Curated analysis of the scanner/`apply_migrations.py` deferrals. All real migration
sites detected by the scanner have been rewritten and removed from this file:

- Cat-C list/map operator mutations in `hibernate-core.gradle`, `local.java-module.gradle`
  and `hibernate-processor.gradle` (`compilerArgs +=`, `jvmArgs +=`, `systemProperties +=`).
- `JavaModulePlugin.java` `MinimalJavadocOptions.setJFlags`, `ForkOptions.getJvmArgs()` /
  `setJvmArgs` (BaseForkOptions, both migrated to `ListProperty`).

Everything below is a **name-collision false positive**: the scanner matches a property
*name* (`getName`, `getPath`, `getFile`, `getVersion`, `getConfigurations`, `getParameters`,
`getSourceSets`, `getOutput`, `getSource`, `getProperties`, `getComment`, `getRootDir`,
`setVersion`, `setUrl`) against an unrelated Gradle type that happens to share that name,
but the actual receiver at the call site is a `Project`, a JDK type, or a hibernate domain
object — none of which are lazy-migrated. One entry (`MavenMirror.setUrl`) is left pending a
compile check. Each reason names the real receiver type at that site.

## False positives — receiver is not the matched Gradle type

### `local-build-plugins/src/main/java/org/hibernate/build/OrmBuildDetails.java`
- line 30 [Cat-B]: `getRootDir` on `org.gradle.vcs.VersionControlRepository.rootDir` — project is org.gradle.api.Project; Project.getRootDir() returns File and is not lazy-migrated (collided with VersionControlRepository.rootDir)
  - source: `		versionFileAccess = project.provider( () -> new File( project.getRootDir(), HibernateVersion.RELATIVE_FILE ) );`
- line 33 [Cat-A]: `setVersion` on `org.gradle.api.publish.maven.MavenPublication.version` — project is org.gradle.api.Project; Project.setVersion(Object) is a Project accessor, not lazy-migrated (collided with MavenPublication.version)
  - source: `		project.setVersion( hibernateVersion.getFullName() );`

### `local-build-plugins/src/main/java/org/hibernate/build/aspects/ModuleAspect.java`
- line 29 [Cat-A]: `setVersion` on `org.gradle.api.publish.maven.MavenPublication.version` — target is org.gradle.api.Project; Project.setVersion(Object) not lazy-migrated
  - source: `		target.setVersion( ormBuildDetails.getHibernateVersionName() );`
- line 37 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — target is org.gradle.api.Project; Project.getConfigurations() returns ConfigurationContainer, not lazy-migrated
  - source: `		target.getConfigurations().configureEach( (files) -> {`

### `local-build-plugins/src/main/java/org/hibernate/build/maven/embedder/MavenEmbedderPlugin.java`
- line 46 [Cat-B]: `getParameters` on `org.gradle.api.tasks.compile.GroovyCompileOptions.parameters` — spec is the BuildService registration spec; spec.getParameters() returns MavenEmbedderService.Config (BuildServiceParameters), not GroovyCompileOptions
  - source: `					spec.getParameters().getProjectVersion().set( project.getVersion().toString() );`
- line 46 [Cat-B]: `getVersion` on `org.gradle.api.publish.maven.MavenPublication.version` — project.getVersion() is org.gradle.api.Project.getVersion() returning Object, not lazy-migrated
  - source: `					spec.getParameters().getProjectVersion().set( project.getVersion().toString() );`
- line 47 [Cat-B]: `getParameters` on `org.gradle.api.tasks.compile.GroovyCompileOptions.parameters` — spec.getParameters() returns the MavenEmbedderService.Config BuildServiceParameters, not GroovyCompileOptions
  - source: `					spec.getParameters().getWorkingDirectory().set( workingDirectory );`
- line 48 [Cat-B]: `getParameters` on `org.gradle.api.tasks.compile.GroovyCompileOptions.parameters` — spec.getParameters() is BuildService.getParameters() (Config), not GroovyCompileOptions
  - source: `					spec.getParameters().getMavenLocalDirectory().set( dsl.getLocalRepositoryDirectory() );`
- line 175 [Cat-B]: `getVersion` on `org.gradle.api.publish.maven.MavenPublication.version` — project.getVersion() (org.gradle.api.Project) returns Object for the maven-plugin artifact name, not lazy-migrated
  - source: `		final String artifactName = "hibernate-maven-plugin-" + project.getVersion() + ".jar";`
- line 201 [Cat-B]: `getVersion` on `org.gradle.api.publish.maven.MavenPublication.version` — task.getProject().getVersion() is Project.getVersion(), not lazy-migrated
  - source: `		arguments.add("-Dversion=" + task.getProject().getVersion());`
- line 208 [Cat-B]: `getVersion` on `org.gradle.api.publish.maven.MavenPublication.version` — project.getVersion() (Project) used in the hibernate-core artifact name, not lazy-migrated
  - source: `		final String artifactName = "hibernate-core-" + project.getVersion() + ".jar";`
- line 223 [Cat-B]: `getVersion` on `org.gradle.api.publish.maven.MavenPublication.version` — project.getVersion() (Project) used in the hibernate-scan-jandex artifact name, not lazy-migrated
  - source: `		final String artifactName = "hibernate-scan-jandex-" + project.getVersion() + ".jar";`

### `local-build-plugins/src/main/java/org/hibernate/build/maven/embedder/MavenEmbedderService.java`
This class is `public abstract class MavenEmbedderService implements BuildService<Config>`; every `getParameters()` here is `BuildService.getParameters()` returning the `Config` (`BuildServiceParameters`) type.
- line 36 [Cat-B]: `getParameters` on `org.gradle.api.tasks.compile.GroovyCompileOptions.parameters` — BuildService.getParameters().getWorkingDirectory() setting the system property, Config params not GroovyCompileOptions
  - source: `		System.setProperty( "maven.multiModuleProjectDirectory", getParameters().getWorkingDirectory().toString() );`
- line 44 [Cat-B]: `getParameters` on `org.gradle.api.tasks.compile.GroovyCompileOptions.parameters` — BuildService.getParameters().getMavenLocalDirectory(), Config params not GroovyCompileOptions
  - source: `		final Directory mavenLocalDirectory = getParameters().getMavenLocalDirectory().get();`
- line 46 [Cat-B]: `getParameters` on `org.gradle.api.tasks.compile.GroovyCompileOptions.parameters` — BuildService.getParameters().getProjectVersion(), Config params not GroovyCompileOptions
  - source: `		cml.add( "-Dorm.project.version=" + getParameters().getProjectVersion().get() );`
- line 48 [Cat-B]: `getParameters` on `org.gradle.api.tasks.compile.GroovyCompileOptions.parameters` — BuildService.getParameters().getWorkingDirectory(), Config params not GroovyCompileOptions
  - source: `		final Directory workingDirectory = getParameters().getWorkingDirectory().get();`

### `local-build-plugins/src/main/java/org/hibernate/build/maven/embedder/MavenPluginDescriptorTask.java`
- line 30 [Cat-B]: `getVersion` on `org.gradle.api.publish.maven.MavenPublication.version` — getProject().getVersion() is Project.getVersion() returning Object, not lazy-migrated
  - source: `		getInputs().property( "project-version", getProject().getVersion() );`

### `local-build-plugins/src/main/java/org/hibernate/build/xjc/SchemaDescriptorFactory.java`
- line 68 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — schemaDescriptor is a hibernate XSD SchemaDescriptor domain object; getName() returns String, not IvyArtifact
  - source: `		final char initialLetterCap = Character.toUpperCase( schemaDescriptor.getName().charAt( 0 ) );`
- line 69 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — schemaDescriptor.getName() on the same hibernate SchemaDescriptor, not a Gradle accessor
  - source: `		final String rest = schemaDescriptor.getName().substring( 1 );`

### `local-build-plugins/src/main/java/org/hibernate/build/xjc/XjcTask.java`
- line 51 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — regularFile.getAsFile().getName() is java.io.File.getName(), not IvyArtifact
  - source: `		schemaName.convention( xsdFile.map( regularFile -> regularFile.getAsFile().getName() ) );`

### `local-build-plugins/src/main/java/org/hibernate/orm/antlr/AntlrHelper.java`
- line 59 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — generatedJavaFile.getName() is java.io.File.getName(), not IvyArtifact
  - source: `		final File outputFile = new File( outputDirectory, generatedJavaFile.getName() );`

### `local-build-plugins/src/main/java/org/hibernate/orm/antlr/AntlrPlugin.java`
- line 47 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — project.getConfigurations() is org.gradle.api.Project, returns ConfigurationContainer, not lazy-migrated
  - source: `		final Configuration antlrDependencies = project.getConfigurations().maybeCreate( ANTLR );`
- line 51 [Cat-B]: `getSourceSets` on `org.gradle.api.plugins.quality.CodeQualityExtension.sourceSets` — JavaPluginExtension.getSourceSets() returns SourceSetContainer, not lazy-migrated (collided with CodeQualityExtension.sourceSets)
  - source: `				.getSourceSets()`

### `local-build-plugins/src/main/java/org/hibernate/orm/antlr/SplitGrammarGenerationTask.java`
- line 74 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — getProject().getConfigurations() is Project, returns ConfigurationContainer, not lazy-migrated
  - source: `		antlrConfiguration = getProject().getConfigurations().getByName( "antlr" );`
- line 120 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — grammarDescriptor.getName() on a hibernate antlr GrammarDescriptor domain object, not IvyArtifact
  - source: `				grammarDescriptor.getName(),`
- line 144 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — grammarDescriptor.getName() (hibernate GrammarDescriptor) reused for the lexer name, not IvyArtifact
  - source: `				grammarDescriptor.getName(),`

### `local-build-plugins/src/main/java/org/hibernate/orm/env/MavenMirror.java`
- line 47 [Cat-A]: `setUrl` on `org.gradle.api.artifacts.repositories.UrlArtifactRepository.url` — repo is MavenArtifactRepository; the call passes a String so it binds to setUrl(Object), which is NOT in removed_accessors (only setUrl(java.net.URI) was removed) — leaving pending; confirm against task 07 compile output
  - source: `				repo.setUrl( mirror );`

### `local-build-plugins/src/main/java/org/hibernate/orm/post/AbstractJandexAwareTask.java`
- line 137 [Cat-B]: `getPath` on `org.gradle.plugins.ear.descriptor.EarModule.path` — inclusion is a hibernate Inclusion record; getPath() returns String, not EarModule
  - source: `			if ( previousPath != null && inclusion.getPath().startsWith( previousPath ) ) {`
- line 143 [Cat-B]: `getPath` on `org.gradle.plugins.ear.descriptor.EarModule.path` — inclusion.getPath() (hibernate Inclusion) written to the report file, not EarModule
  - source: `				fileWriter.write( inclusion.getPath() );`
- line 151 [Cat-B]: `getPath` on `org.gradle.plugins.ear.descriptor.EarModule.path` — inclusion.getPath() (hibernate Inclusion) in the error message, not EarModule
  - source: `				throw new RuntimeException( "Error writing entry (" + inclusion.getPath() + ") to report file", e );`
- line 154 [Cat-B]: `getPath` on `org.gradle.plugins.ear.descriptor.EarModule.path` — inclusion.getPath() (hibernate Inclusion) tracking previousPath, not EarModule
  - source: `			previousPath = inclusion.getPath();`

### `local-build-plugins/src/main/java/org/hibernate/orm/post/DeprecationReportTask.java`
- line 25 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — Deprecated.class.getName() is java.lang.Class.getName(), not IvyArtifact
  - source: `	public static final String DEPRECATED_ANN_NAME = Deprecated.class.getName();`

### `local-build-plugins/src/main/java/org/hibernate/orm/post/DialectReportTask.java`
- line 241 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — dialectImplClass.getName() is java.lang.Class.getName(), not IvyArtifact
  - source: `				throw new RuntimeException( "Unable to create DialectDelegate for " + dialectImplClass.getName(), e );`
- line 267 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — dialectClassDelegate.loadedDialectClass.getName() is java.lang.Class.getName(), not IvyArtifact
  - source: `				throw new RuntimeException( "Unable to access " + DialectClassDelegate.MIN_VERSION_METHOD_NAME + " for " + dialectClassDelegate.loadedDialectClass.getName(), e );`

### `local-build-plugins/src/main/java/org/hibernate/orm/post/IndexManager.java`
- line 169 [Cat-B]: `getFile` on `org.gradle.api.publish.PublicationArtifact.file` — details is a hibernate ClassDetails domain object; getFile() returns File, not PublicationArtifact
  - source: `								try (final FileInputStream stream = new FileInputStream( details.getFile() )) {`
- line 173 [Cat-B]: `getFile` on `org.gradle.api.publish.PublicationArtifact.file` — details.getFile() (hibernate ClassDetails) in the lifecycle message, not PublicationArtifact
  - source: `												.lifecycle( "Problem indexing class file - " + details.getFile()`
- line 178 [Cat-B]: `getFile` on `org.gradle.api.publish.PublicationArtifact.file` — details.getFile() (hibernate ClassDetails) in the indexing error, not PublicationArtifact
  - source: `									throw new RuntimeException( "Problem indexing class file - " + details.getFile()`
- line 182 [Cat-B]: `getFile` on `org.gradle.api.publish.PublicationArtifact.file` — details.getFile() (hibernate ClassDetails) in the locate error, not PublicationArtifact
  - source: `									throw new RuntimeException( "Problem locating project class file - " + details.getFile()`
- line 186 [Cat-B]: `getFile` on `org.gradle.api.publish.PublicationArtifact.file` — details.getFile() (hibernate ClassDetails) in the access error, not PublicationArtifact
  - source: `									throw new RuntimeException( "Error accessing project class file - " + details.getFile()`
- line 221 [Cat-B]: `getPath` on `org.gradle.plugins.ear.descriptor.EarModule.path` — inclusion.getPath() (hibernate Inclusion) written to report, not EarModule
  - source: `					fileWriter.write( inclusion.getPath() );`

### `local-build-plugins/src/main/java/org/hibernate/orm/post/LoggingReportTask.java`
- line 171 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — subSystem is a hibernate logging SubSystem domain object; getName() returns String, not IvyArtifact
  - source: `					fileWriter.write( "`" + subSystem.getName() + "`::\n" );`
- line 173 [Cat-B]: `getDescription` on `org.gradle.plugin.devel.PluginDeclaration.description` — subSystem.getDescription() (hibernate SubSystem) returns String, not PluginDeclaration
  - source: `					fileWriter.write( "    * Description = " + subSystem.getDescription() + "\n" );`
- line 206 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — subSystem.getName() (hibernate SubSystem) reused for sorting, not IvyArtifact
  - source: `								subSystem.getName()`

### `local-build-plugins/src/main/java/org/hibernate/orm/post/ReportGenerationPlugin.java`
- line 22 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — project.getConfigurations() (Project) for artifactsToProcess, returns ConfigurationContainer, not lazy-migrated
  - source: `		final Configuration artifactsToProcess = project.getConfigurations()`
- line 58 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — project.getConfigurations() (Project) for dialectConfig, not lazy-migrated
  - source: `		final var dialectConfig = project.getConfigurations()`
- line 72 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — project.getConfigurations() (Project) for communityDialectConfig, not lazy-migrated
  - source: `		final var communityDialectConfig = project.getConfigurations()`

### `local-build-plugins/src/main/java/org/hibernate/orm/properties/AsciiDocWriter.java`
- line 55 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — sectionDescriptor is a hibernate settings SectionDescriptor; getName() returns String, not IvyArtifact
  - source: `			final String sectionName = sectionDescriptor.getName();`
- line 65 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — settingDescriptor is a hibernate SettingDescriptor; getName() returns String, not IvyArtifact
  - source: `				tryToWriteLine( writer, "[[", anchorNameBase, "-", settingDescriptor.getName(), "]]" );`
- line 70 [Cat-B]: `getComment` on `org.gradle.api.tasks.WriteProperties.comment` — settingDescriptor.getComment() (hibernate SettingDescriptor) returns String, not WriteProperties
  - source: `				writer.write( settingDescriptor.getComment() );`
- line 134 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — settingDescriptor.getName() (hibernate SettingDescriptor) in the duplicate-key warning, not IvyArtifact
  - source: `					settingDescriptor.getName()`
- line 141 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — settingDescriptor.getName() (hibernate SettingDescriptor) reused in the warning detail, not IvyArtifact
  - source: `					settingDescriptor.getName()`

### `local-build-plugins/src/main/java/org/hibernate/orm/properties/SettingsDocGenerationTask.java`
- line 61 [Cat-B]: `getOutputFile` on `org.gradle.api.tasks.diagnostics.ConventionReportTask.outputFile` — dslExtension is the custom SettingsDocExtension; getOutputFile() returns its own RegularFileProperty passed to convention(), not ConventionReportTask.outputFile
  - source: `		outputFile.convention( dslExtension.getOutputFile() );`

### `local-build-plugins/src/main/java/org/hibernate/orm/toolchains/JavaModulePlugin.java`
- line 53 [Cat-B]: `getSourceSets` on `org.gradle.api.plugins.quality.CodeQualityExtension.sourceSets` — javaPluginExtension.getSourceSets() (JavaPluginExtension) returns SourceSetContainer, not lazy-migrated
  - source: `		final SourceSetContainer sourceSets = javaPluginExtension.getSourceSets();`
- line 72 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — compileTask.getName() is org.gradle.api.Task.getName() returning String, not lazy-migrated
  - source: `				if ( compileTask.getName().equals( mainSourceSet.getCompileJavaTaskName() ) ) {`

### `tooling/hibernate-gradle-plugin/hibernate-gradle-plugin.gradle`
- line 144 [Cat-B]: `getVersion` on `org.gradle.api.publish.maven.MavenPublication.version` — bare getVersion() in the Groovy build script resolves to Project.getVersion(), not lazy-migrated
  - source: `	inputs.property( "orm-version", getVersion() )`
- line 146 [Cat-B]: `getVersion` on `org.gradle.api.publish.maven.MavenPublication.version` — bare getVersion() (Project.getVersion()) passed to ReplaceTokens, not lazy-migrated
  - source: `	filter( ReplaceTokens, tokens: [ 'hibernateVersion': getVersion() ] )`

### `tooling/hibernate-gradle-plugin/src/functionalTest/java/org/hibernate/orm/tooling/gradle/reveng/TestTemplate.java`
- line 71 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — buildResult is a GradleRunner BuildResult; getOutput() returns String in test source, not JacocoTaskExtension
  - source: `		assertTrue(buildResult.getOutput().contains("BUILD SUCCESSFUL"));`

### `tooling/hibernate-gradle-plugin/src/main/java/org/hibernate/orm/tooling/gradle/HibernateOrmPlugin.java`
- line 46 [Cat-B]: `getPath` on `org.gradle.plugins.ear.descriptor.EarModule.path` — project.getPath() is org.gradle.api.Project.getPath() returning String, not EarModule
  - source: `			project.getLogger().debug( "Adding Hibernate extensions to the build [{}]", project.getPath() );`
- line 59 [Cat-B]: `getSourceSets` on `org.gradle.api.plugins.quality.CodeQualityExtension.sourceSets` — JavaPluginExtension.getSourceSets() returns SourceSetContainer, not lazy-migrated
  - source: `					.getSourceSets()`
- line 63 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — sourceSet.getName() is org.gradle.api.tasks.SourceSet.getName() returning String, not IvyArtifact
  - source: `									(use && sourceSetName.equals( sourceSet.getName() ))`
- line 86 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — task.getName() is org.gradle.api.Task.getName() returning String, not IvyArtifact
  - source: `						.matching( task -> task.getName().equals( languageCompileTaskName ) )`
- line 88 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — sourceSet.getOutput() returns SourceSetOutput, not lazy-migrated (collided with JacocoTaskExtension.output)
  - source: `							FileCollection classesDirs = sourceSet.getOutput().getClassesDirs();`
- line 90 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — project.getConfigurations() (Project) returns ConfigurationContainer, not lazy-migrated
  - source: `									.getConfigurations()`
- line 115 [Cat-B]: `getSourceSets` on `org.gradle.api.plugins.quality.CodeQualityExtension.sourceSets` — javaPluginExtension.getSourceSets() returns SourceSetContainer, not lazy-migrated
  - source: `		return javaPluginExtension.getSourceSets().getByName( name );`

### `tooling/hibernate-gradle-plugin/src/main/java/org/hibernate/orm/tooling/gradle/enhance/EnhancementHelper.java`
- line 70 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — subLocation.getName() is java.io.File.getName(), not IvyArtifact
  - source: `			else if ( subLocation.isFile() && subLocation.getName().endsWith( ".class" ) ) {`
- line 90 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — subLocation.getName() (java.io.File) in the second branch, not IvyArtifact
  - source: `			else if ( subLocation.isFile() && subLocation.getName().endsWith( ".class" ) ) {`

### `tooling/hibernate-gradle-plugin/src/main/java/org/hibernate/orm/tooling/gradle/misc/TransformHbmXmlTask.java`
- line 122 [Cat-B]: `getSource` on `org.gradle.external.javadoc.MinimalJavadocOptions.source` — getSource() is org.gradle.api.tasks.SourceTask.getSource() returning FileTree (this task extends SourceTask), not lazy-migrated (collided with MinimalJavadocOptions.source)
  - source: `		getSource().forEach( (hbmXmlFile) -> {`
- line 210 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — hbmXmlFile.getName() is java.io.File.getName(), not IvyArtifact
  - source: `		final String hbmXmlFileName = hbmXmlFile.getName();`

### `tooling/hibernate-gradle-plugin/src/main/java/org/hibernate/orm/tooling/gradle/reveng/GenerateJavaTask.java`
- line 27 [Cat-B]: `getProperties` on `org.gradle.api.tasks.WriteProperties.properties` — pojoExporter is a hibernate-tools POJOExporter; getProperties() returns java.util.Properties, not WriteProperties
  - source: `		pojoExporter.getProperties().setProperty("ejb3", String.valueOf(getRevengSpec().generateAnnotations));`
- line 28 [Cat-B]: `getProperties` on `org.gradle.api.tasks.WriteProperties.properties` — pojoExporter.getProperties() (java.util.Properties on the hibernate-tools exporter), not WriteProperties
  - source: `		pojoExporter.getProperties().setProperty("jdk5", String.valueOf(getRevengSpec().useGenerics));`

### `tooling/hibernate-gradle-plugin/src/main/java/org/hibernate/orm/tooling/gradle/reveng/RevengTask.java`
- line 53 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — getName() is org.gradle.api.Task.getName() returning String (this task), not IvyArtifact
  - source: `		getLogger().lifecycle("Starting Task '" + getName() + "'");`
- line 64 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — getName() (Task.getName()) in the ending-task log, not IvyArtifact
  - source: `			getLogger().lifecycle("Ending Task '" + getName() + "'");`
- line 70 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — getProject().getConfigurations() (Project) returns ConfigurationContainer, not lazy-migrated
  - source: `			ConfigurationContainer cc = getProject().getConfigurations();`
- line 77 [Cat-B]: `getFile` on `org.gradle.api.publish.PublicationArtifact.file` — resolvedArtifacts[i].getFile() is ResolvedArtifact.getFile() returning File, not PublicationArtifact
  - source: `				urls[i] = resolvedArtifacts[i].getFile().toURI().toURL();`
- line 125 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — f.getName() is java.io.File.getName(), not IvyArtifact
  - source: `			if (filename.equals(f.getName())) {`
- line 146 [Cat-B]: `getPath` on `org.gradle.plugins.ear.descriptor.EarModule.path` — propertyFile.getPath() is java.io.File.getPath(), not EarModule
  - source: `		getLogger().lifecycle("Loading the properties file : " + propertyFile.getPath());`
