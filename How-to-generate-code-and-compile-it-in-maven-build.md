1. create a generator class that uses FreeMarker to generate source code

```
 val targetDirectory = new File(args(0))

 if (targetDirectory.isDirectory) {
      FileUtils.deleteDirectory(targetDirectory)
 }

 val packageDir = new File(args(0) + "/package/of/generated/code")

 packageDir.mkdirs()

 val config = new Configuration(FreeMark version)

 config.setClassLoaderForTemplateLoading(classloader, "package/path/in/classpath")

 val template = config.getTemplate(template name)

 val dataModel = Map(...)

 val out = new OutputStreamWriter(new FileOutputStream(new File(packageDir + s"/${class_name}.scala")))

 template.process(WrapAsJava.mapAsJavaMap(dataModel), out)
```

2. configure `pom.xml` to make maven run the generator and then compile all sources

> 			<plugin>
>  				<groupId>net.alchim31.maven</groupId>
>  				<artifactId>scala-maven-plugin</artifactId>
> 				<version>${scala.plugin.version}</version>
>  				<executions>
>  					<execution>
>  						<id>compile-generator</id>
>  						<phase>generate-sources</phase>
>  						<goals>
>  							<goal>compile</goal>
> 						</goals>
> 						<configuration>
>  							<includes>
> 								<include>*.scala</include>
> 							</includes>
> 						</configuration>
> 					</execution>
> 					<execution>
>  						<id>scala-add-source</id>
> 						<goals>
> 							<goal>add-source</goal>
>  						</goals>
> 						<configuration>
> 							<sourceDir>src/main/scala</sourceDir>
> 							<sourceDir>${project.build.directory}/generated-sources</sourceDir>
> 						</configuration>
> 					</execution>
> 					<execution>
> 						<id>scala-compile-first</id>
> 						<phase>process-resources</phase>
> 						<goals>
>  							<goal>compile</goal>
> 						</goals>
> 					</execution>
> 				</executions>
> 				<configuration>
> 					<scalaVersion>${scala.version}</scalaVersion>
> 					<recompileMode>incremental</recompileMode>
> 					<args>
> 						<arg>-unchecked</arg>
> 						<arg>-deprecation</arg>
>  					        <arg>-feature</arg>
> 						<arg>-explaintypes</arg>
>  						<arg>-Yno-adapted-args</arg>
> 					</args>
> 					<jvmArgs>
> 						<jvmArg>-Xms1024m</jvmArg>
> 						<jvmArg>-Xmx1024m</jvmArg>
> 					</jvmArgs>
> 					<javacArgs>
> 						<javacArg>-source</javacArg>
>  						<javacArg>${java.version}</javacArg>
> 						<javacArg>-target</javacArg>
> 						<javacArg>${java.version}</javacArg>
> 						<javacArg>-Xlint:all,-serial,-path,-try</javacArg>
> 					</javacArgs>
> 				</configuration>
> 			</plugin>

> 			<plugin>
> 				<groupId>org.codehaus.mojo</groupId>
> 				<artifactId>exec-maven-plugin</artifactId>
> 				<version>1.6.0</version>
> 				<executions>
> 					<execution>
> 						<id>generate-codes</id>
> 						<goals>
> 							<goal>java</goal>
> 						</goals>
> 						<phase>process-sources</phase>
> 						<configuration>
> 							<mainClass>full/name/of/generator/class</mainClass>
> 							<arguments>
> 								<argument>${project.build.directory}/generated-sources</argument>
> 							</arguments>
> 							<addResourcesToClasspath>true</addResourcesToClasspath>
> 						</configuration>
> 					</execution>
> 				</executions>
> 			</plugin>
