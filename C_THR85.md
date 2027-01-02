# C_THR85_2611 Revision Notes: SAP SuccessFactors Succession Management

The SAP Certified - SAP SuccessFactors Succession Management exam checks whether you can configure succession planning tools inside a live system. Because SAP runs C_THR85_2611 as a 3-hour System-Based Assessment, reading slide decks is not enough. You have to build nomination rules, set up Role-Based Permissions (RBP), configure the Succession Org Chart, and verify that Talent Search and Talent Pools pull the right employee records.

## Official exam facts

* **Exam Code:** C_THR85_2611 (base code C_THR85)
* **Product:** SAP SuccessFactors Succession Management
* **Format:** System-Based Assessment (1 activity)
* **Time Limit:** 3 hours (180 minutes)
* **Passing Score:** 58%
* **Next Planned Update:** Mid-June 2027
* **Provisioning Note:** Passing the exam validates your setup skills, but SAP only grants Provisioning access to registered SAP partner consultants, not customers or independent consultants.

## Official exam topic weights

Almost half of your score sits inside the Succession Org Chart, and another quarter sits inside Nomination Settings and Permissions. Split your lab time based on these official weights:

| Exam Topic Area | Weight | What You Actually Configure |
| :--- | :--- | :--- |
| **Configure the Succession Org Chart** | 41% - 50% | Position tile display, node icons, bench strength indicators, readiness ratings, display options, and lineage views. |
| **Configure Nomination Settings and Permissions** | 21% - 30% | Nomination methods (MDF Position-based vs. Role-Person), nomination approval workflows, target population rules, and RBP access for planners. |
| **Use the People Profile and Talent Search** | 11% - 20% | Talent flags (Risk of Loss, Impact of Loss, Reason for Leaving), background elements, Talent Cards, and Talent Search fields and filters. |
| **Configure Talent Pools** | 11% - 20% | MDF Talent Pool creation, pool attributes, nominee readiness tracking, and permission rules for who can view or nominate into each pool. |

## Quick XML reference for Talent Search and Matrix filters

Many candidates forget why a talent field shows up on the People Profile but refuses to appear as a search filter in Talent Search or the Matrix Grid. In the Succession Data Model, standard talent elements need the right picklist ID and filter flag:

```xml
<standard-element id="riskOfLoss" max-length="255" required="false" matrix-filter="true">
  <label>Risk of Loss</label>
  <picklist id="riskOfLoss"/>
</standard-element>
```

Keep an eye on three things when checking these fields during a live task:
1. Make sure the `picklist id` matches an active picklist in Picklist Center.
2. Confirm the field is granted read and write permissions under Role-Based Permissions (Employee Data).
3. Check Talent Search Settings in Admin Center to verify the field is actually enabled for search indexing.

## Hands-on revision checklist before test day

If you want to test your speed on real lab scenarios before sitting the 3-hour exam, review these [C_THR85_2611 Revision Notes](https://theexamquestions.com/course/c-thr85-sap-exam-questions) and run through each task below in a practice instance until you can complete it without guessing menu paths:

- [ ] Verify the active Nomination Method (MDF Position-based is the standard model for modern setups) and confirm how positions sync to the Succession Org Chart.
- [ ] Configure Role-Based Permissions so a succession planner can view, add, and approve nominees only for their assigned target population.
- [ ] Customize Org Chart XML and Admin Center display options to show readiness colors, TBH (To Be Hired) positions, and custom talent icons.
- [ ] Set up custom Talent Card fields so planners see performance ratings, potential scores, and Risk of Loss directly inside the org chart node.
- [ ] Enable searchable fields and background elements in Talent Search Settings, then run a live search to confirm results populate.
- [ ] Create an MDF Talent Pool, attach target roles or attributes, add nominees with readiness levels, and test pool-level RBP visibility.
- [ ] Configure 9-Box Matrix Grid Reports (Performance vs. Potential) and verify rating scale mappings so employees land in the right boxes.
- [ ] Import sample succession nominations using the Succession Data Import tool and verify the nominees appear cleanly on the target position.

## Common mistakes that break system tasks

* **Missing target population in RBP:** Giving a role "Succession Planning" permission does nothing if the target population excludes the positions or employees the planner needs to manage.
* **Forgetting MDF object security:** When using MDF Position-based nominations or MDF Talent Pools, remember to check both "Manage Succession" permissions and "Miscellaneous Permissions" for the underlying MDF objects.
* **Skipping the final visual check:** After editing Org Chart settings, Talent Search fields, or Matrix Grid scales, always proxy as a test planner and open the actual tool to verify the change worked for the end user.
