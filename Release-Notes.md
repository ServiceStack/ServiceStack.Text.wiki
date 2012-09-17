Release Notes stub holder

## Configuration Options
* JsConfig.ThrowOnDeserializationError - _If an error is encountered during deseriailzation, a [Serialization Exception](http://msdn.microsoft.com/en-us/library/system.runtime.serialization.serializationexception.aspx) will be thrown, and the Data property will be populated with the failure (with the keys "propertyName", "propertyType", "propertyValueString") _
* JsConfig.TypeFinder - _Enables overriding the default __type string to type lookup, so json from other frameworks can be deserialized (ie DataContractJsonSerializer, which uses "TypeName:#Namespace")._
* JsConfig.TypeAttr - _Enables overriding the default __type property name, so json from other frameworks can be deserialized (ie NewtonSoft, which uses "$type")_