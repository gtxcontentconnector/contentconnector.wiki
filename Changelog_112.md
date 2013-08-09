# This Page describes the major changes from Version 1.12.0 to 1.12.x

# Important Changes

- 1.12.0 - We now reference Gentics Portal.Node (4.1.0) as a proper maven dependency. You will have to add the license key to your maven configuration in order to retrieve the artifact from the maven repository. Visit https://maven.gentics.com/ for further information.
- 1.12.10 - We now reference Gentics Portal.Node (4.4.0) as a proper maven dependency. You will have to add the license key to your maven configuration in order to retrieve the artifact from the maven repository. Visit https://maven.gentics.com/ for further information.
- 1.12.9 - We updated lucene to version 3.6.2

# Configuration Changes
- 1.12.10 - We now only support the did you mean functionality as index extension.

# Features
- 1.12.10 - We removed the StaticFacetCategoryTransformer as it has the same functionality as the SetValue transformer. Use this instead.
- 1.12.9 - We are now able to access MCCRs 
    
# Bugfixes

- 1.12.2 - We now send proper response codes in case of errors / files not found.

# Other