**PowerTLA** addresses use cases related to light-weight system
integration. **PowerTLA** has been tested with two use cases, but more
use cases are envisioned and are prepared for rolling out.

### Use Case 1: App integration without specialised cloud services. ###

**PowerTLA** has been initially developed for linking mobile apps with
learning management systems without the need of additional cloud
services. The core idea of this use case is that specialised apps can
hook up with a LMS simply through standardized service APIs.

This use case is closely related mobile blended and seamless learning
scenarios, but it goes beyond the conventional IMS LTI use case by
avoiding the need of any additional infrastructure for the app itself.

The mobile app uses the LRS to synchronise the students' mobile
performance and the content broker for retrieving the content for the
mobile activities. The IDP is used for personalising the app's
content, while the app uses the RSD for determing the correct service
locations.

### Use Case 2: Interactive content ###

The second use case addresses enriching the LMS functions through
embedding client side functions as part of conventional HTML
content. This use case uses the LRS as a scratch pad to storing
student results and activities for later review or teacher centered
assessment. In this use case a client side javascript reads and writes
a user's portion of the LRS and uses the incoming data for
personalising the experience.

One tested example for this use case is a half open brainstorming
exercise, in which the studens need to perform a term brainstorming
and then use the generated and optional teacher generated terms in
order to associate these terms with predefined categories. The teacher
can use the results for assessing the students' performance or for
using the results as an input for the next lecture. Once the students
completed the brainstorming their results remain available to them.

The data within the LRS can be used for orchestrating other LMS
activities and provide input to the grading process.

### Use Case 3: Personalised content access through federated services ### 

This use case links services used by a user within a identity domain
of several institutions (such as Shibboleth). Client apps may request
the federated system for content brokers or LRS systems used by a
user. Client apps can aggregate and personalise the users' contents
across several institutions, while an individual user may limit which
sources are available for which app.