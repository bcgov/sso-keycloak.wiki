<br>
We are in a transition, please visit us here https://bcgov.github.io/sso-docs/category/integrating-your-application

The section below will be deleted before December 31 2023

## Table of Contents
- [Introduction to key concepts and terms (newbie guide)](#Introduction-to-key-concepts-and-terms)
- [Openshift Clusters](#openshift-clusters)
  - [RedHat SSO Version](#redhat-sso-version)
- [Environments and Accounts](#Environments-and-accounts)
  - [IDIR & GitHub Accounts](https://github.com/bcgov/sso-keycloak/wiki/Using-Your-SSO-Client#idir--github-accounts)
  - [BCeID Accounts](#bceid-accounts)
- [Technical Details](#technical-details)
  - [OIDC Setup and Keycloak's Authentication Flow](#oidc-setup-and-keycloaks-authentication-flow)
  - [Confidential vs Private Client](#confidential-vs-private-client)
  - [Using PKCE](#using-pkce)
  - [Select a Usecase](#usecases)
- [Setting Up your Redirect URIs](#setting-up-your-redirect-uris)
  - [Specifying redirect uris are important](#specifying-redirect-uris-are-important)
  - [Valid Redirect URIs](#valid-redirect-uris)
  - [Public Clients and Web Origins](#public-clients-and-web-origins)
- [Setting Up your Keycloak Client](#setting-up-your-keycloak-client)
  - [Installation JSON](#installation-json)
  - [Connecting to Keycloak using an adapter](#connecting-to-keycloak-using-an-adapter)
  - [Connecting without an adapter](#connecting-without-an-adapter)
  - [Specifying an IDP to bypass the Keycloak login page](#specifying-an-idp-to-bypass-the-keycloak-login-page)
  - [A few notes on security](#a-few-notes-on-security)
  - [A note on redirect URIs](#a-note-on-redirect-uris)
  - [Advanced/Additional Settings](#advanced-settings)
- [CSS Account API](#css-api)
- [Dos and Don'ts](#dos-and-donts)
  - [Do Not Call the KeyCloak API on Every Request](#do-not-call-the-keycloak-api-on-every-request)
  - [Do Not Load Test in Production](#do-not-load-test-in-production)
  - [Do Protect the Client Secret (Confidential Client Only)](#do-protect-the-client-secret-confidential-client-only)
  - [Do Carefully Manage Your List of Valid Redirect URIs](#do-carefully-manage-your-list-of-valid-redirect-uris)
  - [Do Skip the KeyCloak Login Page](#do-skip-the-keycloak-login-page)
  - [Do Validate the IDP in the JWT](#do-validate-the-idp-in-the-jwt)

---
### Introduction to key concepts and terms

Visit our [discussions page](https://github.com/bcgov/sso-keycloak/discussions/136) to understand key concepts and terms as you make use of our Self Service application to integrate your digital application with a with BC government approved login option.

### Openshift Clusters
In mid 2022, we moved our keycloak instance from the Platform Services **Silver Openshift cluster** to their **Gold Openshift cluster**. As of June 15, 2023, all of our services will live in Gold.

As part of the [Private Cloud Platform Openshift community](https://cloud.gov.bc.ca/private-cloud/) our service sits in the Gold Cluster which enables us to ensure our service is up 24/7. [Check out our up-to-date system health](https://uptime.com/s/bcgov-sso-gold) 

#### Redhat SSO Version

Gold Current Version:  7.6.1.GA

decommissioned - Silver Current Version: 7.4.9.GA


For Red Hat SSO & Keycloak version information, please see this link: https://access.redhat.com/articles/2342881


### Environments and Accounts

You will have a Pathfinder SSO client in each of the DEV, TEST and PROD servers. Assuming you have a DEV, TEST, and PROD environments for your application, this should give you the decoupling you need to set up each environment up with its own login context. 

##### IDIR & GitHub Accounts

For IDIR and GitHub, your users will use "real" credentials in all three environments. 

##### BCeID Accounts


**With our GOLD Service** - please ensure you have BCeID accounts mapped to the correct BCeID environment listed below. For questions on test accounts, please reach out to our IDIM partners at idim.consulting@gov.bc.ca or visit [BC Gov Stack Overflow](https://stackoverflow.developer.gov.bc.ca/questions/704)

| SSO CSS APP GOLD        | BCeID Env           | Visual Clue          |
| ------------- |:-------------:| :-----: |
| DEV     | BCeID DEV| ![image](https://user-images.githubusercontent.com/56739669/182436774-ec4f6853-9bb7-4ad7-bc2d-3422e3b8e1f3.png) |
| TEST      | BCeID TEST       |   ![image](https://user-images.githubusercontent.com/56739669/182436317-68624f41-3889-4127-9440-20d7ec09da48.png) |
| PROD | BCeID PROD      |    ![image](https://user-images.githubusercontent.com/56739669/182436489-5e66b419-d3ad-4f33-b38b-92b6db6dd467.png) |



** Note : If you want to point other instances of your application to your clients (such as ephemeral instances that are spun up for pull request validation or something), feel free to use DEV and TEST (but you will have to have valid redirect URIs configured for those instances).

### Technical Details

##### OIDC Setup and Keycloak's Authentication Flow

All clients of Pathfinder SSO will use _Authorization Code Flow_. This is the modern, recommended OIDC setup for web applications and mobile applications.

##### Confidential vs Public Client
