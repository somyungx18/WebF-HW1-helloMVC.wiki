# <Register 기능 추가하기>

### **registerForm.jsp 생성**
* 아이디, 비밀번호, 이름, 성별, 이메일을 입력 받아서 DoRegister.java로 전달.(post방식)
 
### **DoRegister.java 생성**
* 입력받은 파라미터로 하나의 Customer 객체를 만들어서 registerSuccess.jsp 페이지로 전달. 
* 입력하지 않은 것은 null값을 전달

### **registerSuccess.jsp 생성**
* Expression Language를 이용해 전달 받은 파라미터 값들을 출력

### **CustomerService.java 수정**
* register 함수 : Customer 객체를 생성하고 addCustomer함수로 객체에 값 저장
* addCustomer 함수: HashMap의 함수 put을 이용해 객체 멤버변수마다 값을 저장
