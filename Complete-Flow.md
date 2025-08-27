The GetAllCustomers() action method of the CustomerController class calls the GetAllCustomers() method of the CustomerRepository class.

![image](https://github.com/joydipkanjilal/API_Gateway_Microservices/assets/2444379/654bf703-7707-4c88-a409-f541050aa5fc)

Figure 1

Similarly, the GetAllProducts() action method of the ProductController class calls the GetAllProducts() method of the ProductRepository class.

![image](https://github.com/joydipkanjilal/API_Gateway_Microservices/assets/2444379/ecb418ed-b920-4e04-a075-d78fb2b91d68)

Figure 2

The GetAllCustomers method of the CustomerRepository class calls the GenerateCustomerData private method.

![image](https://github.com/joydipkanjilal/API_Gateway_Microservices/assets/2444379/a1de11ee-4571-42eb-af9b-c7be127ab2bb)

Figure 3


The GetAllProducts method of the ProductRepository class calls the GenerateProductData private method.

![image](https://github.com/joydipkanjilal/API_Gateway_Microservices/assets/2444379/8f37bf13-9ae8-43cf-926c-64a17bce2cd5)

Figure 4