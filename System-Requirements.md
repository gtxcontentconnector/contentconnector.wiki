# General Requirements

The framework can be used in web applications as well as in other environments.

It requires a Oracle JRE to work.

The amount of Memory and CPU power needed strongly depends on the implementation and the amount of data you want to work with.

# Plugins and Transformer

ATTENTION: 
The Transformer com.gentics.cr.lucene.indexer.transformer.lang.LanguageIdentifyer will significantly increase the amount of needed memory.

# Indexing with Lucene

When you have a great amount of data that should be indexed, please keep in mind that is is somewhat costly in terms of CPU and memory usage. You might want to provide a dedicated search/index server.