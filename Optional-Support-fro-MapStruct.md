# 为 MapStruct 增加 Optional 支持

## 简单示例
```java
public class User {
  String name;
  Optional<Integer> scores;
}

public class UserVO {
  String name;
  int scores;
}

@Mapper
public interface MyMapper {
  UserVO userToUserVo(User user);
}

MyMapper mapper = Mappers.getMapper(MyMapper.class)
mapper.userToUserVo( user );

```

## Usage
1. 本地构建 
   ```
   git clone https://github.com/wangzaixiang/mapstruct
   git checkout -b optiona
   cd processor
   mvn clean install -Dmaven.test.skip=true
   ```
   等待进一步测试后，我们会将 com.github.wangzaixiang::mapstruct-processor::1.3.1.Final 发布到中央仓库
1. 在你的项目 pom.xml 中添加
```xml

    <properties>
        <org.mapstruct.version>1.3.1.Final</org.mapstruct.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
            <version>${org.mapstruct.version}</version>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                    <annotationProcessorPaths>
                        <path>
                            <groupId>com.github.wangzaixiang</groupId>
                            <artifactId>mapstruct-processor</artifactId>
                            <version>${org.mapstruct.version}</version>
                        </path>
                    </annotationProcessorPaths>
                </configuration>
            </plugin>
        </plugins>
    </build>

```

# Conversions
1. Optional<A> to Optional<B>, A can be same of B, or difference.
2. A to Optional<B>
3. Optional<A> to B

# 更复杂的示例：

1. int to  Optional<Integer>   or reverse 
2. int to  Optional<Long>
3. int to  Optional<String>
4. Integer to Optional<Integer>
5. Integer to Optional<Long>
6. Integer to Optional<String>
7. Optional<Integer> to Optional<Integer>
8. Optional<Integer> to Optional<Long>
9. Optional<Integer> to Optional<String>
10. Optional<User> to Optional<UserVO)  -- automate generate a userToUserVO

## 更复杂的测试案例
```java
package demo;

public class OptionalSource {

    int i01;
    int i02;
    int i03;
    int i04;

    Integer i10;
    Integer i11;
    Integer i12;
    Integer i13;

    Optional<Integer> i20;
    Optional<Integer> i21;
    Optional<Integer> i22;
    Optional<Integer> i23;

    Optional<UserVO.AddressVO> a01;
    UserVO.AddressVO a02;
    Optional<UserVO.AddressVO> a03;
    UserVO.AddressVO a04;

    ...getters and setters...
}

package demo;

import javax.crypto.spec.OAEPParameterSpec;
import java.util.List;
import java.util.Optional;

public class User {

    public static class Address {
        String prov;
        String city;
        String area;
        ......
    }
}

```
2. OptionalDest.java
```java
package demo;

public class OptionalDest {

    int i01;
    Optional<Integer> i02;
    Optional<Long> i03;
    Optional<String> i04;

    int i10;
    Optional<Integer> i11;
    Optional<Long> i12;
    Optional<String> i13;

    Optional<Integer> i20;
    Optional<Long> i21;
    Optional<String> i22;
    int i23;

    Optional<User.Address> a01;
    Optional<User.Address> a02;
    User.Address a03;
    User.Address a04;
    List<User.Address> a10;

    ...getters and setters...
}

public class UserVO {

    public static class AddressVO {
        String prov;
        String city;
        String area;
        ......
    }
}
```

