스프링 부트를 활용해 AWT의 Frame을 실행하여 Hello World를 출력하는 프로젝트입니다.

## 1. hello World

#### 1) 프로젝트 생성

`FIle -> New -> Project... -> Spring Boot -> Spring Starter Project` 

#### 2) 기본 정보 입력

Name, Group, Artifact, Version, Description, Package 입력 후 Next -> Finish.

#### 3) JRE System Library 변경

`Project 우클릭 -> Build Path -> Configure Build Path...`

`Java Build Path -> Libraries -> JRE System Library 선택 후 오른쪽 Edit 클릭`

`jdk1.8.0 버전으로 선택 `

#### 4) Application.java 작성

```java
import java.awt.*;
import javax.swing.JFrame;
import org.springframework.boot.*;
import org.springframework.boot.autoconfigure.*;
import org.springframework.boot.builder.*;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class Application {

	public static void main(String[] args) {
        SpringApplicationBuilder builder = new SpringApplicationBuilder(Application.class);
        builder.headless(false).web(WebApplicationType.NONE).run(args);
	}
}

@Component
class HelloWorld extends JFrame {
	private static final long serialVersionUID = -651405855813691971L;

	HelloWorld() {
		setTitle("Hello World");
		Label label1 = new Label("Hello World", Label.CENTER);
		label1.setFont(new Font("Consolas", Font.BOLD, 20));
		this.setSize(500, 200);
		this.add(label1);
		this.setVisible(true);
		this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
	}
}
```