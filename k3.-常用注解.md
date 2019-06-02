Java Config相关的注解
- @Configuration  表示这个类是配置类
- @ImportResource 注解xml的配置文件Bea
- @ComponentScan  告诉spring的容器扫描哪些package下的Bean之类的配置
- @Bean  如果方法被标记的Bean的注解，它的返回就可以作为spring的bean的配置，存在于spring的application context中能够
- @ConfiguratinProperties  把配置文件的配置绑定过来

定义相关注解
- @Component/@Repository/@Service 所有java的bean都可以用@Component来定义，定义到类的上面。@Repository含有语义，表示是数据库访问层。@Service为服务层的bean
- @Controller/@RestController web层的bean
- @RequestMapping 定义访问路径映射

注入相关的注解
- @Autowired/@Qualifier/@Resource  上下文中有多个同类型的bean，需要【Qualifier】指定名字，可以使用@Resource根据名字注入
- @Value 再bean里注入常量等