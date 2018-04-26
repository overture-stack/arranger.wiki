Arranger is a collection of JavaScript modules that help bridge the gap from **data** to **data portal**. At its core, it is simply a proxy NodeJS server that extends the built-in functionality of Elasticsearch, giving developers a solid foundation on which to build their data driven applications on. 

While it is critical for developers to have control of any system, the ultimate goal is for users to fashion their own data portal that meets their specific criteria. Depending on how Arranger is setup, it's possible to create a custom data portal with minimal developer effort.

As of `0.4.0`, Arranger assumes that:

* you will, at some point, have the URI(s) for an elasticsearch cluster
* you can host a NodeJS server that has read access to that cluster
