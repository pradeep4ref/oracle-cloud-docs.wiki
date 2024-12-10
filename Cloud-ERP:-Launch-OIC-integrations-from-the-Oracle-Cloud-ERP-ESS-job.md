There’s a straightforward and speedy way to initiate Oracle Cloud Integration (OIC) integrations right from Oracle Cloud ERP. This document highlights the key information needed to make it happen.

### Prerequisites:
1. HTTP connection to connect Oracle Cloud ERP and Oracle Integration Cloud.
1. AppDriven OIC integration that returns an XML payload.
1. An ESS job paired with a BIP report that can initiate an HTTP request

### Approach:
#### OIC Changes
##### Develop an OIC Integration
Develop an AppDriven integration capable of producing a response that looks like the following XML.

```
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" attributeFormDefault="unqualified" elementFormDefault="qualified">
  <xs:element name="integrationResponse">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="integrationStatus" type="xs:string" />
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```
The following is a basic integration created for demo purposes, which can be enhanced to a more advanced level based on business requirements.

![image](https://github.com/user-attachments/assets/da40a78d-302b-4e83-8bf2-5e7e8d081a4b)

![image](https://github.com/user-attachments/assets/5c69078b-b09f-4886-b137-9fbdd53db916)

![image](https://github.com/user-attachments/assets/6acd68a8-e221-4fd2-b1e1-019ea6f3f524)

![image](https://github.com/user-attachments/assets/bcb5de7c-6325-4bed-afbd-be741de3366e)

Once the AppDriven integration is developed, we need to find the Endpoint URL for the AppDriven integration, which can be utilized in BIP reports to initiate integrations.

![image](https://github.com/user-attachments/assets/9dcfc306-adaa-471a-88ab-8f6fd4fec77c)

#### ERP Changes

##### Configure HTTP Connection
Configure HTTP Connection in Oracle Cloud ERP Data Sources comprised of the OIC base URL

**Navigation:** _Oracle Cloud ERP_ → _Tools_ → _Reports and Analytics_ → _Administration_ → _Manage Publisher_ → _Data Sources_ → _HTTP Connect_

![image](https://github.com/user-attachments/assets/204dff56-05ce-4858-ab10-13207a1a694c)

**Note:** To establish an HTTP connection, Oracle Cloud ERP requires a basic username and password. As of now, there are no other authentication options, such as OAuth, that can be used for this connection. Thus, we need a dedicated service user with limited permissions to trigger OIC integrations.

We’ve proposed an enhancement in the [Oracle Idea Lab](https://community.oracle.com/products/oracleanalytics/discussion/23374) to improve security options for HTTP sources. If you’re interested in more secure configuration choices, we’d love your support with an upvote!

##### Design a BIP Report
Develop a BIP Report by leveraging an HTTP data source created in previous step

![image](https://github.com/user-attachments/assets/7386ef40-2dc0-4a64-81dc-5d961fcd9ecb)

![image](https://github.com/user-attachments/assets/5094ed63-1479-463b-94b2-13a3b89369ea)

![image](https://github.com/user-attachments/assets/fbf95415-6d12-40f3-aef6-256c457738a8)

**Note:** Few things to keep in mind while designing BIP report
1. Since the base OIC URL is configured in the HTTP connection, we should specify the endpoint URL by leaving out the base URL.
1. We should create all the parameters required to call the OIC integrations as BIP parameters and map the parameters accordingly.

##### Configure an ESS job
Create an ESS job to trigger BIP report

![image](https://github.com/user-attachments/assets/66a80667-6515-4769-9298-240be50ff8b1)

### Testing
Submit the ESS job from ERP

![image](https://github.com/user-attachments/assets/4ce7bfe3-9637-4931-8b7a-d685b5e6e456)

Review the integration submitted in OIC

![image](https://github.com/user-attachments/assets/83280916-5f61-4589-b063-18aa7424ddd0)

I've included some sample code ([Sample Code.zip](https://github.com/user-attachments/files/17878402/Sample.Code.zip)) for your reference. Please make any necessary configurations to ensure it works in your environment.

