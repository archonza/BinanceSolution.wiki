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
### 3.4. System external interfaces requirements
#### 3.4.1. Interface identification and diagrams
##### 3.4.1.1. Binance Exchange Interface
The web server will interact with the Binance Exchange using the Binance Exchange Interface.
* This interface should provide the system with the capability to be able to request data sets from the Binance Exchange via its Public REST API.
* This interface should provide the system with the capability to be able to send command messages to the Binance Exchange via its Public REST API.
#### 3.4.2. Project unique identifier of  interface
### 3.5. System internal interface requirements
#### 3.5.1. User Interface
Users will interact with the system via a user interface. The user interface will be a web application.
* The user interface should have a home page.
* People should be able to register from the home page.
* People should be able to log in from the home page.
* People should be able learn about what benefits the web application will give them once they've registered.
* Logged in users should be able to access the toolkit page from the home page.
* Logged in users should be able to verify their connection to the Binance Exchange from the toolkit page. (Perhaps always show exchange connection status somewhere in the web app somewhere for logged in users)
* Logged in users should be able to access tradetool from the toolkit page. (tradetool perhaps not such a good word)
* The following tools will be available to users from the toolkit page:
  * Trade Portfolio (Trade Data, Transaction Data, Trade Information, Transaction Information)
    The following items are available within the Transactional Data tool:
    * History - Simple view of buy/sell orders over time.
    * Active - Information on any trade that is in a buy/sell state on the exchange.
    * Passive - Users can view their passive trade information here. What they bought/sold, how much they bought/sold, how much they paid/price they sold it for, date of transaction, their current gain/loss percentage since their last transaction considering the current price. Perhaps a comparison between their gain/loss between a couple of other currencies apart from USDT, maybe eventually also their local currency gain/loss percentage.
  * Prototyping (Mock-up)
    This tool should have the following features:
    * This tool should allows users to test strategies without creating actual trades.
    * This should have a quick link to for activating the strategy. Otherwise saving it for activation else where.
    * This should have a fast forward feature. E.g. time-lapse of simulated exchange behavior to test strategy quickly.
    * This should have a store feature to store strategy design still in progress.
    * The store feature should allow you to name the strategy.
  * Trade Tips
    * This tool will gather data on all exchanges identifying patterns that might indicate ideal circumstances for initiating trades.
    * This tool should tell users exactly how it works to ensure user trust.
    * This tool should actively track user's trades and warn/notify him of any patterns identified in particular to his/her active trades and as an additional, perhaps other trades.
  * News Tool
    * This tool should feed into accurate trusted news sources and provide users with live feeds.
    * As an additional function this tool could try to judge whether news is positive or negative.
    * As an additional function this tool could try to determine if the market is moving in a certain direction due to the news.
    * As an additional function, elements in this tool can be incorporated into the trade strategy tool.
  * Trade Strategy Development tool
    The trade strategy development tool should...
  * Trade Tool
    The Trade tool should...
#### 3.5.2. Server Interface
Clients will interact with the server via the server interface.
The server interface could be envisaged as follows: It is the C# function on the server side that is located in the controller that is called in response to some change that occurred on client side.
* Communication between the server and client should be performed using AJAX which allows for asynchronous data communication (without interfering with the display and behavior of the existing pages). 
* Data should be transmitted between the client and the server in JSON format.
* The InputModel classes defines what data can be send from the server to the client. For each page that is created that wants to send data to the server should define a InputModel class on the server side and list as its properties the data that can be send to the server.
* The process of transmitting data from the client to the server is as follows:
  Client imports the InputModel class definition. Client creates an InputModel object and stores data it wants to send to 
  the server in the InputModel object. Client converts the InputModel object it created to JSON format and sends the data 
  to the server. Server automatically translates the data received, to a InputModel object type and processes the data 
   accordingly.

The web application will interact with the web server using via the server interface.
We use a flavor of ASP's MVC architecture for defining this interface.
The following class types exists:
Controller class (server interface also lives on the server side)
Domain Model (server)
Input Model (server)
View Model (server)
View (in the form of a html page that represents the client)
With the above information we can see that client communicates with the server via the Controller class using "requests". The server communicates with the client using this same controller class using "responses".
User input data will be passed to the server via AJAX in the form of JSON objects. The input models usually indicates which data is parsed to the server from the client (web app). The input model is a representation of the input produced from the user via the website. Input data received by the server from the client is then processed by the server and a response is send to the client. The view model is a representation of what is displayed to the user. In our case it is more elements that controls how something is displayed to the user. If we want some element on the client side to be displayed dependent on some attribute, this attribute would typically be inside a view model. Not all elements that can be seen forms part of the view model, only those elements which might change because of some action that is performed or some state that has changed. The domain model represents all elements about a subject/domain, this might be attributes from both the input- and view models and some additional attributes. Perhaps also some functions required to process data relating to the domain.
#### 3.5.3. Database Interface
The web server will interact with the database using the database interface.
### 3.6. System internal data requirements
### 3.7. Adaptation requirements
### 3.8. Safety requirements
### 3.9. Security and privacy requirements
### 3.10. System environment requirements
### 3.11. Computer resource requirements
### 3.12. System quality factors
### 3.13. Design and construction constraints
### 3.14. Personnel-related requirements
### 3.15. Training-related requirements 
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