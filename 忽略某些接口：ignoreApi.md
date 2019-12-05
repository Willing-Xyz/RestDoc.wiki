## 忽略api

如果想要某些controller和method不出现在swagger文档中，可以通过在controller或method上增加`@IgnoreApi`注解.
如果该注解在controller上，表示该controller里的所有api都不会出现在swagger文档中。
如：
```
@IgnoreApi
@RestController
@RequestMapping("/ignoreapi/all")
public class IgnoreApiAllController {}
```
如果该注解在method上，表示该method的api不会出现在swagger文档中。
```
@IgnoreApi
@GetMapping("/ignore")
public void ignore(){
}
```

此外，可以使用javadoc标签代替注解。
如：
```java
/**
 * @ignoreApi
 */
@RestController
@RequestMapping("/ignoreapi/javadoc/all")
public class IgnoreApiJavadocAllController {
        /**
         * @ignoreApi
         */
        @GetMapping("/ignore")
        public void ignore(){
        }
}
```