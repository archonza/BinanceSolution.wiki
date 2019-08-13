# Software System Specification
## 1. Scope
### 1.1. Identification
This SSS captures the system requirements for the BinanceSolution product.
### 1.2. System overview
![System Block Diagram](https://github.com/archonza/BinanceSolution/blob/master/Wiki/Specification/SSS/SystemBlockDiagram.png)

This system comprises of various components which works together to provide registered users with a broad range of trade tools with the goal of enhancing user trade experience and capabilities. Users will be able to register and log into the system via a web interface. User registration data will be send to the server, processed, and saved to a database. Necessary security measures should be in place to ensure user data safety. Once logged in, users should be able to explore the web interface and access a set of trade tools via a tools page. User tool input should be send to the server and processed. The server should interact with the Binance exchange (or any other exchange) and system database based on user 
input. The server should process and send required data back to web interface for viewing. User should be able to log out if desired.

### 1.3. Document overview
## 2. Referenced Documents
### 2.1. Specification Documents
### 2.2. Standard Documents
### 2.3. Other Documents
## 3. Requirements
### 3.1. Required states and modes
### 3.2. System capability requirements
### 3.3. System capability
#### 3.4. System external interfaces requirements
##### 3.4.1. Binance Exchange Interface
The web server will interact with the Binance Exchange using the Binance Exchange Interface.
* This interface should provide the system with the capability to be able to request data sets from the Binance Exchange via its Public REST API.
* This interface should provide the system with the capability to be able to send command messages to the Binance Exchange via its Public REST API.
#### 3.5. Interface identification and diagrams
##### 3.1.2.2.1. User Interface
Users will interact with the system via a user interface. The user interface will be a web application.
* The user interface should have a home page.
* People should be able to register from the home page.
* People should be able to log in from the home page.
* People should be able learn about what benefits the web application will give them once they've registered.
* Registered users, once logged in, should be able to access the tools page from the home page.
##### 3.1.2.2.2. Server Interface
The web application will interact with the web server using via the server interface.
##### 3.1.2.2.3. Database Interface
The web server will interact with the database using the database interface.
### 3.2. Major Components
#### 
### 3.3. System Characteristics
### 3.4. Design and Construction
### 3.5. Documentation
### 3.6. Logistics
#### 3.6.1. Maintenance
#### 3.6.2. Supply
### 3.7. Personnel and Training
#### 3.7.1. Personnel
#### 3.7.2. Training
## 4. Qualification Assurance Provisions
## 5. Preparation for Delivery
## 6. Notes