## version 3.9.11
* JsConfig.TryToParsePrimitiveTypeValues - _Enables deserialization into object to attempt to figure out the type of the object (ie bool, int, date, etc) rather than always using a string._

## Version 3.9.9
* JsConfig<T>.OnSerializingFn - _Hook to call before a DTO has been serialized, if something custom needs to be done._
* JsConfig<T>.OnDeserializedFn - _Hook to call after a DTO has been deserialized, if something custom needs to be done._
* JsConfig.TypeFinder - _Enables overriding the default __type string to type lookup, so json from other frameworks can be deserialized (ie DataContractJsonSerializer, which uses "TypeName:#Namespace")._
* JsConfig.TypeAttr - _Enables overriding the default __type property name, so json from other frameworks can be deserialized (ie NewtonSoft, which uses "$type")_

## Version 3.9.7
* JsConfig.ThrowOnDeserializationError - _If an error is encountered during deseriailzation, a [Serialization Exception](http://msdn.microsoft.com/en-us/library/system.runtime.serialization.serializationexception.aspx) will be thrown, and the Data property will be populated with the failure (with the keys "propertyName", "propertyType", "propertyValueString")._
* JsConfig<T>.RawSerializeFn/RawDeserializeFn - _Custom serialization is now possible on any type, including DTOs._