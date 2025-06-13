# 01: Inicio do Serviço

### 1. Exemplo de inicio de serviço informando a classe e porta.
* Nesse exemplo o serviço é iniciado usando a classe para se basear no proprio pacote para procurar os componentes declarados.
* É necessario tambem informar a porta que o serviço deve ser iniciado, como de exemplo a porta 8080.

```java
package com.example;

import io.github.gabrielmmoraes1999.apiservice.ApplicationServer;

public class Main {

    public static void main(String[] args) throws Exception {
        ApplicationServer.run(Main.class, 8080);
    }

}
```

### 2. Exemplo de inicio de serviço informando a classe, porta e usando a anotação @ComponentScan.
* Nesse exemplo o serviço é iniciado usando a classe para se basear no proprio pacote para procurar os componentes declarados.
* É necessario tambem informar a porta que o serviço deve ser iniciado, como de exemplo a porta 8080.
* Deve ser usando a notação @ComponentScan para informar os pacotes que deve ser procurar os componentes que estão em um pacote diferente da classe informada.

```java
package com.example;

import io.github.gabrielmmoraes1999.apiservice.ApplicationServer;
import io.github.gabrielmmoraes1999.apiservice.annotation.ComponentScan;

@ComponentScan(basePackages = {"com.example2"})
public class Main {

    public static void main(String[] args) throws Exception {
        //System.setProperty("org.eclipse.jetty.LEVEL", "OFF");

        ApplicationServer.run(Main.class, 8080);
        System.out.println("Start Server");

        ApplicationServer.stop();
    }

}
```