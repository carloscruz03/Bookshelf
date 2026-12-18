Dealing with sensitive information requires a strategic approach.

00:03As a cloud security professional, you may be responsible for securing sensitive data using the compliance framework or frameworks that apply to your organization.

00:11In this video, we’ll explore how you can use cloud tools to help manage risk.

00:15It’s important to call out our discussion in this course should not be considered legal advice.

00:21There are a few tools included in the Google Security Command Center, or SCC,that you can use to improve your organization’s security posture and compliance.

00:28For example, Risk Manager is a risk assessment and management service within Google Cloud SCC.

00:35Risk Manager integrates with security tools to help you coordinate your security efforts.

00:39It also generates risk reports that you can share with insurers as part of the cyber insurance purchase process.

00:46Risk Manager reports include information aggregated from SCC, Cloud Asset Inventory, and other sources.

00:53These reports align with the Center for Information Security, or CIS, Google Cloud Computing Foundations Benchmark.

01:00This benchmark is a set of secure configuration guidelines for Google Cloud environments.

01:05You can generate Risk Manager reports as needed, or schedule them to automatically generate every day, week, or month.

01:12Your organization can also use Risk Manager in the purchase process for cyber insurance, a type of insurance policy that helps cover expenses from cyberattacks or data breaches.

01:21Cyber insurance can help your organization recover from a cybersecurity-related disruption to its business operations.

01:26When it’s time for your organization to purchase cyber insurance, you can send Risk Manager reports directly

01:30to cyber insurance carriers that are part of the Risk Protection Program from the Google Cloud Console.

01:38Risk Manager reports give the insurer an accurate idea of how much risk your company faces, so you don’t buy too much, or too little coverage.

01:45Policy Analyzer is another security tool within SCC.

01:48Policy Analyzer reviews your identity and access management policies, or IAM.

01:53Policy Analyzer lets you know which users, service accounts, and domains can access which cloud resources, and helps you achieve least-privilege access.

02:02Policy Analyzer provides role-binding reports.

02:05Role-binding reports include sets of one or more members and identities, known as principals, who have a permission or role granted by the cloud security team.

02:14And, role bindings may include conditions, which determine whether to grant a request.

02:19To use Policy Analyzer you’ll need to create an analysis query.

02:23You can then search by one or more role binding characteristics using analysis query fields.

02:28These fields include principals, or whose access you want to check; access, including permissions and roles; the resources you want to check access to; and condition context.

02:39You’ll also need to specify the analysis scope, which includes the organization, project, or folder that you’ll analyze.

02:47Policy Analyzer will return all the role bindings within the scope that match your search.

02:52Policy Analyzer also lets you write analysis query results to BigQuery or Cloud Storage.

02:57Another cloud compliance tool, Assured Workloads, is a tool that manages the security and compliance of Google Cloud workloads.

03:03It offers predefined controls and configurations that meet the compliance requirements of regulated industries, like healthcare and government.

03:11Simply choose the compliance program that applies to your organization, and Assured Workloads will apply the controls you require.

03:17Assured Workloads also provides data residency controls at rest or in use.

03:22If your compliance obligations require you to store data in certain geographic locations, Assured Workloads automatically restricts data storage to the regions you designate.

03:31Assured Workloads’ personnel data access controls help make sure only authorized Google personnel can access your data.

03:39Authorized personnel can include people within the physical area of your compliance program, and who satisfy the required background checks.

03:46By default, Google Cloud provides encryption of data —at rest and in transit— using default encryption key management settings.

03:53Pro tip: You can use customer-managed encryption keys if you need more control over the keys to encrypt data at rest.

04:00You can also use these keys if your compliance requirements don’t allow you to take advantage of Google’s default encryption of data.

04:07Assured Workloads also provides monitoring and alerts to organization policy changes that break compliance.

04:13Assured Workloads can also work with multiple compliance programs for multinational organizations or others that fall under more than one compliance framework.

04:21Now that you’ve discovered the security posture tools within SCC, you’re well on your way to managing risks in Google Cloud environments.