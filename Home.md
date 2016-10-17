Swagger and Swagen implementation:
To start with create a normal REST API using spring,

1.	In your pom.xml make sure you have all the swagger the dependencies in place.

<dependency>
            <groupId>io.springfox</groupId>
            <artifactId>springfox-swagger-ui</artifactId>
            <version>2.2.2</version>
            <scope>compile</scope>
</dependency>

<dependency>
            <groupId>io.springfox</groupId>
            <artifactId>springfox-swagger2</artifactId>
            <version>2.2.2</version>
            <scope>compile</scope>
</dependency>


2) In your spring boot application 


@ComponentScan(basePackages={"com.freedom"})
@EnableSwagger2
@EntityScan("com.freedom.model")
@EnableAutoConfiguration
@SpringBootApplication
public class FreedomServicesApplication {

	public static void main(String[] args) {
		SpringApplication.run(FreedomServicesApplication.class, args);
	}

@Bean
    public Docket api() { 
        return new Docket(DocumentationType.SWAGGER_2)  
          .select()                            
          .apis(RequestHandlerSelectors.basePackage("com.freedom"))          
          .paths(PathSelectors.any())                          
          .build();                                           
    }


} 

Do not forget @EnableSwagger2 
And please remember to add the bean with the docket method else it will add the junk api values 


3) In your rest controller 

 
Do not miss the api annotations this would be needed in the swagger editor for proper handling  

Which would be later in the swagger UI.
 

After doing all of this if you run your spring boot app and 

Http://localhost:8080/v2/api-docs  that is very much it you should get the api documentation 

Like 

 
For Swagger UI 

In case you get a error like in the swagger UI 
 
Can't read from server. It may not have the appropriate access-control-origin settings. 

To resolve this issue, you need to access-control-origin settings for swagger, 

First add a CORS plugin for chrome/any browser - add your url under this like 

 

Then this would start your swagger UI , and you must be able to see the output on the browser .


 




If you are using jackson then make sure you use proper version numbers 


java.lang.NoSuchMethodError: com.fasterxml.jackson.

Or any other Jackson related errors are caused due to the version mismatch between the Jackson core and Jackson databind dependency in the pom.xml .

Make sure you have the pom correctly .

In my case,
the problem was that I was getting incompatible versions of jackson-core and jackson-databind - jackson-core 2.0.5 is being pulled in, but I believe at least 2.1.0 is required.
The first line of the exception tells you that it can't find the method JsonParser.getValueAsString(), looking at the API docs for 2.0.5, that method indeed does not exist. It looks like it was added in 2.1.0.
So, you'll need to fix the dependencies - most likely by excluding 2.0.5 and including 2.1.0.


Secondly,


If you have to consume this Swagger generated codegen 
 
Make sure you have your modules named common.
Make sure your namespace is named as common.webservices  

Your web services should be generated now . 


Create a folder under client>common> with the name webservices 

 
Place your webervices with anyname.service.ts 

 

 



 
Make sure you have your config name and urlname right 

You can find the config under 
 

To use this in your component 

 

And to invoke this web service 
