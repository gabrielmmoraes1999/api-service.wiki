# Exemplo de Classe Entidade
```java
package com.example.entity;

import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
public class User {

    private Integer id;
    private String name;
    private String email;

}
```

# Exemplo de Classe Serviço
### Exemplo simples para simular um banco de dados.
```java
package com.example.service;

import com.example.entity.User;

import java.util.Collection;
import java.util.HashMap;
import java.util.Map;

public class UserService {

    private final static Map<Integer, User> fakeDB = new HashMap<>();

    public User findById(int id) {
        return fakeDB.getOrDefault(id, null);
    }

    public User save(User user) {
        user.setId(user.getId());
        fakeDB.put(user.getId(), user);
        return user;
    }

    public void delete(int id) {
        fakeDB.remove(id);
    }

    public Collection<User> getUsers() {
        return fakeDB.values();
    }
}
```

# Exemplo de Classe de controle.
```java
package com.example.controller;

import io.github.gabrielmmoraes1999.apiservice.annotation.*;
import io.github.gabrielmmoraes1999.apiservice.http.ResponseEntity;
import io.github.gabrielmmoraes1999.apiservice.http.HttpStatus;
import com.example.entity.User;
import com.example.service.UserService;

import java.util.*;

@RestController("/api")
public class UserController {

    @Autowired
    private UserService userService;

    @GetMapping("/users/{id}")
    public User getUser(@PathVariable("id") int id) {
        return userService.findById(id);
    }

    @PostMapping("/users")
    public ResponseEntity<Object> createUser(@RequestBody User user) {
        return new ResponseEntity<>(userService.save(user), HttpStatus.CREATED);
    }

    @PutMapping("/users/{id}")
    public ResponseEntity<Object> updateUser(@RequestBody User user) {
        return new ResponseEntity<>(userService.save(user), HttpStatus.ACCEPTED);
    }

    @DeleteMapping("/users/{id}")
    public ResponseEntity<Object> deleteUser(@PathVariable("id") int id) {
        userService.delete(id);
        return new ResponseEntity<>("Registro excluído com sucesso!", HttpStatus.NO_CONTENT);
    }

    @GetMapping("/search")
    public List<User> searchUsers(@RequestParam("name") String name) {
        List<User> result = new ArrayList<>();
        for (User u : userService.getUsers()) {
            if (u.getName() != null && u.getName().toLowerCase().contains(name.toLowerCase())) {
                result.add(u);
            }
        }
        return result;
    }

}
```