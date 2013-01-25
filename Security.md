### Restrict Services

You can change the Visibility and Access restrictions on any service using the new [Restrict] attribute.
Visibility affects whether or not the service shows up on the public `/metadata` pages, whilst access restrictions limits the accessibility of your services. 

E.g. You can specify a Service should only be available locally with:

    [Restrict(LocalhostOnly = true)]
    public class LocalAdmin { }

Which ensures access to this service is only allowed from localhost clients and the details of this service will only be visible on `/metadata` pages that are viewed locally.

This alias is equivalent to the more Granular form of specifying individual EndpointAttributes, e.g:

    [Restrict(AccessTo = EndpointAttributes.Localhost, VisibilityTo = EndpointAttributes.Localhost)]
    public class LocalAdmin { }

There are more aliases available for common use-cases, E.g to only show this on internally viewed `/metadata` pages, do:

    [Restrict(VisibleInternalOnly = true)]
    public class InternalAdmin { }

Services can be restricted on any EndpointAttribute, e.g. to ensure this service is only called by XML clients, do:

    [Restrict(EndpointAttributes.Xml)]
    public class XmlOnly { }

Likewise you can add any combination of Endpoint Attributes together, E.g. this restricts access to service to Internal JSON clients only:

    [Restrict(EndpointAttributes.InternalNetworkAccess | EndpointAttributes.Json)]
    public class JsonInternalOnly { }

It also supports multiple restriction scenarios, E.g. This service is only accessible by **internal JSON** clients or **External XML** clients:

    [Restrict(
        EndpointAttributes.InternalNetworkAccess | EndpointAttributes.Json,
        EndpointAttributes.External | EndpointAttributes.Xml)]
    public class JsonInternalOrXmlExternalOnly { }
