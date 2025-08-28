## Why is SLAC implementing this change in authentication?

To bring SLAC in alignment with the [Department of Energy’s Zero Trust Architecture](https://it.slac.stanford.edu/projects/zero-trust-architecture-initiative) initiative, SLAC is expediting efforts to augment the security of its Confluence, Jira, and other research-specific applications.

## When will we be required to use federated login at SLAC?

Starting at 6a Pacific, Monday, November 4, 2024. 

## What if I do not have a SLAC-recognized federated identity?

In this case, you will be directed to apply for a SLAC Guest Account.

## Can I use my NERSC credentials to do federated login at SLAC?

No, NERSC credentials are not an acceptable federated identity.

## I have credentials from more than one institution, can I use any of them to do federated login at SLAC?

If you have SLAC credentials (a SLAC Windows Single Sign On account), you need to use those to do SLAC federated login. SLAC will only allow you to register one set of credentials.  If you do not have SLAC credentials you can register any **SLAC-recognized** federated identity you have access to.  Once you register those credentials with SLAC during this transition, you will need to continue using those same credentials any time you need to authenticate to for SLAC Confluence and/or PubDB. 

## I am changing institutions, what should I do?

If you will be losing the credentials associated with your old institution and your registered those credentials with SLAC for federated login, there are steps you can take.  
If you already lost your old credentials, please see the next FAQ.
If you still have your old credentials AND have your new institutional credentials which as recognized by SLAC, you can link your existing identity at SLAC with your new credentials.


## What if I change institutions and I lose the credentials I registered with SLAC for federated login?

Please reach out on Slack #desc-help or send email to [lsst-desc-help@slac.stanford.edu](mailto:lsst-desc-help@slac.stanford.edu).

## My institution is interested in becoming federated, what should I do?

SLAC is not in a position to guide you through the process of registering your institution, but we invite you to refer to the [Research and Education FEDerations (REFEDS)](https://refeds.org/federations) website which lists the Federation contacts for many jurisdictions around the world. 

## I have a SLAC Unix account - why can't I just use that, why do I need a SLAC Windows Single Sign On (SSO) Account?

Some DESC members have SLAC Unix accounts, particularly those who are working directly with Rubin.  If you do not know if you have a SLAC Unix account, then you probably do not.

For those of you who have SLAC Unix accounts:
SLAC is in transition.  The SLAC Unix and Windows accounts are completely separate. SLAC Unix accounts will ultimately be removed and those of us with authorization to use SLAC computing resources will use the SLAC (Windows) SSO accounts to access all SLAC resources.  One of the steps to that end includes this transition to require SLAC Windows SSO accounts to access SLAC web applications like SLAC Confluence and PubDB.

## Anything I can do to help with during this transition?

Thanks for asking!  There are a number of things you can do:
* If you have successfully navigated the process of either registering your federated identity, please consider reaching out to local colleagues at your institution to see if they need any help. 
* If you see some common failure modes or find that your particular institution is not "federated", please list all the DESC members at your site that are impacted and reach out on Slack #desc-help or via email to lsst-desc-help@slac.stanford.edu.

## Any additional resources?

[SLAC Identity and Access Management webpage](https://it.slac.stanford.edu/projects/identity-and-access-management-iam)

