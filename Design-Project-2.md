## Goals and Milestones

For the second sprint, I wanted to do a few things. While ZAP is a good tool, I wanted to experiment with the other options for this project, namely Burp Suite. Additionally, I wanted to begin working on a framework/set of standards to use for this project. 

Kanban Board [here](https://github.com/users/mbraylyan/projects/1/views/1)

### Meeting with Instructor Notes

- Automate process as much as possible
- Talk with LaKysha and get her advice on how to best proceed
- If continuing to use ZAP, contexts are extremely important for scanning a network properly
- Definitely schedule the Proof of Concept report on a different vulnerable target to test workflow and methodology
- Plan to have a workable product around weeks 4/5 of the Spring Semester, and to spend at least a week preparing the Proof of Concept Report before putting this in action against a real target
- Potential cooperation with Longo as our projects are fairly similar with similar scope
- Create workflow documentation

### Milestones

* Experiment with the Burp Suite free trial, testing its web scanner against an [intentionally vulnerable WebApp](https://github.com/digininja/DVWA)
* Start working on a framework/standards
* Workflow Mapping

## Documentation

* I tested Burp Suite out scanning my DVWA installation, and generated 2 reports that can be found [here](https://github.com/mbraylyan/CC410/tree/main/Mock%20Reports). The reports need to be downloaded to be viewed properly. 
* Comparatively, Burp Scanner is both easier to use, easier to parse for information, and seemingly more effective at noticing vulnerabilities. I would absolutely advise using Burp Scanner over ZAP. ZAP is effective, but not as effective as Burp Scanner.
* Regarding a possible framework/standards, Burp can currently output reports set to the PCI DSS, which is the Payment Card Industry Data Security Standard, and the OWASP Top 10:2021, which is the most recent version of this. However, adding more natively compatible frameworks such as the OWASP ASVS and NIST are planned for the future. 
* The OWASP Top 10:2021 is the only really valuable format to this project currently natively supported by Burp Scanner, and it unfortunately does not quite cover everything. This factor, combined with the current procedure for creating Nessus Vulnerability Scan reports, which just use the raw data obtained through scans without comparison to a framework or standard, makes it seem like the best way to convey this information to a client lies in this same methodology. Going forward, I think using the [ASVS Level 1 or 2 standards](https://owasp-aasvs.readthedocs.io/en/latest/index.html) is the most valuable comparable framework, however I'm not sure what the best way to integrate it is. 
* 

### Outcomes


## To Do


* Creation/adoption of guidelines/standards
* Creation of report templates
* Potential automation of templates?
* Amend LC Risk Assessment Kickoff meeting information requirements to include information relevant to WebApp scanning (do you have a WebApp we should scan, etc)
* Proof of concept report following the defined processes before doing this in a real environment