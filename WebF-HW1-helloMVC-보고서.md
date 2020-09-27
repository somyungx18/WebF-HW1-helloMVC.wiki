# <Register 기능 추가하기> - 1871127 성소명


### registerForm.jsp 생성
* 사용자의 아이디, 비밀번호, 이름, 성별, 이메일을 입력받고 DoRegister.java에 post방식으로 전달 

### DoRegister.java 생성
* 전달받은 파라미터를 register 함수에 전달
* 이때 입력받지 않은 것은 "null" 값을 할당
* registerSuccess 페이지로 이동 

### registerSuccess.jsp
* 서블릿에 저장된 customer 속성의 값을 Expression language로 출력하여 사용자의 정보를 보여줌 

### CustomerService.java 수정
* register 함수: Customer 객체를 만들고 addCustomer 함수로 전달 
* addCustomer 함수: 전달받은 Customer 객체에 HashMap put함수로 멤버변수에 값을 저장  

