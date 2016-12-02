----------------------------------------------------------------------------------------------
<pre><code>
public Customer login(String id,String pass){

		Customer customer=customers.get(id.toLowerCase());
		String customerId=customer.getId();
		String customerPW=customer.getPassword();
		if(id.equals(customerId) && pass.equals(customerPW))	//아이디/비번와 등록된 아이디/비번 비교		
			return(customers.get(id.toLowerCase()));
		else
			return null;
}
</code></pre>
####등록한 아이디와 비밀번호를 Map에 저장한 후 그 값을 가져와서 로그인한 정보와 같은지 비교 하는 부분이다.####
----------------------------------------------------------------------------------------------