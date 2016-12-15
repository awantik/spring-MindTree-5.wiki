###Dependencies
<!-- Apache Commons FileUpload --> 
<dependency>
	<groupId>commons-fileupload</groupId>
	<artifactId>commons-fileupload</artifactId>
	<version>1.3.1</version>
</dependency>
<dependency>
	<groupId>commons-io</groupId>
	<artifactId>commons-io</artifactId>
	<version>2.4</version>
</dependency>

###Form encap-type
enctype="multipart/form-data"

###DispatcherServlet configuration for file upload
* <!-- Needed for file upload -->
    <bean id="multipartResolver" class="org.springframework.web.multipart.commons.CommonsMultipartResolver">

* <!-- setting maximum upload size -->
	<property name="maxUploadSize" value="100000" />
	</bean>