## MP的安装
* 对于spring boot项目，配置 MapperScan 注解

 `@SpringBootApplication`

` @MapperScan("com.baomidou.mybatisplus.samples.quickstart.mapper")`

 `public class Application {`

     public static void main(String[] args) {
        SpringApplication.run(QuickStartApplication.class, args);
    }

 `}`

* 对于Spring mvc项目

（1）配置 MapperScan

`<bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">`

    `<property name="basePackage" value="com.baomidou.mybatisplus.samples.quickstart.mapper"/>`

`</bean>`

（2）调整 SqlSessionFactory 为 MyBatis-Plus 的 SqlSessionFactory

`<bean id="sqlSessionFactory" class="com.baomidou.mybatisplus.extension.spring.MybatisSqlSessionFactoryBean">`

    `<property name="dataSource" ref="dataSource"/>`

`</bean>`

## BaseMapper使用
MP提供了BaseMapper来实现一些基本的数据库操作，实现类只需要继承BaseMapper就可以实现一些基本的操作。

`public interface UserMapper extends BaseMapper<User>{`
`}`

测试案例：

@RunWith(SpringRunner.class)
@SpringBootTest
public class MybatisPlusDemoApplicationTests {

	@Autowired
	private UserMapper userMapper;

	@Test
	public void contextLoads() {
	}

	@Test
	public void select(){
		List<User> list = userMapper.selectList(null);
		Assert.assertEquals(5,list.size());
		list.forEach(System.out::println);
	}

	@Test
	public void insert(){
		User user = new User();
		user.setName("张三");
		user.setEmail("zs@baomidou.com");
		user.setManagerId(1087982257332887553L);
		user.setAge(23);
		user.setCreateTime(LocalDateTime.now());

		int rs = userMapper.insert(user);
		System.out.println(rs);
	}

}

## MP常用注解
@TableName : 如果表的名字与定义的实体名字不一致。例如表名为t_user，而实体名为user。

@TableId: Mp默认的主键为id,如果不为主键不为id，可以使用tableId来区分。

@TableField：如果表中的字段与实体的字段不一致。

## 排除非标字段的三种方式

如果实体中存在与表字段不对应的字段，如果操作的实体给该字段赋值了，就会导致操作数据库出错。

例如：如果表的字段只有id，name,age,email,manager_id,create_id。

如果实体定义为：

@Data
public class User {

    private Long id;

    private String name;

    private int age;

    private String email;

    private Long managerId;

    private LocalDateTime createTime;

    private String remark;

}

测试案例：
       @Test
	public void insert(){

		User user = new User();
		user.setName("张三");
		user.setEmail("zs@baomidou.com");
		user.setManagerId(1087982257332887553L);
		user.setAge(23);
		user.setCreateTime(LocalDateTime.now());
		user.setRemark("这是个备注字段~");

		int rs = userMapper.insert(user);
		System.out.println(rs);

	}
程序会报错。因为数据库里面没有remark字段。

实现方法：
（1）使用transient来修饰字段。该字段不能被序列化。

private transient String remark;

（2）使用static来修饰字段。该字段是类共有的，修改值会有问题。

private static String remark;

(3)使用TableField。

    @TableField(exist = false)
    private  String remark;

