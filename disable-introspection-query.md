I have overwrite the following method in GraphQLJavaToolsAutoConfiguration.java to disable introspection query
@Bean
@ConditionalOnBean(SchemaParser.class)
@ConditionalOnMissingBean({GraphQLSchema.class, GraphQLSchemaProvider.class})
public GraphQLSchema graphQLSchema(SchemaParser schemaParser) {
   return schemaParser.makeExecutableSchema();
}


with the following code
@Bean
@ConditionalOnBean(SchemaParser.class)
@ConditionalOnMissingBean({ GraphQLSchema.class, GraphQLSchemaProvider.class })
public GraphQLSchema graphQLSchema(SchemaParser schemaParser) {
	GraphQLObjectType queryType = schemaParser.makeExecutableSchema().getQueryType();
	GraphQLObjectType mutationType = schemaParser.makeExecutableSchema().getMutationType();
	GraphQLSchema tempSchema = schemaParser.makeExecutableSchema().newSchema().query(queryType)				.fieldVisibility(NoIntrospectionGraphqlFieldVisibility.NO_INTROSPECTION_FIELD_VISIBILITY).build();
   return tempSchema;
}



tested ok for query, but can not work for mutation, with the following error:
2020-04-29 17:18:25.940 ERROR 1896 --- [io-9977-exec-10] s.g.m.s.r.e.DefaultGraphQLErrorHandler   : Error executing query!
graphql.execution.MissingRootTypeException: Schema is not configured for mutations.
	at graphql.execution.Execution.getOperationRootType(Execution.java:202)
	at graphql.execution.Execution.executeOperation(Execution.java:113)
	at graphql.execution.Execution.execute(Execution.java:100)
	at graphql.GraphQL.execute(GraphQL.java:558)
	at graphql.GraphQL.parseValidateAndExecute(GraphQL.java:500)
	at graphql.GraphQL.executeAsync(GraphQL.java:470)
	at graphql.GraphQL.execute(GraphQL.java:401)



then add the mutation type:
@Bean
@ConditionalOnBean(SchemaParser.class)
@ConditionalOnMissingBean({ GraphQLSchema.class, GraphQLSchemaProvider.class })
public GraphQLSchema graphQLSchema(SchemaParser schemaParser) {
	GraphQLObjectType queryType = schemaParser.makeExecutableSchema().getQueryType();
	GraphQLObjectType mutationType = schemaParser.makeExecutableSchema().getMutationType();
	GraphQLSchema tempSchema = schemaParser.makeExecutableSchema().newSchema().query(queryType).mutation(mutationType)				.fieldVisibility(NoIntrospectionGraphqlFieldVisibility.NO_INTROSPECTION_FIELD_VISIBILITY).build();
   return tempSchema;
}



It will prompt error during starting server:
Caused by: org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'graphQLServletRegistrationBean' defined in class path resource [com/oembedler/moon/graphql/boot/GraphQLWebAutoConfiguration.class]: Unsatisfied dependency expressed through method 'graphQLServletRegistrationBean' parameter 0; nested exception is org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'graphQLServlet' defined in class path resource [com/oembedler/moon/graphql/boot/GraphQLWebAutoConfiguration.class]: Unsatisfied dependency expressed through method 'graphQLServlet' parameter 0; nested exception is org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'graphQLSchemaProvider' defined in class path resource [com/oembedler/moon/graphql/boot/GraphQLWebAutoConfiguration.class]: Unsatisfied dependency expressed through method 'graphQLSchemaProvider' parameter 0; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'graphQLSchema' defined in class path resource [sg/gov/moe/sc/config/GraphQLConfiguration.class]: Bean instantiation via factory method failed; nested exception is org.springframework.beans.BeanInstantiationException: Failed to instantiate [graphql.schema.GraphQLSchema]: Factory method 'graphQLSchema' threw exception; nested exception is graphql.AssertException: All types within a GraphQL schema must have unique names. No two provided types may have the same name.
No provided type may have a name which conflicts with any built in types (including Scalar and Introspection types).
You have redefined the type 'Result' from being a 'GraphQLObjectType' to a 'GraphQLObjectType'
at org.springframework.beans.factory.support.ConstructorResolver.createArgumentArray(ConstructorResolver.java:749)
atorg.springframework.beans.factory.support.ConstructorResolver.instantiateUsingFactoryMethod(ConstructorResolver.java:467)
atorg.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.instantiateUsingFactoryMethod(AbstractAutowireCapableBeanFactory.java:1177)
atorg.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBeanInstance(AbstractAutowireCapableBeanFactory.java:1071)
atorg.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:513)
atorg.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:483)
at org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:312)
atorg.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:230)
at org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:308)

but there is only one schema. can help please