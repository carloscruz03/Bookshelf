1. Creating a backup applies to Protect (PR) and using it to Recover(RC)
2. Governance (GV) defines as applying the controls
3. Check an alert is Detect (DT)
4. We Identify the actives to see what controls we need to apply and what risks we can accept
5. The controls will fail at the time of an auditory if the users use and install applications that exists outside of the organization's permissions.
6. If an startup has two server, we may not need to get a PCI certification only but a cheaper recommendation. Unless it requires it. 
7. A "secure system" stops being secure if nobody maintains it. Four actions always repeat: 
	Patch: Rectify known software failures. It has five steps:
		1. Identify
		2. Prioritize
		3. Obtain
		4. Install
		5. Verify
		There are many types, for example: 
			Rutinary: The system automatically creates a backup of the system. 
			Emergency: If a vulnerability has been exploited, we patch the 
	Backups: We need to have copies to recover. 
	Logs: Leave traces so we can get to where the failure exist.  Logs can help us identify suspicious behavior, what was changed, who changed what and how or even investigate who accessed a client's data, how he did it and why it happened. **Logs must checked and shouldn't be deleted**.
	Secure configuration: We must make an installation with the things we will use, for example in a Minimum installation you must identify what function's, it install things that we won't use.
8. Emergencies change the security plan. Emergencies become the priority, so there is a new plan for them.
9. Backups must be tested. Tested backups are functional, and if it can restore is correct. Backups should be done starting from how many information the organization can afford to lose. We store them outside of the principal network. We store everything the organization can't loose like DB, receipts or emails.
10. We must apply the 3,2,1 principle: 3 backups, 2 types of storage(a tape or an hdd or cloud) and one outside the organization's building. 
11. To protect a network we segmentate the network in different areas: a network for the cameras, for the light bulb, for the tv, for the devices, etc.
12. There are four ways to deal with a vulnerable software:
	1. Accept. Leave the risk as it is.
	2. Mitigate
	3. Transfer
	4. Avoid 
13. We must configure and delete what we won't use. To apply secure configuration we must:
	1. Leave system with the minimum necessary.
	2. Change accounts and password by default.
	3. Disactivate services and programs that aren't being used.
		**It's good to know that before doing all of this we must request the change, test it and register it. Then if everything worked out pass it to a real system. If not, roll back and leave the system as it was.**
	4. It's good to maintain the versions control.
14. There must be a companion for every physical task done.
15. A problem is a incident that has happened many times.
16. NIST SP 800-61 Rev. 3 has organized the response to incidents with six funcionatalities.
17. Before we prepare (Governance, identify and protect), meanwhile we response (detect, respond and recover) and after we get better (upgrade).

Create a program that recovers deleted data.
Protect memory