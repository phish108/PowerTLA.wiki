In short PowerTLA provides a unified and thus interoperable API to REST 
services following the concepts of the ADL Training and Learning Architecture.  

Both ILIAS and Moodle provide a REST-based service layer for exposing
external services to course designers, teachers and students. These
REST-Services expose many system functions to the knowledgable
developer, but they are tightly connected to the main system
architecture and are hardly documented. Furthermore, these services do
not share protocols or information models between different
systems. Consequently, a knowledgable developer is a person who has
very good knowledge of the internal operations of the LMS.

Different to the systems own services, **PowerTLA** provides services
on top of standards-based protocols and information
models.Furthermore, **PowerTLA** implements a service discovery that
makes it easier for client-side service discovery and lightweight
service integration without the need of setting-up strong ties between
your LMS and external services. This enables course designers and
instructors to use external tools such as mobile apps in their courses
without the need of contacting the system's administrators. This
overcomes a major barrier as found in the IMS LTI standard, which
requires system level service integration. With **PowerTLA** one can
create content-level service integration as easy as embedding a
YouTube Video into a course.

Content-level service integration is also the only way for integrating
interactive contents and apps that do not rely on dedicated
backend-services in the cloud. Instead such contents and apps would
directly interact with the underlying learning management
system. However, present service integration approaches rely on
system-level service integration of service backends. Consequently,
solutions without such backend can only integrate via the the LMS'
REST services. **PowerTLA** overcomes this problem by offering lightweight
service discovery and data exchange using state-of-the-art
web-technologies.
 