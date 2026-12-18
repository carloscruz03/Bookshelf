First I clicked in the Start Lab button

![[Pasted image 20260417161320.png]]

Then It took me to the Google Cloud HomePage 

![[Pasted image 20260417162838.png]]

Then

![[Pasted image 20260417162905.png]]

Finally

![[Pasted image 20260417161338.png]]

I then clicked the CMD logo next-after the gemini logo and it then took me to the Cloud Shell

![[Pasted image 20260417161407.png]]

Then I have to click Authorize to start using the Cloud Shell

![[Pasted image 20260417163011.png]]

Then entered the command: ```gcloud auth list``` 

Function: List the active account name

![[Pasted image 20260417163047.png]]

Then entered ```gcloud config list project``` 

Function: List the project ID with this command

![[Pasted image 20260417163132.png]]

Then entered: ```gcloud compute networks create labnet --subnet-mode=custom``` 

Function: This command is entered to create a network named #labnet. A network is a **Virtual Private Cloud (VPC)**. It is a virtual version of a physical network (including its own routing and firewalls) that exists within a **Google Cloud Project**. The physical network is the hardware infrastructure owned and operated by Google, in another words: The Physical Layer (Data Centers). 

The following breaks it down to help better understand the syntax:

- `gcloud` invokes the Cloud SDK `gcloud` command line tool.
- `compute` is one of the groups available in gcloud. It lets you create and configure Compute Engine resources and forms part of a nested hierarchy of command groups.
- `networks` is a subgroup of `compute` with its own specialized commands. It lets you list, create, and delete Compute Engine networks.
- `create` is the action to be executed on this group.
- `labnet` is the name of the network you're creating.
- `--subnet-mode=custom` is the flag that specifies the type of VPC you are creating, in this instance `custom`.

![[Pasted image 20260417163300.png]]

Then entered: 

```gcloud compute networks subnets create labnet-sub \--network labnet \--region europe-west1 \--range 10.0.0.0/28```

Function: This command creates a subnet , a subnet is a logical partition of the VPC network  (labnet). A Subnet is created to have isolated spaces from the original network to develop different task using the same resources. This isn't the same as a Subnet Mask, a Subnet Mask is a numerical filter (like `10.0.0.0/28`) that defines the size of the subnet and how many devices can fit inside it.

![[Pasted image 20260417163650.png]]

Then entered: ```gcloud compute networks list```

Function: This shows a list of all available networks

![[Pasted image 20260417163724.png]]

And finally entered: ```gcloud compute networks subnets list --network=labnet```

Function: This gives a list of all available subnets but filtering to show the subnet named labnet. Like if it was a SQL query: "SHOW * FROM NAMES WHERE name = 'Carlos' "

![[Pasted image 20260417163931.png]]