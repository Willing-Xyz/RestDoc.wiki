默认，swagger显示的example只是默认值，例如，对于字符串显示`string`，对于数值显示`0`。
如：
```
{
  "id": 0,
  "name": "string"
  "hasPassword": true
}
```

可以通过指定example显示为如下格式：
```
{
  "id": 12,
  "name": "Willing"
  "hasPassword": false
}
```

指定example规则如下：

1. 对于controller里的方法，通过 `paramExample` tag指定，格式为：`paramExample paramName comment`。
  对于返回值，通过 `returnExample` tag 指定。
如：
```
/**
 * @paramExample datetime 2019-01-01 12:12:12
 * @returnExample example----
 */
public String get(LocalDateTime datetime) {}
```
2. 如果指定在字段上，使用 `example`tag。
如：
```
   /**
     * 指定example
     *
     * @example 2019-01-01 12:12:23
     */
    private LocalDateTime _localDateTime;
```
3. 如果指定在setter方法上，使用 `paramExample` tag.
如：
```
    /**
     * @paramExample 😠example😠
     */
    public void setTitle(String title)
    {
    }
```
4. 如果指定在getter方法上，使用`returnExample` tag.
如：
```
  /**
     * @returnExample 🙂getName🙂
     */
    public String getName() {
        return null;
    }
```
