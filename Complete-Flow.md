The GetAllCustomers() action method of the CustomerController class calls the GetAllCustomers() method of the CustomerRepository class.

![image](https://github.com/user-attachments/assets/846c6576-25c8-41ea-8433-c22af25bb578)

Figure 1

Similarly, the GetAllProducts() action method of the ProductController class calls the GetAllProducts() method of the ProductRepository class.

![image](https://github.com/user-attachments/assets/46fdcd62-23e3-4d7b-8e8c-25eed401b5bf)

Figure 2

The GetAllCustomers method of the CustomerRepository class calls the GenerateCustomerData private method.

![image](https://github.com/user-attachments/assets/e4b01a6d-215b-44a6-bf62-5ed667720124)

Figure 3

The GetAllProducts method of the ProductRepository class calls the GenerateProductData private method.

![image](https://github.com/user-attachments/assets/bb756d7d-1369-42a7-91cd-5bef340cc228)

Figure 4