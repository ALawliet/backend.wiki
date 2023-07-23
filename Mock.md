things to unit test:
- a class, a function, a unit under test

things to mock:
- external calls, where u know the input and output
- exceptions
- interfaces 
  - unit -> (interface) -> outside world 
  - public List<Customer> getAllCustomers() -> thenReturn
- a function was called n times
- a function was called with specific args which led to specific functionality 
- Dog has a vet, mock vet.getMedicine() bc don't care how vet gets medicine (external db call, etc), use to unit test Dog class when different medicines are returned 

things to not mock:
- the class under test
- the libraries themselves, like Connection
- types you do not own, like EntityManager
