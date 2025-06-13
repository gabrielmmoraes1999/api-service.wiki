# 1. Exemplo de declaração de autenticação do tipo: Basic Auth
```java
package com.example.config;

import io.github.gabrielmmoraes1999.apiservice.annotation.Bean;
import io.github.gabrielmmoraes1999.apiservice.annotation.Configuration;
import io.github.gabrielmmoraes1999.apiservice.annotation.EnableWebSecurity;
import io.github.gabrielmmoraes1999.apiservice.auth.BasicAuthFilter;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public BasicAuthFilter basicAuthFilter() {
        return new BasicAuthFilter("admin", "admin");
    }

}
```