what's the reason of dubbo's spring version(2.5.6)

 use DispatcherServlet in web.xml
        <servlet>
		<servlet-name>springhession</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
		<init-param>
			<param-name>namespace</param-name>
			<param-value>classes/dubbo-server</param-value>
		</init-param>
	</servlet>

 exception:noSuchMethod GenericTypeResolver.resolveTypeArguments 
 cause: dubbo's dependency spring-2.5.6   
 rm dubbo in pom,success