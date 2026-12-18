### Scenario

In your role as a newly appointed junior cloud security analyst at Cymbal Bank, **one of your critical responsibilities includes identifying and mitigating threats and vulnerabilities in a timely and effective manner**. Your team lead, Chloe, **has approached you with a report that highlights security concerns on the company network**. Specifically, they have recently discovered that there is a Cloud Storage bucket within the organization that contains sensitive documents and is incorrectly configured. **You’ll need to correctly configure the bucket and verify that the issues have been resolved**.

Here’s how you'll do this task: **First**, you’ll use the Security Command Center to identify and verify the security threats. **Then**, you’ll remediate the high and medium risk issues. **Finally**, you’ll run a compliance report to verify that the remediation has been successful.

## Task 1. Identify the vulnerabilities with Security Command Center (SCC)

In this task, you’ll use the Security Command Centre (SCC) to check the compliance status of your project, and identify the high and medium risk vulnerabilities that need to be remediated.

1. In the Google Cloud console, from the **Navigation menu** (![Navigation Menu icon](https://cdn.qwiklabs.com/tkgw1TDgj4Q%2BYKQUW4jUFd0O5OEKlUMBRYbhlCrF0WY%3D)), select **Security** > **Overview**. The Security Command Center Overview page opens.
2. In the **Security Command Center** menu, click **Vulnerabilities**. The Vulnerabilities page opens.

There are many active vulnerabilities listed. You can use the filter to search for the specified findings using the **Module ID**. You will focus on the following active findings listed for your storage bucket:

- **Public bucket ACL (PUBLIC_BUCKET_ACL)**: This entry indicates that there is an Access Control List (ACL) entry for the storage bucket that is publicly accessible which means that anyone on the internet can read files stored in the bucket. This is a high-risk security vulnerability that needs to be prioritized for remediation.
    
- **Bucket policy only disabled (BUCKET_POLICY_ONLY_DISABLED)**: This entry indicates that uniform bucket-level permissions are not enabled on a bucket. Uniform bucket-level access provides a way to control who can access Cloud Storage buckets and objects, simplifying how you grant access to your Cloud Storage resources. This is a medium-risk vulnerability that must also be remediated.
    
- **Bucket logging disabled (BUCKET_LOGGING_DISABLED)**: This entry indicates that there is a storage bucket that does not have logging enabled. This is a low-risk vulnerability that you are not required to remediate in this scenario.
    

_**Note:** If the **Public bucket ACL** or **Bucket policy only disabled** are not listed or don't display any active findings, you may have to wait a few minutes and refresh. Wait until these vulnerabilities display active findings before continuing._

**Next**, run a compliance report that confirms the vulnerability issues.

3. In the **Security Command Center** menu, click **Compliance**. The Compliance page opens.
4. In the **Google Cloud compliance standards** section, click **View details** in the **CIS Google Cloud Platform Foundation 2.0** tile. The CIS Google Cloud Platform Foundation 2.0 report opens.
5. Click on the **Findings** column to sort the findings and display the active findings at the top of the list.

Which of the following rules in the report have active findings for the Cloud Storage bucket? Select all that apply.

Bucket policy only should be Enabled

VMs should not be assigned public IP addresses

Firewall rules should not allow connections from all IP addresses on TCP or SCTP port 22

Cloud Storage buckets should not be anonymously or publicly accessible

## Task 2. Remediate the security vulnerabilities

In this task, you’ll remediate the security vulnerabilities identified in the previous task. Then, you’ll check the security status of the Cloud Storage bucket in the report to confirm that the issues have been remediated.

1. In the Google Cloud console, from the **Navigation menu** (![Navigation Menu icon](https://cdn.qwiklabs.com/tkgw1TDgj4Q%2BYKQUW4jUFd0O5OEKlUMBRYbhlCrF0WY%3D)), select **Cloud Storage** > **Buckets**.
2. Under the **Filter** section, click the **Name** link of the bucket for your project (`BUCKET_NAME`). The Bucket details page opens.
3. Click the **Permissions** tab. The **Permissions** section lists all the permissions provided for the bucket.

**First,** remove the public access to the Cloud Storage bucket.

4. Under the **Permissions** section, click the **View by Roles** tab.
5. Expand the **Storage Object Viewer** role and select the checkbox for **allUsers.**
6. Click **Remove Access**.
7. A pop-up will appear asking you to confirm the access removal. Ensure **Remove allUsers from the role Storage Object Viewer on this resource** is selected and click **Remove**.

**Next**, switch the access control to uniform. This will enforce a single (uniform) set of permissions for the bucket and its objects.

8. On the **Access control** tile, click **Switch to uniform**.
9. On the **Edit access control** dialog, select **Uniform**.
10. Click **Save**.

**Finally**, run a compliance report to confirm that the vulnerability issues have been remediated.

11. In the Google Cloud console, from the **Navigation menu** (![Navigation Menu icon](https://cdn.qwiklabs.com/tkgw1TDgj4Q%2BYKQUW4jUFd0O5OEKlUMBRYbhlCrF0WY%3D)), select **Security** > **Compliance**.
12. In the **CIS Google Cloud Platform Foundation 2.0** tile, and click **View details** to view the report again.

The number of active findings for the **Cloud Storage buckets should not be anonymously or publicly accessible** and **Bucket policy only should be Enabled** rules should now be **0**. This indicates that the **Public bucket ACL** and **Bucket policy only disabled** vulnerabilities for the Cloud Storage bucket have been remediated.

_**Note:** If the active findings for the **Public bucket ACL** or **Bucket policy only disabled** don't display as **0** (zero) after you have successfully remediated the vulnerabilities, you may have to wait a few minutes and refresh._

Click **Check my progress** to verify that you have completed this task correctly.

Remediate the security vulnerabilities

## Conclusion

Great work!

Throughout this lab, you have gained practical experience in identifying and prioritizing threats using the Security Command Center. You also remediated the vulnerabilities identified for your project, and generated a report to confirm that the vulnerabilities have been remediated.

By remediating the vulnerabilities and ensuring the compliance status of the Cloud Storage bucket, you’ve helped your organization to prevent data breaches, unauthorized access, and data loss.

<hr>

<h3>Resolution</h3>

First click Security:

![[Pasted image 20260616163709.png]]

Then in Security select Overview, which will lead to this page:

![[Pasted image 20260616163716.png]]

Here select in the Dropdown menu the Vulnerabilities section:

![[Pasted image 20260616163642.png]]

Apparently they've uploaded some sections, so I need to click on **Go to legacy page**:

![[Pasted image 20260616163919.png]]
### Task 1 Creating a compliance report

First I arrived to the Overvies legacy Vulneraibility page, beacuase it seems like they've updated the sections

![[Pasted image 20260616161932.png]]

Once there I review all the Vulnerabilities, then check the vulnerabilities the Lab told me to focus on, which were these:

- **Public bucket ACL (PUBLIC_BUCKET_ACL)**: This entry indicates that there is an Access Control List (ACL) entry for the storage bucket that is publicly accessible which means that anyone on the internet can read files stored in the bucket. This is a high-risk security vulnerability that needs to be prioritized for remediation.

- **Bucket policy only disabled (BUCKET_POLICY_ONLY_DISABLED)**: This entry indicates that uniform bucket-level permissions are not enabled on a bucket. Uniform bucket-level access provides a way to control who can access Cloud Storage buckets and objects, simplifying how you grant access to your Cloud Storage resources. This is a medium-risk vulnerability that must also be remediated.

- **Bucket logging disabled (BUCKET_LOGGING_DISABLED)**: This entry indicates that there is a storage bucket that does not have logging enabled. This is a low-risk vulnerability that you are not required to remediate in this scenario.

Being those the first and the third vulnerabilities there: 
#### First vulnerability: Public bucket ACL

When entering this vulnerability I found this page:

![[Pasted image 20260616162127.png]]

The first thing I do is checking the information available, like the level of Severity, the Category and any information useful for the report as could be Finding class. After getting all of that info, I place it in my compliance report, then head for the next vulnerability.
#### Second vulnerability: Bucket policy only disabled

For this part I do the same, first review all the information displayed, then place it in the compliance report:

![[Pasted image 20261029212534.png]]
#### Third vulnerability: Bucket logging disabled

This is the last vulnerability that I found:

![[Pasted image 20261029210915.png]]

##### Compliance report result (Link: https://docs.google.com/spreadsheets/d/1S9g1eopnHS5FYuSIS_pe7XoMIVDQhCtSaTmLvtB00sM/edit?usp=sharing)

![[Pasted image 20260616164709.png]]

## Task 2. Remediate the security vulnerabilities

Now hover **Security** and go to **Buckets** 

![[Pasted image 20261029213840.png]]

Then it took me here:
![[Pasted image 20261029213938.png]]

I then clicked in the bucket named after my user and it took me here:

![[Pasted image 20261029214241.png]]

After that I followed the instructions given to me:

Click the **Permissions** tab. The **Permissions** section lists all the permissions provided for the bucket. 

![[Pasted image 20261029215051.png]]

1. **First,** remove the public access to the Cloud Storage bucket.

![[Pasted image 20261029215244.png]]

2. Under the **Permissions** section, click the **View by Roles** tab.

![[Pasted image 20261029215308.png]]

2. Expand the **Storage Object Viewer** role and select the checkbox for **allUsers.**
3. Click **Remove Access**.
4. A pop-up will appear asking you to confirm the access removal. Ensure **Remove allUsers from the role Storage Object Viewer on this resource** is selected and click **Remove**.

![[Pasted image 20261029215412.png]]

**Next**, switch the access control to uniform. This will enforce a single (uniform) set of permissions for the bucket and its objects.

5. On the **Access control** tile, click **Switch to uniform**.

![[Pasted image 20261029215459.png]]

2. On the **Edit access control** dialog, select **Uniform**.
3. Click **Save**.

**Finally**, run a compliance report to confirm that the vulnerability issues have been remediated.

11. In the Google Cloud console, from the **Navigation menu** (![Navigation Menu icon](https://cdn.qwiklabs.com/tkgw1TDgj4Q%2BYKQUW4jUFd0O5OEKlUMBRYbhlCrF0WY%3D)), select **Security** > **Compliance**.
12. In the **CIS Google Cloud Platform Foundation 2.0** tile, and click **View details** to view the report again:

![[Pasted image 20260616165031.png]]

According to the Lab description: "In the **Google Cloud compliance standards** section, click **View details** in the **CIS Google Cloud Platform Foundation 2.0** tile. The CIS Google Cloud Platform Foundation 2.0 report opens.". Which is what I need to do now.

After scrolling a bit I have found CIS Google Cloud Platform Foundation 2.0, then I click view details.

![[Pasted image 20260616165132.png]]

After clicking view details, this appear:

![[Pasted image 20260616165241.png]]
![[Pasted image 20260616170542.png]]

What I need to do according to the description: "Click on the **Findings** column to sort the findings and display the active findings at the top of the list". Not to click in the Findings section of the Navbar.

After clicking in the Findings column, all of these controls that are non-compliant: 

![[Pasted image 20260616170809.png]]