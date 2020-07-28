Gentity is designed to be used with Maven, the de-facto standard Java build system. In order to interoperate with Maven, Gentity is implemented as a Maven plugin (however, a CLI implementation is also possible if required some day).

To add the plugin to your Maven project, use a `<plugin>` element. You'll also need to add a dependency on JPA and Gentity's `gentity-lib` artifact:

```xml
<project ...>
...
    <build>
        <plugins>
            ...
            <plugin>
                <groupId>com.github.gentity</groupId>
                <artifactId>gentity-maven-plugin</artifactId>
                <version>0.20</version> <!-- replace with up-to-date Gentity version -->
                <executions>
                    <execution>
                        <goals>
                            <goal>generate</goal>
                        </goals>
                        <configuration>
                            <inputDbsFile>test.mwb</inputDbsFile>
                            <mappingConfigFile>test.gentity</mappingConfigFile>
                            <targetPackage>com.acme</targetPackage>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

    ...

    <dependencies>
        <!-- required for JPA entity annotations -->
        <dependency>
            <groupId>javax.persistence</groupId>
            <artifactId>javax.persistence-api</artifactId>
            <version>2.2</version>
        </dependency>

        <!-- required for Gentity's entity code -->
        <dependency>
            <groupId>com.github.gentity</groupId>
            <artifactId>gentity-lib</artifactId>
            <version>0.20</version>  <!-- replace with the current Gentity version -->
        </dependency>
        ...
    </dependencies>

</project>
```

The plugin's `<configuration>` tag supports these sub-elements:

|  Element |  Description | Required? | Default | 
| --- | --- | --- | --- | 
| `<inputFile>`         | The database modeller file to generate JPA classes from | yes | - |
| `<mappingConfigFile>` | The gentity file to use for customizing JPA class generation. See [The Gentity File](The-Gentity-File) | no | - |
| `<targetPackageName>` | The target package for the generated classes, e.g. `com.acme` | no | the default (root) package |
| `<outputFolder>`      | Folder where to write the classes to | no | `target/generated-sources/gentity` |

