
## OkMailClient init
```
    private OkMailClient client = OkMailClient.newBuilder()
                .host("smtp.163.com")
                .port(465)
                .protocol("smtp")
                .username(from)
                .password("javamail")
                .debug(true)
                .auth(true)
                .ssl(true)
                .build();
    }
```

## A simple text email
```
    private OkMailClient client;

    public void testSendText() throws MessagingException {

        Mail mail = Mail.newBuilder().from(from)
                .to(to)
                .cc("java_mail_002@163.com", "java_mail_004@163.com")
                .subject("测试邮件[普通文本]")
                .text("信件内容")
                .build();

        client.send(mail);
    }

```

## Sending emails with attachments
```
    private OkMailClient client;

    public void testSendAttach() throws MessagingException, IOException {

        Mail mail = Mail.newBuilder().from(from, "ricky fung")
                .to(to)
                .subject("测试邮件[Attachment]")
                .html("<h1 font=red>信件内容</h1>")
                .attach(new File("F:/github/okmail/README.md"), "测试README.md")
                .build();

        client.send(mail);
    }

```

## Sending HTML formatted email
```
    private OkMailClient client;

    public void testSendHtml() throws MessagingException {

        Mail mail = Mail.newBuilder().from(from, "ricky fung")
                .to(to)
                .subject("测试邮件[HTML]")
                .html("<h1 font=red>信件内容</h1>")
                .build();

        client.send(mail);
    }
```

## Sending emails with template
### 1. Velocity
```
    private OkMailClient client;

    public void testVelocityTemplate() throws IOException, MessagingException {

        Properties props = new Properties();
        props.load(Thread.currentThread().getContextClassLoader().getResourceAsStream("velocity.properties"));
        VelocityEngine ve = new VelocityEngine(props);
        ve.init();

        Template t = ve.getTemplate("/templates/registry.vm");
        VelocityContext context = new VelocityContext();

        context.put("username", "ricky");
        context.put("url", "http://www.thymeleaf.org");
        context.put("email", "ricky_feng@163.com");

        StringWriter sw = new StringWriter(1024);
        t.merge(context, sw);

        String output = sw.toString();
        System.out.println(output);

        Mail mail = Mail.newBuilder().from(from,"ricky fung")
                .to(to)
                .subject("测试邮件[模板邮件-Velocity]")
                .html(output)
                .build();

        client.send(mail);
    }
```

registry.vm
```
<html>
    <head>
        <title>Good Thymes Virtual Grocery</title>
        <meta content="text/html; charset=UTF-8" http-equiv="Content-Type"/>
    </head>

    <body>
        <div>
            <p><b>$username</b>, 你好：</p>
            <p>你已经注册了Facebook。请验证账户，完成注册步骤。</p>
            <p><a href="$url">验证账户</a></p>
            <p>如有问题请联系管理员 $email</p>
            <p></p>
            <p>(这是一封自动产生的email，请勿回复。)</p>
        </div>
    </body>

</html>
```

### 2. Thymeleaf
```
    private OkMailClient client;

    public void testThymeleafTemplate() throws IOException, MessagingException {

        ClassLoaderTemplateResolver templateResolver =
                new ClassLoaderTemplateResolver();

        templateResolver.setTemplateMode(TemplateMode.HTML);
        templateResolver.setPrefix("/templates/");
        templateResolver.setSuffix(".html");
        templateResolver.setCacheTTLMs(Long.valueOf(3600000L));

        templateResolver.setCharacterEncoding("UTF-8");
        templateResolver.setCacheable(true);

        TemplateEngine templateEngine = new TemplateEngine();
        templateEngine.setTemplateResolver(templateResolver);

        Context ctx = new Context();
        ctx.setLocale(Locale.ENGLISH);
        ctx.setVariable("username", "ricky");
        ctx.setVariable("url", "http://www.thymeleaf.org");
        ctx.setVariable("email", "ricky_feng@163.com");

        StringWriter sw = new StringWriter(1024);
        templateEngine.process("registry", ctx, sw);

        String output = sw.toString();
        System.out.println(output);

        Mail mail = Mail.newBuilder().from(from,"ricky fung")
                .to(to)
                .subject("测试邮件[模板邮件-Thymeleaf]")
                .html(output)
                .build();

        client.send(mail);
    }

```

registry.html
```
<!DOCTYPE html>

<html>
    <head>
        <title>Good Thymes Virtual Grocery</title>
        <meta content="text/html; charset=UTF-8" http-equiv="Content-Type"/>
    </head>

    <body>
        <div>
            <p><b><span th:text="${username}"></span></b>, 你好：</p>
            <p>你已经注册了Facebook。请验证账户，完成注册步骤。</p>
            <p><a href="details.html" th:href="@{${url}}">验证账户</a></p>
            <p>如有问题请联系管理员 <span th:text="${email}"></span></p>
            <p></p>
            <p>(这是一封自动产生的email，请勿回复。)</p>
        </div>
    </body>

</html>
```
