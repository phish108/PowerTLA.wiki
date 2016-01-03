**PowerTLA** is a lightweigt REST-service extension to the PHP-based
LMS ILIAS and Moodle. **PowerTLA** abstracts the LMS's system API and
exposes unified services. This enables developers of other PHP-based
systems to build on the service abstration of **PowerTLA** and provide
standard services to external parties.

PowerTLA provides four key components.

1. A content broker
2. An XAPI-based learning record store (LRS)
3. A identiy provider
4. A remote service discovery (RSD)

The content broker provides standard-based interfaces to different
types of content in the LMS content management component. The **PowerTLA**
content broker does not include any special selection intelligence for
the users' content but abstracts the access control of the learning
management system.

Note: Presently, **PowerTLA** only supports question pools.

The learning record store integrates the XAPI protocol directly into
the LMS. Different to other LRS solutions, the **PowerTLA** LRS is part of
the LMS and can use the same Access Control logic as any other part of
the LMS. This allows to deeply integrate the LRS functions into a
course design without knowledge about the system internals of the
underpinning LMS.

The identity provider component provides a service authorisation based
on OAuth and a learner profile service. The service authorisation is
responsible for identifying the identiy of an agent and will provide
system administrators with means to limit the access to the system to
selected services and tools. The learner profile service provides an
annonymised interface for learner information. This allows to
anonymize actor information within the LRS' activity records by
linking to profile information. External LRS have then the ability to
work with unique agents, while personal information are secured by the
IDP, which exposes the personal information given the privileges set
in the LMS' role definitions or access control rules.

The remote service discovery (RSD) exposes the service URLs together
with the related protocols. This allows remote tools, apps, or
services to identify whether the LMS offers all protocols needed for
working properly. The RSD is also a great way to distribute the load
of different services into different servers.