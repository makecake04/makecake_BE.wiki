## 1️⃣ 문제상황
JWT의 만료시간을 3일로 해두었다.
서비스를 개시한지 3일후 주말, 처음 서비스를 이용했던 유저들이 JWT가 만료되어 서비스 이용에 불편을 겪었다.
## 2️⃣문제원인
JWT유효성 검사를 할 때 Exception으로 던지기만 하고 이 Exception을 따로 처리해주지 않아서 서버에만 보이게 된다.
따라서 프론트에서 서버에러로만 떠서 이에 대한 처리를 할 수 없다.
## 3️⃣해결과정
Spring 전역으로 ExceptionHandler를 처리해두긴 했지만 security단에서 일어나는 예외처리는 Spring안으로 들어오기 전에 일어나는 일이므로 ExceptionHandler가 작동하지 않는다.
따라서 security 내에서 Exception을 핸들링 해야한다.
먼저 ExceptionHandlerFilter를 만들어 준다.
```
  @Slf4j
  @Component
  public class ExceptionHandlerFilter extends OncePerRequestFilter {
      @Override
      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, 
              IOException {
          try {
              filterChain.doFilter(request, response);
          } catch (CustomException e) {
              ErrorCode errorCode = e.getErrorCode();
              log.error("error response : " + errorCode.name());
              setErrorResponse(response, errorCode);
          }
      }

      public void setErrorResponse(HttpServletResponse response, ErrorCode errorCode) throws IOException {
          response.setStatus(errorCode.getHttpStatus().value());
          response.setContentType("application/json;charset=UTF-8");
          response.getWriter().println("{ \"status\" : " + errorCode.getHttpStatus().value()
                  + ", \"error\" : \"" + errorCode.getHttpStatus().name()
                  + "\", \"code\" : \"" + errorCode.name()
                  + "\", \"message\" : \"" + errorCode.getMessage()
                  + "\" }");
      }
  }
```

그다음 Exception이 일어나는 필터에 ExceptionHandlerFilter를 등록한다.
WebSecurityConfig에서 configure(HttpSecurity http)에 등록하면 된다.

```
  http.addFilterBefore(exceptionHandlerFilter, JwtAuthorizationFilter.class);
  http.addFilterBefore(exceptionHandlerFilter, JwtAuthenticationFilter.class);
```

유효성 검사를 하는 JwtAuthoricationFilter에서 Exception을 던진다.

```
  if (expireDate.before(now)) {
    throw new CustomException(ErrorCode.EXPIRED_JWT);
  }
```
![image](https://user-images.githubusercontent.com/97424104/163302708-e0fa4997-0dfa-4fe5-9a32-789accd193c9.png)
![image](https://user-images.githubusercontent.com/97424104/163302814-32617b49-333a-4965-8c91-1eecb4470fe2.png)
만료된 토큰이 들어오면 서버로그에도 뜨고 response도 설정해놓은 error가 뜨게된다!
이에따라 프론트에서 해당 error가 오면 로그인페이지로 넘겨 문제를 해결했다.

## 4️⃣참고자료
https://samtao.tistory.com/48