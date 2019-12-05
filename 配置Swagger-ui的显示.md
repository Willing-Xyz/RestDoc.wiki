## swagger ui 配置

swagger-ui支持一些配置来控制ui的显示。
只需要把`SwaggerUIConfiguration`配置为一个bean。
如：
```
    @Bean
    SwaggerUIConfiguration _swaggerUIConfiguration()
    {
        var uiConfig = new SwaggerUIConfiguration();
        uiConfig.setDefaultModelRendering("model");
        uiConfig.setDefaultModelExpandDepth(0);
        uiConfig.setDocExpansion("full");
        return uiConfig;
    }
```

具体的配置含义请参考 https://github.com/swagger-api/swagger-ui/blob/master/docs/usage/configuration.md