### MethodArgumentException

- RequestBody 값으로 넘어온 Body를 검증한다. 바디에서 문제가 있는 경우 이 예외를 반환한다.

### BindingResult

- ModelAttribute 로 넘어온 값을 검증한다. RequestParam을 사용하고 있고, RequestParam에서 문제가 발생하는 경우 이 예외가 반환된다.

### 추가

- ModelAttribute는 직접적으로 적어 주지 않아도 모든 컨트롤러에 자동으로 등록되어 있다. 따라서 RequestParam이  존재하면 ModelAttribute 예외인 BindingResult가 발생하는 것이고 RequestParam이 없이 RequestBody만 존재하는 경우 ModelAttirubte에서 예외가 날 것이 없는 것이다.