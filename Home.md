# Types

  - [Validator](./Validator):
    A validator that works by traversing an `Encodable` object and validating
    any values that match an included validation's type and pass that validation's
    predicate.
  - [OpenAPI.Components.ReferenceError](./OpenAPI_Components_ReferenceError)
  - [OpenAPI.ContentType](./OpenAPI_ContentType)
  - [OpenAPI.Document.Version](./OpenAPI_Document_Version):
    The OpenAPI Specification version.
  - [Either](./Either):
    Can contain a value of either type `A` or type `B`.
  - [OpenAPI.Error.Decoding.Document.Context](./OpenAPI_Error_Decoding_Document_Context)
  - [OpenAPI.Error.Decoding](./OpenAPI_Error_Decoding)
  - [ErrorCategory](./ErrorCategory)
  - [ErrorCategory.KeyValue](./ErrorCategory_KeyValue)
  - [OpenAPI.Error.Decoding.Operation.Context](./OpenAPI_Error_Decoding_Operation_Context)
  - [OpenAPI.Error.Decoding.Path.Context](./OpenAPI_Error_Decoding_Path_Context)
  - [OpenAPI.Error.Decoding.Request.Context](./OpenAPI_Error_Decoding_Request_Context)
  - [OpenAPI.Error.Decoding.Response.Context](./OpenAPI_Error_Decoding_Response_Context)
  - [OpenAPI.HttpMethod](./OpenAPI_HttpMethod):
    Represents the HTTP methods supported by the
    OpenAPI Specification.
  - [JSONReference](./JSONReference):
    A reference following the JSON Reference specification.
  - [JSONReference.InternalReference](./JSONReference_InternalReference):
    The context for a JSONReference that points to something within
    the same document as the reference itself.
  - [OpenAPI](./OpenAPI):
    The OpenAPI namespace
  - [OpenAPI.Parameter.Context](./OpenAPI_Parameter_Context):
    OpenAPI Spec "Parameter Object" location-specific configuration.
  - [OpenAPI.Parameter.Context.Location](./OpenAPI_Parameter_Context_Location)
  - [OpenAPI.Parameter.SchemaContext.Style](./OpenAPI_Parameter_SchemaContext_Style)
  - [OpenAPI.Response.StatusCode](./OpenAPI_Response_StatusCode):
    An HTTP Status code or status code range.
  - [OpenAPI.Response.StatusCode.Range](./OpenAPI_Response_StatusCode_Range)
  - [OpenAPI.RuntimeExpression](./OpenAPI_RuntimeExpression):
    OpenAPI Spec "Runtime Expression"
  - [OpenAPI.RuntimeExpression.Source](./OpenAPI_RuntimeExpression_Source)
  - [DereferencedJSONSchema](./DereferencedJSONSchema):
    A `JSONSchema` type that guarantees none of its
    nodes are references.
  - [JSONSchema](./JSONSchema):
    OpenAPI "Schema Object"
  - [JSONSchema.CoreContext.Permissions](./JSONSchema_CoreContext_Permissions)
  - [JSONType](./JSONType):
    The raw types supported by JSON Schema.
  - [JSONTypeFormat](./JSONTypeFormat):
    The combination of a JSON Schema type and format.
  - [JSONTypeFormat.AnyFormat](./JSONTypeFormat_AnyFormat):
    A format used when no type is known or any type is allowed.
  - [JSONTypeFormat.BooleanFormat](./JSONTypeFormat_BooleanFormat):
    The allowed "format" properties for `.boolean` schemas.
  - [JSONTypeFormat.ObjectFormat](./JSONTypeFormat_ObjectFormat):
    The allowed "format" properties for `.object` schemas.
  - [JSONTypeFormat.ArrayFormat](./JSONTypeFormat_ArrayFormat):
    The allowed "format" properties for `.array` schemas.
  - [JSONTypeFormat.NumberFormat](./JSONTypeFormat_NumberFormat):
    The allowed "format" properties for `.number` schemas.
  - [JSONTypeFormat.IntegerFormat](./JSONTypeFormat_IntegerFormat):
    The allowed "format" properties for `.integer` schemas.
  - [JSONTypeFormat.StringFormat](./JSONTypeFormat_StringFormat):
    The allowed "format" properties for `.string` schemas.
  - [JSONTypeFormat.StringFormat.Extended](./JSONTypeFormat_StringFormat_Extended):
    Popular non-standard "format" properties for `.string` schemas.
  - [JSONTypeFormat.IntegerFormat.Extended](./JSONTypeFormat_IntegerFormat_Extended):
    Popular non-standard "format" properties for `.integer` schemas.
  - [OpenAPI.SecurityScheme.SecurityType](./OpenAPI_SecurityScheme_SecurityType)
  - [OpenAPI.SecurityScheme.Location](./OpenAPI_SecurityScheme_Location)
  - [OpenAPI.SecurityScheme.SecurityType.Name](./OpenAPI_SecurityScheme_SecurityType_Name)
  - [URLTemplate.Component](./URLTemplate_Component):
    URL Template components are either variables that can take on
    different values depending on the context or they are constant
    unchanging parts of the URL.
  - [AnyCodable](./AnyCodable):
    A type-erased `Codable` value.
  - [OpenAPI.CallbackURL](./OpenAPI_CallbackURL):
    A URL template where the placeholders are OpenAPI **Runtime Expressions** instead
    of named variables.
  - [OpenAPI.Components.ReferenceCycleError](./OpenAPI_Components_ReferenceCycleError)
  - [OpenAPI.Components](./OpenAPI_Components):
    OpenAPI Spec "Components Object".
  - [OpenAPI.ComponentKey](./OpenAPI_ComponentKey):
    A key for one of the component dictionaries.
  - [OpenAPI.Content](./OpenAPI_Content):
    OpenAPI Spec "Media Type Object"
  - [OpenAPI.Content.Encoding](./OpenAPI_Content_Encoding):
    OpenAPI Spec "Encoding Object"
  - [DereferencedContent](./DereferencedContent):
    An `OpenAPI.Content` type that guarantees
    its `schema`, `encoding`, and `examples` are
    inlined instead of referenced.
  - [DereferencedContentEncoding](./DereferencedContentEncoding):
    An `OpenAPI.Content.Encoding` type that
    guarantees its `headers` are inlined instead
    of referenced
  - [OpenAPI.Discriminator](./OpenAPI_Discriminator):
    OpenAPI Spec "Disciminator Object"
  - [DereferencedDocument](./DereferencedDocument):
    An `OpenAPI.Document` type that guarantees
    its `paths` and `security` are inlined instead of
    referenced. You create a `DereferencedDocument`
    by calling the `locallyDereferenced()` method
    on an `OpenAPI.Document`.
  - [DereferencedDocument.Route](./DereferencedDocument_Route):
    The pairing of a path and the path item that describes the
    route at that path.
  - [OpenAPI.Document](./OpenAPI_Document):
    The root of an OpenAPI 3.0 document.
  - [OpenAPI.Document.Route](./OpenAPI_Document_Route):
    A `Route` is the combination of a path (where the route lives)
    and a path item (the definition of the route).
  - [OpenAPI.Document.Info](./OpenAPI_Document_Info):
    OpenAPI Spec "Info Object"
  - [OpenAPI.Document.Info.Contact](./OpenAPI_Document_Info_Contact):
    OpenAPI Spec "Contact Object"
  - [OpenAPI.Document.Info.License](./OpenAPI_Document_Info_License):
    OpenAPI Spec "License Object"
  - [ResolvedDocument](./ResolvedDocument):
    A resolved document is a fully dereferenced
    OpenAPI document that has been further distilled
    to canonical representations of each component. You
    create a `ResolvedDocument` by calling the `resolved()`
    method on a `DereferencedDocument`.
  - [EitherDecodeNoTypesMatchedError](./EitherDecodeNoTypesMatchedError)
  - [EitherDecodeNoTypesMatchedError.IndividualFailure](./EitherDecodeNoTypesMatchedError_IndividualFailure)
  - [OpenAPI.Error.Decoding.Document](./OpenAPI_Error_Decoding_Document)
  - [InconsistencyError](./InconsistencyError):
    This error type is thrown when a problem *during* encoding or decoding but the
    problem is not inherent to the types or structures but rather specific
    to the OpenAPI specification rules.
  - [OpenAPI.Error](./OpenAPI_Error):
    An `OpenAPI.Error` can be constructed from any error thrown while decoding
    an OpenAPI document.  This wrapper provides a superior human-readable error
    and a human readable coding path.
  - [OpenAPI.Error.Decoding.Operation](./OpenAPI_Error_Decoding_Operation)
  - [OpenAPI.Error.Decoding.Path](./OpenAPI_Error_Decoding_Path)
  - [OpenAPI.Error.Decoding.Request](./OpenAPI_Error_Decoding_Request)
  - [OpenAPI.Error.Decoding.Response](./OpenAPI_Error_Decoding_Response)
  - [OpenAPI.Example](./OpenAPI_Example):
    OpenAPI Spec "Example Object"
  - [OpenAPI.ExternalDocumentation](./OpenAPI_ExternalDocumentation):
    OpenAPI Spec "External Documentation Object"
  - [DereferencedHeader](./DereferencedHeader):
    An `OpenAPI.Header` type that guarantees
    its `schemaOrContent` is inlined instead of
    referenced.
  - [OpenAPI.Header](./OpenAPI_Header):
    OpenAPI Spec "Header Object"
  - [JSONReference.Path](./JSONReference_Path):
    A JSON Reference path.
  - [JSONReference.PathComponent](./JSONReference_PathComponent):
    A JSON Reference path component, as described by the [JSON pointer specification](https://tools.ietf.org/html/draft-ietf-appsawg-json-pointer-04).
  - [OpenAPI.Link](./OpenAPI_Link):
    OpenAPI Spec "Link Object"
  - [DereferencedOperation](./DereferencedOperation):
    An `OpenAPI.Operation` type that guarantees
    its `parameters`, `requestBody`, `responses`,
    and `security` are inlined instead of referenced.
  - [DereferencedOperation.ResponseOutcome](./DereferencedOperation_ResponseOutcome):
    A `ResponseOutcome` is the combination of a
    status code and a response.
  - [OpenAPI.Operation](./OpenAPI_Operation):
    OpenAPI Spec "Operation Object"
  - [OpenAPI.Operation.ResponseOutcome](./OpenAPI_Operation_ResponseOutcome):
    A `ResponseOutcome` is the combination of a
    status code and a response.
  - [ResolvedEndpoint](./ResolvedEndpoint):
    The canonical definition of an endpoint. All information
    from throughout the OpenAPI document that is relevant
    to a particular endpoint is collected and exposed in this
    type.
  - [OrderedDictionary](./OrderedDictionary):
    A simple implementation of an Ordered Dictionary based
    on the existing Foundation `Dictionary` and `Array` types.
    Undoubtedly not the fastest performer, but should be sufficient
    for the purposes of this library.
  - [OrderedDictionary.Iterator](./OrderedDictionary_Iterator)
  - [DereferencedParameter](./DereferencedParameter):
    An `OpenAPI.Parameter` type that guarantees
    its `schemaOrContent` is inlined instead of
    referenced.
  - [DereferencedSchemaContext](./DereferencedSchemaContext):
    A `SchemaContext` type that guarantees its
    `schema` and `examples` are inlined instead
    of referenced.
  - [OpenAPI.Parameter](./OpenAPI_Parameter):
    OpenAPI Spec "Parameter Object"
  - [OpenAPI.Parameter.SchemaContext](./OpenAPI_Parameter_SchemaContext):
    OpenAPI Spec "Parameter Object" schema and style configuration.
  - [DereferencedPathItem](./DereferencedPathItem):
    An `OpenAPI.PathItem` type that guarantees
    its `parameters` and operations are inlined instead of
    referenced.
  - [DereferencedPathItem.Endpoint](./DereferencedPathItem_Endpoint):
    An `Endpoint` is the combination of an
    HTTP method and an operation.
  - [OpenAPI.Path](./OpenAPI_Path):
    OpenAPI Spec "Paths Object" path field pattern support.
  - [OpenAPI.PathItem](./OpenAPI_PathItem):
    OpenAPI Spec "Path Item Object"
  - [OpenAPI.PathItem.Endpoint](./OpenAPI_PathItem_Endpoint):
    An `Endpoint` is the combination of an
    HTTP method and an operation.
  - [ResolvedRoute](./ResolvedRoute):
    The canonical definition of a route. All information
    from throughout the OpenAPI document that is relevant
    to a particular route is collected and exposed in this
    type.
  - [DereferencedRequest](./DereferencedRequest):
    An `OpenAPI.Request` type that guarantees
    its `content` is inlined instead of referenced.
  - [OpenAPI.Request](./OpenAPI_Request):
    OpenAPI Spec "Request Body Object"
  - [DereferencedResponse](./DereferencedResponse):
    An `OpenAPI.Response` type that guarantees
    its `headers` and `content` are inlined instead of
    referenced.
  - [OpenAPI.Response](./OpenAPI_Response):
    OpenAPI Spec "Response Object"
  - [DereferencedJSONSchema.ArrayContext](./DereferencedJSONSchema_ArrayContext):
    The context that only applies to `.array` schemas.
  - [DereferencedJSONSchema.ObjectContext](./DereferencedJSONSchema_ObjectContext):
    The context that only applies to `.object` schemas.
  - [JSONSchemaResolutionError](./JSONSchemaResolutionError)
  - [JSONSchema.CoreContext](./JSONSchema_CoreContext):
    The context that applies to all schemas.
  - [JSONSchema.NumericContext](./JSONSchema_NumericContext):
    The context that only applies to `.number` schemas.
  - [JSONSchema.NumericContext.Bound](./JSONSchema_NumericContext_Bound)
  - [JSONSchema.IntegerContext](./JSONSchema_IntegerContext):
    The context that only applies to `.integer` schemas.
  - [JSONSchema.IntegerContext.Bound](./JSONSchema_IntegerContext_Bound)
  - [JSONSchema.StringContext](./JSONSchema_StringContext):
    The context that only applies to `.string` schemas.
  - [JSONSchema.ArrayContext](./JSONSchema_ArrayContext):
    The context that only applies to `.array` schemas.
  - [JSONSchema.ObjectContext](./JSONSchema_ObjectContext):
    The context that only applies to `.object` schemas.
  - [DereferencedSecurityRequirement](./DereferencedSecurityRequirement):
    An `OpenAPI.SecurityRequirement` type that
    contains the actual security schemas it would otherwise
    just be referencing with the keys of the Security Requirement
    dictionary.
  - [DereferencedSecurityRequirement.ScopedScheme](./DereferencedSecurityRequirement_ScopedScheme):
    A combination of a `SecurityScheme` and the scopes
    on that scheme that are required.
  - [OpenAPI.OAuthFlows](./OpenAPI_OAuthFlows):
    OpenAPI Spec "Oauth Flows Object"
  - [OpenAPI.OAuthFlows.CommonFields](./OpenAPI_OAuthFlows_CommonFields)
  - [OpenAPI.OAuthFlows.Implicit](./OpenAPI_OAuthFlows_Implicit)
  - [OpenAPI.OAuthFlows.Password](./OpenAPI_OAuthFlows_Password)
  - [OpenAPI.OAuthFlows.ClientCredentials](./OpenAPI_OAuthFlows_ClientCredentials)
  - [OpenAPI.OAuthFlows.AuthorizationCode](./OpenAPI_OAuthFlows_AuthorizationCode)
  - [OpenAPI.SecurityScheme](./OpenAPI_SecurityScheme):
    OpenAPI Spec "Security Scheme Object"
  - [OpenAPI.Server](./OpenAPI_Server):
    OpenAPI Spec "Server Object"
  - [OpenAPI.Server.Variable](./OpenAPI_Server_Variable):
    OpenAPI Spec "Server Variable Object"
  - [OpenAPI.Tag](./OpenAPI_Tag):
    OpenAPI Spec "Tag Object"
  - [URLTemplate](./URLTemplate):
    A URL that may contain variable placeholders.
  - [ValidationContext](./ValidationContext):
    The context in which a validation can be applied.
  - [Validation](./Validation):
    Holds a function to determine if a validation
    applies (`predicate`) and a function that applies
    a validation (`validate`).
  - [ValidationError](./ValidationError):
    Validation errors are just a textual reason for validation failure and
    a coding path where the validation error occurred.
  - [ValidationErrorCollection](./ValidationErrorCollection):
    Collects `ValidationErrors`.
  - [Validator.CodingKey](./Validator_CodingKey)
  - [OpenAPI.XML](./OpenAPI_XML):
    OpenAPI Spec "XML Object"

# Protocols

  - [VendorExtendable](./VendorExtendable):
    A `VendorExtendable` type is a type that supports arbitrary
    additions as long as those additions are keyed by strings starting
    with "x-" (e.g. "x-customThing").
  - [ComponentDictionaryLocatable](./ComponentDictionaryLocatable):
    Anything conforming to ComponentDictionaryLocatable knows
    where to find resources of its type in the Components Dictionary.
  - [LocallyDereferenceable](./LocallyDereferenceable):
    A dereferenceable type can be recursively looked up in
    the `OpenAPI.Components` until there are no `JSONReferences`
    left in it or any of its properties.
  - [OpenAPIError](./OpenAPIError)
  - [\_OpenAPIReference](./_OpenAPIReference):
    Used as a quick check internally in this library to determine if a type is
    a reference (which only `JSONReference` should be).
  - [OpenAPISchemaType](./OpenAPISchemaType):
    Anything conforming to `OpenAPISchemaType` can provide an
    OpenAPI schema representing itself.
  - [JSONSchemaContext](./JSONSchemaContext):
    A schema context stores information about a schema.
    All schemas can have the contextual information in
    this protocol.
  - [SwiftTyped](./SwiftTyped):
    An OpenAPI type with an associated value representing its Swift type.
  - [OpenAPIFormat](./OpenAPIFormat):
    OpenAPI formats represent the valid formats a
    raw type can take on to better specify its allowed
    values and intended semantics.
  - [Validatable](./Validatable):
    A Marker protocol that indicates a type can be used
    as the **subject** of a `Validation`.

# Global Functions

  - [take(\_:​check:​)](./take\(__check_\)):
    Create a validation or predicate function from a KeyPath
    and a function operating on that value.
  - [take(\_:​check:​)](./take\(__check_\)):
    Create a validation or predicate function from a KeyPath
    and a function operating on that value.
  - [lift(\_:​into:​)](./lift\(__into_\)):
    Lift the value the KeyPath points to into any number of validations
    on that value producing a new validation function that operates on the type of
    the root of the KeyPath and results in all the given validations being run.
  - [lift(\_:​into:​)](./lift\(__into_\)):
    Lift the value the KeyPath points to into any number of validations
    on that value producing a new validation function that operates on the type of
    the root of the KeyPath and results in all the given validations being run.
  - [unwrap(\_:​into:​description:​)](./unwrap\(__into_description_\)):
    Unwrap the value pointed to by the KeyPath. Fail
    with a `ValidationError` if the value is `nil` or
    pass onto each validation provided otherwise.
  - [unwrap(\_:​into:​description:​)](./unwrap\(__into_description_\)):
    Unwrap the value pointed to by the KeyPath. Fail
    with a `ValidationError` if the value is `nil` or
    pass onto each validation provided otherwise.
  - [lookup(\_:​thenApply:​)](./lookup\(__thenApply_\)):
    Look up the value pointed to by the KeyPath. Fail
    with a `ValidationError` if the value is not
    found in the `Components` for the current document.
  - [unwrapAndLookup(\_:​thenApply:​)](./unwrapAndLookup\(__thenApply_\)):
    Unwrap and look up the value pointed to by the KeyPath.
    Fail with a `ValidationError` if the value is `nil` or
    not found in the `Components` for the current document.
  - [all(\_:​)](./all\(__\)):
    Apply all of the given validations to the current context.

# Extensions

  - [Array](./Array)
  - [Bool](./Bool)
  - [Dictionary](./Dictionary)
  - [Double](./Double)
  - [Float](./Float)
  - [Int](./Int)
  - [Int32](./Int32)
  - [Int64](./Int64)
  - [OpenAPI.Callbacks](./OpenAPI_Callbacks)
  - [OpenAPI.Content.Encoding](./OpenAPI_Content_Encoding)
  - [OpenAPI.Document.Info](./OpenAPI_Document_Info)
  - [OpenAPI.Document.Info.Contact](./OpenAPI_Document_Info_Contact)
  - [OpenAPI.Document.Info.License](./OpenAPI_Document_Info_License)
  - [OpenAPI.Error.Decoding](./OpenAPI_Error_Decoding)
  - [OpenAPI.Error.Decoding.Document](./OpenAPI_Error_Decoding_Document)
  - [OpenAPI.Error.Decoding.Operation](./OpenAPI_Error_Decoding_Operation)
  - [OpenAPI.Error.Decoding.Path](./OpenAPI_Error_Decoding_Path)
  - [OpenAPI.Error.Decoding.Request](./OpenAPI_Error_Decoding_Request)
  - [OpenAPI.Error.Decoding.Response](./OpenAPI_Error_Decoding_Response)
  - [OpenAPI.OAuthFlows.AuthorizationCode](./OpenAPI_OAuthFlows_AuthorizationCode)
  - [OpenAPI.OAuthFlows.ClientCredentials](./OpenAPI_OAuthFlows_ClientCredentials)
  - [OpenAPI.OAuthFlows.CommonFields](./OpenAPI_OAuthFlows_CommonFields)
  - [OpenAPI.OAuthFlows.Implicit](./OpenAPI_OAuthFlows_Implicit)
  - [OpenAPI.OAuthFlows.Password](./OpenAPI_OAuthFlows_Password)
  - [OpenAPI.Parameter.Context](./OpenAPI_Parameter_Context)
  - [OpenAPI.Parameter.SchemaContext](./OpenAPI_Parameter_SchemaContext)
  - [OpenAPI.Response.StatusCode](./OpenAPI_Response_StatusCode)
  - [OpenAPI.Server.Variable](./OpenAPI_Server_Variable)
  - [Optional](./Optional)
  - [String](./String)
  - [URL](./URL)
  - [UUID](./UUID)
