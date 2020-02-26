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
