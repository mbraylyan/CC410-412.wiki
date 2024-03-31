## Deliverable Statement

The goal of this sprint is to be in a position to begin working on the proof-of-concept report using Burp Suite and OWASP JuiceShop. I believe it is possible to actually end this sprint with the report well underway, but that depends on scheduling and the assumption that unexpected challenges don't occur en masse.

## Objectives

* Acquire Burp Suite Credentials - DONE
    * Had to obtain these from Ryan, was done at the beginning of the sprint
* Install Burp Suite on NUC - DONE
    * Done over break, quick process. The Burp Suite Professional installation is super simple, and really easy to follow
* Prepare OWASP JuiceShop Dummy Target - DONE
    * Done 3/12/24. The setup for this was super easy, I hosted it from a AWS EC2 machine, and the [OWASP JuiceShop Github](https://github.com/juice-shop/juice-shop?tab=readme-ov-file#amazon-ec2-instance) has a super simple guide. 
* Create Report Template - IN PROGRESS
    * The template is based off of our current Network Vulnerability scan template, and is a modified version of that. At the time of writing this, it's basically done. I'm waiting on the Appliance to get back to the LC, to install a plugin for Burp (I want to see how the actual output differs before finishing the last bit concretely). I don't particularly feel comfortable doing that when its plugged into another network, because it isn't professional. The appliance should hopefully be back this week, if not, I'll get permission from Will/Zoltan to install it abroad.
* ASVS Connection - DROPPED
    * I was planning on maybe making a matrix with XML, to manually map controls. I recently learned that there's a Burp Scanner plugin that automatically converts CWEs detected by Burp Scanner into CVSSv3 and CVSSv2 scores. I think this is a slightly better fit, because it's both a widely used standard, and is the same standard that our Vulnerability Report uses. 
* Report in Progress - KIND-OF STARTED?
    * This is like half started, I have the scan for my dummy target done and exported, but I still need to set that plugin up, so I may end up redoing the scan. Depends on what the needs of the plugin actually are.
* Create Learning Materials - NOT STARTED
    * This was a stretch goal for this sprint to begin with, so it's not too surprising that I didn't get here. Unfortunate, but not entirely surprising.

[**Kanban Board**](https://github.com/users/mbraylyan/projects/4)

### Meeting Notes
* SEND EMAILS TO JOE EASTMAN ON FRIDAY THIS WEEK AND NEXT WEEK, TALK ABOUT PROGRESS, KANBAN, ETC
* ASVS Integration, experiment with the XML output from Burp Suite, see if it can be easily reformatted into something more ideal (manually first, script it later. If there isn't a good way to do this, consider dropping this aspect. Burp Scanner already grades vulnerabilities, and while using ASVS would be good, it seems more like a ribbon than an essential component.)
* Get scan schedule from Zoltan, plan Burp Suite activity around that. As long as the NUC is plugged in, I can operate Burp from basically anywhere
* Learning/Training materials LAST, do the Proof-of-Concept report first!

