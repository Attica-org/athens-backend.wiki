## JWT 토큰 기반 인증 로직

- 인증이 필요한 요청의 경우, JWT 토큰을 HTTP 헤더에 포함해야 한다.
- `JWTFilter`는 JWT 토큰의 유효성을 검증하고, 토큰에 포함된 사용자 정보를 기반으로 인증 객체(Authentication)를 생성한다.

- `JWTFilter`의 주요 동작 과정:
  1. JWT 토큰을 추출하고, 유효성(만료 여부 등)을 검증한다.
  2. 유효한 토큰일 경우, 토큰에 포함된 사용자 ID와 역할 정보를 가져온다.
  3. 사용자 ID와 역할 정보를 기반으로 인증 객체(Authentication)를 생성한다.
     - 인증된 사용자일 경우, 실제 사용자 정보를 기반으로 인증 객체를 생성한다.
     - 비회원 사용자(TempUser)일 경우, 임시 사용자(TempUser) 정보를 기반으로 인증 객체를 생성한다.
  4. 생성된 인증 객체를 `SecurityContextHolder`에 저장한다.

#### JwtFilter
```java
@Slf4j  
public class JWTFilter extends OncePerRequestFilter {  
  
    public static final String AUTHORIZATION = "Authorization";  
    public static final String BEARER = "Bearer ";  
  
    private final JWTUtil jwtUtil;  
  
    public JWTFilter(JWTUtil jwtUtil) {  
        this.jwtUtil = jwtUtil;  
    }  
  
    @Override  
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)  
            throws ServletException, IOException {  
  
        if (isNonProtectedUrl(request)) {  
            filterChain.doFilter(request, response);  
  
            return;  
        }  
  
        String token = resolveToken(request);  
  
        if (jwtUtil.isExpired(token)) {  
            filterChain.doFilter(request, response);  
  
            throw new ExpiredJwtException(null, null, "Token has expired");  
        }  
  
        String id = jwtUtil.getId(token);  
        String role = jwtUtil.getRole(token);  
  
        Authentication authentication = createAuthentication(id, role);  
        SecurityContextHolder.getContext().setAuthentication(authentication);  
  
        filterChain.doFilter(request, response);  
    }  
  
    private boolean isNonProtectedUrl(HttpServletRequest request) {  
  
        for (String urlPattern : SecurityConfig.PUBLIC_URLS) {  
            AntPathRequestMatcher matcher = new AntPathRequestMatcher(urlPattern);  
  
            if (matcher.matches(request)) {  
                return true;  
            }  
        }  
  
        return false;  
    }  
  
    private String resolveToken(HttpServletRequest request) {  
  
        String authorization = request.getHeader(AUTHORIZATION);  
  
        if (authorization == null || !authorization.startsWith(BEARER)) {  
            throw new AuthenticationCredentialsNotFoundException("Token not found");  
        }  
  
        return authorization.split(" ")[1];  
    }  
  
    private Authentication createAuthentication(String id, String role) {  
  
        CustomUserDetails customUserDetails =  
                role.equals(UserRole.ROLE_TEMP_USER.name())  
                        ? new CustomUserDetails(new TempUser(id))  
                        : new CustomUserDetails(new User(id, "fakeUsername", "fakePassword"));  
  
        return new UsernamePasswordAuthenticationToken(customUserDetails, null,  
                customUserDetails.getAuthorities());  
    }  
}
```

## 비회원 사용자(TempUser) 토큰 발급 로직

- 비회원 사용자(TempUser)를 위한 별도의 API를 제공하여, 관심사 분리를 지킨다.
- `TempUser`는 인증되지 않은 사용자 중에서 비회원 사용자를 나타낸다.
- `AnonymousAuthenticationFilter`를 사용하지 않은 이유: 비회원 사용자만을 위해 처리하고 싶었지만, 해당 필터는 인증되지 않은 모든 사용자에게 적용되므로 관심사 분리가 어렵다.
- `TempUser`에게 JWT 토큰을 발급하여 인증 정보를 전달한다.
- JWT 토큰을 발급받은 `TempUser`는 인증된 사용자로 간주되므로, 인증되지 않은 사용자 처리 로직에서 제외된다.

코드 구현:
- `TempUserController`: `/api/v1/temp-user` 엔드포인트에서 `TempUser` 토큰 발급 요청을 처리한다.
- `TempUserService`: `TempUser` 객체를 생성하고, `JWTUtil`을 사용하여 JWT 토큰을 생성한다.
- `JWTFilter`: JWT 토큰 검증 및 인증 객체 생성 로직이 구현되어 있다.

#### controller
```java
@RestController  
@RequestMapping("/api/v1/temp-user")  
@RequiredArgsConstructor  
public class TempUserController {  
  
    public static final String AUTHORIZATION = "Authorization";  
    public static final String BEARER = "Bearer ";  
  
    private final TempUserService tempUserService;  
  
    @PostMapping  
    public ResponseEntity<String> postTempUser() {  
  
        String token = tempUserService.createTempUser();  
  
        return ResponseEntity.ok().header(AUTHORIZATION, BEARER + token).build();  
    }  
}
```

#### service
```java
@Service  
@RequiredArgsConstructor  
public class TempUserService {  
  
    private static final long EXPIRED_MS = 60 * 60 * 10L;  
  
    private final TempUserRepository tempUserRepository;  
    private final JWTUtil jwtUtil;  
  
    @Transactional  
    public String createTempUser() {  
  
        String tempUserId = UUID.randomUUID().toString();  
        TempUser tempUser = new TempUser(tempUserId);  
  
        tempUserRepository.save(tempUser);  
  
        return jwtUtil.createJwt(tempUserId, UserRole.ROLE_TEMP_USER.name(), EXPIRED_MS);  
    }  
}
```