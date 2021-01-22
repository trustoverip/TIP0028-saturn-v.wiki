## Communications
All vendor peer communications should be handled via the Slack channel.

## Vendor Participation
Each vendor that participates in the Saturn-V Interoperability Testing effort **MUST** do the following:

1. **Submit a Vendor Profile PR**: Open an [issue](https://github.com/trustoverip/TIP0028-saturn-v/issues) that will ADD a vendor profile record to the [Stakeholders section of the Saturn V TIP](https://trustoverip.github.io/TIP0028-saturn-v/).
2. **Add Vendor Setup Instructions**: Create an issue with the instructions necessary for peer vendors to test against your software, and we will add it to this wiki page. We will also add you as a contributor to this repo so that you can keep the wiki up-to-date and contribute in other ways.

## Vendor Setup Instructions

### Vendor Template (add your product using this template)
* Mobile holder app
* Issuer / verifier app
* Problem reporting process
* Notes


### Evernym
* Mobile app access
   * [demo site with links to downloads](https://connect.me/)
* Issuer / verifier access
   * [Documentation](https://github.com/evernym/verity-sdk)
   * [Sign-up](https://www.evernym.com/sandbox/)
* Problem reporting process
   * Preferred approach is the "Sandbox support"
   * Can escalate issues to [Richard Esplin](mailto:richard.esplin@evernym.com) 
* Notes
   * Verity Sandbox defaults to Sovrin StagingNet.
   * Connect.Me defaults to Sovrin MainNet, but during installation there is a toggle switch at the bottom of the screen for switching to Sovrin StagingNet.

### IBM
* Mobile app access
   * [Developer Documentation](https://doc.ibmsecurity.verify-creds.com/)
   * [Account Registration](https://doc.ibmsecurity.verify-creds.com/prepare/register/) which will send an email with info about the mobile app
   * Request Agent Invitation code by contacting [support](mailto:tbd@ibm.com) 
* Issuer / verifier access
   * [Account Registration](https://doc.ibmsecurity.verify-creds.com/prepare/register/)
   * [Developer Tutorial to learn APIs](https://doc.ibmsecurity.verify-creds.com/develop/overview/)
   * Request Agent Invitation code by contacting [support](mailto:tbd@ibm.com) 

### LISSI
* Mobile app access
   * [Lissi Wallet](https://lissi.id/mobile)
* Issuer / verifier app access
   * Currently unavailable

### esatus
* Mobile app access
   * [iOS](https://apps.apple.com/de/app/esatus-wallet/id1496769057)
   * [Android](https://play.google.com/store/apps/details?id=com.esatus.wallet&hl=en_US)
* Issuer / verifier app access
   * Currently unavailable

### idRamp
* Mobile app access
   * [iOS](https://apps.apple.com/us/app/passport-by-idramp/id1509794221?mt=8)
   * [Android](https://play.google.com/store/apps/details?id=com.idramp.passport&hl=en_US)
* Issuer / verifier app access
   * [API demo for testing](https://simpledemo.idramp.com/)

### iGrant.io (TDA team)
* Mobile app access
   * [Developer Documentation](https://docs.igrant.io/ssi/ssi-ama) (release end of January, only documentation)
   * Registration (not open yet)
* Issuer / verifier app access
   * [Developer Tutorial](https://docs.igrant.io/ssi/ssi-apg)
   * Registration performed with SovrinStaging
* Reporting issues
   * Contact [ssi@igrant.io](mailto:ssi@igrant.io) or `@Jan Lindquiston` on Slack channel