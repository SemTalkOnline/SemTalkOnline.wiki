**Attributes** are a set of properties related to an Object. 

In SemTalk, there are two types of Attribute - **System Defined Attributes**, which are hard-coded into Objects; and **User-Defined Attributes** which are created by users. Both Attribute Types have variables for setting and getting associated values. System Defined Attributes are the standard entries shown in Property tabs. Only SemTalk product developers are able to change System Defined Attributes. 



In the above example, when describing 'Products', Attribute is 'Cost'. 'Cost' consists of a set of variables such as 'Currency Type' (e.g. a picklist with US Dollars, Euros, Pounds etc.) or it could have a fixed range such as from 5-100. These general 'Cost' variables are defined as Attributes in the superclass 'Product'. 'Product' subclasess are all available products such as 'Product X'. Users create User-Define Attribute would be assigned to the class 'Product' and 'Product X' would inherit the Attribute 'Cost'. Specific Values are set within the individual Products. 'Product X' is set to Cost = 10, Currency set to 'US Dollars' and it is checked to make sure that it is within the 'Price Range. 

Once a User-Defined Attribute has been created, it can be assigned to multiple Objects. 

