# Software System Specification
## 1. Scope
This SSS captures the system requirements for the BinanceSolution product. The system is split up into several components.
### 1.1. User Interface Component
The User Interface Component defines the following:
  * Who will use the system
  * What capabilities will the system provide
  * How will users interact with the system
  * How will the system interact with its users
### 1.2. Server Component
The Server Component defines the following:
  * Interaction between User Interface Component and Server Component
  * Interaction between Server Component and Binance Exachange Component
  * Interaction between Server and Database Component
### 1.3. Database Component
The Database Component defines the following:
  * Interaction between Server Component and Database Component 
  * Database storage needs
  * Database entity relationships
### 1.4. Binance Exchange Component
The Binance Exchange Component defines the following:
  * Interaction between Server Component and Binance Exchange Component
  * Binance Exchange Component features that will be used
## Referenced Documents
### Specification Documents
### Standard Documents
### Other Documents
## Requirements
### System Definition
This system comprises of various components which works together to provide registered users with a broad range of trade tools with the goal of enhancing user trade experience and capabilities. Users will be able to register and log into the system via a web interface. User registration data will be send to the server, processed, and saved to a database. Necessary security measures should be in place to ensure user data safety. Once logged in, users should be able to explore the web interface and access a set of trade tools via a tools page. User tool input should be send to the server and processed. The server should interact with the Binance exchange (or any other exchange) and system database based on user input. The server should send required data back to web interface for viewing. User should be able to log out if desired.
#### System Block Diagram
![System Block Diagram](https://github.com/archonza/BinanceSolution/blob/master/Wiki/Specification/SSS/SystemBlockDiagram.png)
#### Interface Definition
##### External Interfaces
###### External Interface 1
###### External Interface 2
###### External Interface 3
##### Other Interfaces A
###### Other Interface A - 1
###### Other Interface A - 2
###### Other Interface A - 3
##### Other Interfaces B
###### Other Interface B - 1
###### Other Interface B - 2
###### Other Interface B - 3
#### Major Components
#### Other
### System Characteristics
### Design and Construction
### Documentation
### Logistics
#### Maintenance
#### Supply
### Personnel and Training
#### Personnel
#### Training
## Qualification Assurance Provisions
## Preparation for Delivery
## Notes