A person famously coined the phrase, “A stitch in time, saves nine.”

00:04The meaning of this phrase is when you deal with a situation right away, it saves you time later.

00:08This is true in cloud security as much as in life.

00:09In this video, we’ll explore Organization Policy Service, Google Cloud’s tool for managing organization policies.

00:15As a cloud security professional, Organization Policy Service gives you centralized control over organization policies throughout your resource hierarchy.

00:22And it lets you choose resource configurations to allow and enforce in your cloud environment.

00:28When organizational policies are well defined, teams can work with confidence, knowing they’re in compliance with laws, best practices, and the organization’s information security policy.

00:39Organizational policies apply to newly created organization, project, and folder resource hierarchy nodes.

00:44So, resources automatically contribute to your organization’s scalability.

00:49Whether you create a few dozen or a few thousand new resources, they’ll all follow the organizational policies in place.

00:55You can get all the permissions needed to set constraints using Organization Policy Service by asking your administrator to grant you the Organization Policy Administrator role.

01:04You may also be able to achieve the permissions you need using custom roles.

01:09Once you have the required permissions, you’ll be able to create, modify, and delete constraints.

01:14A constraint is a restriction against a Google Cloud service, or a list of services.

01:18You can think of a constraint as a blueprint that defines what behaviors are controlled.

01:22Once you apply a constraint to an organization, folder, or project, the Google Cloud service mapped to the constraint will enforce the restrictions you’ve configured.

01:30Let’s explore some constraints you can configure using Organization Policy Service.

01:34The domain-restricted sharing constraint limits the set of identities that can be used in identity and access management, or IAM Policies.

01:43You can use this constraint to limit resource sharing to a specific Google domain or set of domains.

01:48Several constraints can be used to limit the use of IAM service accounts in your cloud environment.

01:54You can use the disable automatic role grants to default service accounts constraint to keep default service accounts from automatically receiving the editor role.

02:03Other constraints that can help keep service accounts secure include disable service account, or SA, key creation, disable SA key upload, or limit lifetime of service account keys.

02:16Making sure your organization policies surrounding service accounts are configured properly helps your organization follow the principle of least privilege by making sure accounts have only the access they need.

02:27You can use the restrict resource locations constraint to set a list of physical locations where you will create new resources.

02:35Permitted resource locations can include multi-regions and zones.

02:40Multi-region locations examples are the USA and Europe, because they have more than one region, like specific cities or states.

02:47Regions contain zones, which are independent failure domains.

02:51For example, you may work at an organization that falls under data residency requirements.

02:55You can use a list constraint to specify the set of locations where cloud resources can be created, and data can be stored.

03:01If someone in your organization attempts to create a resource in a location that isn’t on the

03:05list, they’ll get an error, the resource will not be created, and the attempt will be logged.

03:10You can use Organization Policy Service to view all enforced policies, and to edit policies after creating them.

03:16It’s a good idea to review and evaluate your organization policies regularly, and update them if needed, so they align with your organization’s goals and structure.

03:24Organization Policy Service helps your organization address potential cloud security problems before they occur.

03:30Remember, putting the effort in now can help save you time later and keep your data secure.

03:36Who doesn’t want that?