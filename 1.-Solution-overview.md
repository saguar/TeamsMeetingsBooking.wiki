# How the solution works:
* This solution allows you to schedule a Microsoft Teams meeting between anonymous users without any license need
* The meeting is generated throught the Microsoft Graph APIs and the Azure function provides the meeting's url which can be embedded into a web element (button or link) or shared directly with the attendees

# Requirements:
* Microsoft Teams license (at least one)
* Azure AD tenant
* * Required for the User who orchestrates the generation of meetings
* Azure Subscription
* * Required to host the Azure Functions istance that handles the interaction for generating the meeting throught the Teams Graph-API