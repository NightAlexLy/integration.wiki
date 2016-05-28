# integration
集成工具

   本项目主要是Java对一些其他框架的集成示例Demo。  方便自已回顾框架及快速开发。
   
   项目中也存在了一些简易的示例代码。比如Thread、算法、文件、properties等等底层的code demo.

###项目结构
	
integration  
	| _ _ _ cache   //cache framwork  
	        | _ _ _redis  
	| _ _ _ clock   //auto clock  
	| _ _ _ log     //log framework  
	        | _ _ _ log4j    //slf4j+log4j  
	        | _ _ _ logback  //logback+slf4j  
	        | _ _ _ slf4j   //standard  
	| _ _ _ mq  
	        | _ _ _ activemq  //apache activemq demo  
	        | _ _ _ kafka     //apache kafka demo  
	        | _ _ _ metaq     //alibaba metaq demo  
	| _ _ _ spring  
	        | _ _ _ spring-basic  //sping basic function  ioc/aop  
	        | _ _ _ spring-jdbc   //spring datasource     c3p0/dbcp/druid/proxool    
	        | _ _ _ spring-web    //spring-mvc  demo  
	| _ _ _ tools   //basic tool   common code  

