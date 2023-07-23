things to unit test:
- a class, a function, a unit under test

inversion of control
- if things are done well, you program interfaces, then you can mock those interfaces
- in order to properly test a class, u need to know what class depends on
- so you pass those dependencies into the class
  - don't create dependencies in your class, create them outside (pref with interfaces, so they can be mocked), then pass them in


things to mock:
- external calls, where u know the input and output
- exceptions
- interfaces 
  - unit -> (interface) -> outside world 
  - public List<Customer> getAllCustomers() -> thenReturn
- a function was called n times
- a function was called with specific args which led to specific functionality 
- Dog has a vet, mock vet.getMedicine() bc don't care how vet gets medicine (external db call, etc), use to unit test Dog class when different medicines are returned 
- u want to test A, but A depends on B and C, so mock B and C
  - in controller -> service -> repo, when testing controller, you don't wanna test your service and repo, so mock those
- database calls
- sending emails


things to not mock:
- the class under test
- the libraries themselves, like Connection
- types you do not own, like EntityManager
