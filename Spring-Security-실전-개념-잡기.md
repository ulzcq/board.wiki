> 참고하면 좋은 레퍼런스 🐾


- [Spring Security, 제대로 이해하기 - FilterChain](https://blog.kyeongsun.com/160)

## Spring Security 설정
⚠ WebSecurityConfigurerAdapter가 Deprecated → **SecurityFilterChain를 Bean으로 등록해서 사용**

```java
@Configuration // IoC 빈(bean)을 등록
@EnableWebSecurity // 필터 체인 관리 시작 어노테이션
@EnableGlobalMethodSecurity(prePostEnabled = true, securedEnabled = true) // 특정 주소 접근시 권한 및 인증을 위한 어노테이션 활성화
public class SecurityConfig extends WebSecurityConfigurerAdapter{

	@Override
	protected void configure(HttpSecurity http) throws Exception {
		
		http.csrf().disable();
		http.authorizeRequests()
			.antMatchers("/user/**").authenticated() //'인증만 되면' 들어갈 수 있는 주소
			//.antMatchers("/admin/**").access("hasRole('ROLE_ADMIN') or hasRole('ROLE_USER')")
			//.antMatchers("/admin/**").access("hasRole('ROLE_ADMIN') and hasRole('ROLE_USER')")
			.antMatchers("/admin/**").access("hasRole('ROLE_ADMIN')")
			.anyRequest().permitAll()
		.and()
			.formLogin()
			.loginPage("/login")
			.loginProcessingUrl("/loginProc") //login 주소가 호출되면 시큐리티가 낚아채서 대신 로그인
			.defaultSuccessUrl("/") //로그인 성공 시 이 url로 이동, 리다이렉트도 해줌
		.and()
			.oauth2Login()
			.loginPage("/login")
			.userInfoEndpoint()
			.userService(principalOauth2UserService);
	}
}
```

### PrincipalDetails

//TODO: 나중에 정리

오버라이드: 전체 코드 → [https://github.com/codingspecialist/-Springboot-Security-OAuth2.0-V3/blob/master/src/main/java/com/cos/securityex01/config/auth/PrincipalDetails.java](https://github.com/codingspecialist/-Springboot-Security-OAuth2.0-V3/blob/master/src/main/java/com/cos/securityex01/config/auth/PrincipalDetails.java)

### PrincipalDetailsService



```java
@Service
public class PrincipalDetailsService implements UserDetailsService{

	@Autowired
	private UserRepository userRepository;
	
  //시큐리티 session = Authentication = UserDetails
	@Override
	public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
		User user = userRepository.findByUsername(username);
		if(user == null) {
			return null;
		}else {
			return new PrincipalDetails(user);
		}
	}
}
```

❗ form의 name과 맞춰야 동작함.  바꾸려면 `SecurityConfig`.usernameParameter(”username2”) 설정 필요 (왠만하면 맞추자)

## 정리

- 시큐리티가 /login 요청을 낚아챔
- 로그인 완료시 시큐리티 session 생성(Security ContextHolder)
- 시큐리티 session에 들어갈 수 있는 타입
    
    = Authentication타입(안에 User정보 있어야함)
    
    = (UserDetails를 상속하는)PricinpalDetails  → Authentication 객체에 저장할 수 있는 유일한 타입
    
    - 구조: 시큐리티 session(내부 Authentication(내부 UserDetails))
- 로그인 성공 시 PrincipalDetailsService에서 PricinpalDetails(userEntity) 객체 생성해 반환

### SecurityConfig  - @EnableGlobalMethodSecurity

글로벌로 걸지 않고 부분적으로 걸고 싶을 때 다음 애노테이션 사용

- ROLE 하나만 걸고 싶을 때
    - `@Secured`
- 여러개를 걸고 싶을 때
    - `@PreAuthorize` : 메서드 실행 전 ← 이걸 많이 씀
    - `@PostAuthorize` : 메서드 종료 후 → Pre~ 나온 후 잘 안쓴다