MVC 공부

회원가입하기 및 로그인페이지 만들기

제일 생각을 많이 했었던 DoRegister..

Customer customer = new Customer(id,password,name,gender,email);
service.addCustomer(customer);


CustomerService에 있는 addCustomer함수에 
회원가입을 하기 위해 입력한 정보들을 저장함.

	public void addCustomer(Customer customer){
		
		customers.put(customer.getId(), customer);
	}

회원가입 입력시 registerSuccedd.jsp를 보여줌.

회원가입 후, 로그인을 하기 위해서는

아이디와 패스워드가 원래 있었는지를 알아야 하므로 중복체크를 해야함.

 CustomerService에 있는 login함수

public Customer login(String id, String password){

		if(id != null || password != null)   
			
		    return (customers.get(id.toLowerCase()));
		
		else
			return null;
}

login함수에서 아이디와 패스워드가 중복되는 것이 없으면 null로 return

DoLogin에서 사용자가 로그인한 id와 password를 받아서

CustomerService service = (CustomerService) CustomerService.getInstance();
Customer customer = service.login(id, password);

login함수로 동일한지 체크후

있으면 loginSuccess페이지가 보여짐
없으면 loginFail페이지가 보여짐.
