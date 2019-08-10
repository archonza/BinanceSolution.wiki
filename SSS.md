# Software System Specification
## 1. Scope
This SSS captures the system requirements for the BinanceSolution product. The system is split up into several components.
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
###### Binance Exchange
##### Internal Interfaces
###### User Interface
###### Server Interface
###### Database Interface
### Major Components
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