## Cross References between 2 DSLs <sup>[1](#CD15)</sup>
If you are using 2 different Xtext grammars and one depends from the other you must add `referencedResource = Resource path to genfile` to the mwe2 file in the language section. Then you need to add the dependency to the plugin.xml
Then you must import it with `import "nsuri" as shortMetaModelName` and now you can reference it with `shortMetaModelName::ClassName`. 

For further information visit [Christian Dietrich's Blog](#CD15)

##### references

<a name="CD15">1</a>: <https://christiandietrich.wordpress.com/tag/cross-reference/> 