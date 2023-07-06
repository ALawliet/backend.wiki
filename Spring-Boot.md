Lombok - @Data type autogens getters/setters to reduce boilerplate

Spring Data REST - autogens @RestController and @GetMapping to provide basic CRUD operations + paging + sorting

there is @OneToMany and @ManyToOne, etc. support

1. create entity: involves mapping to database table, defining relationships
2. create dao repository

RepositoryRestConfigurer - disable certain methods e.g. if you wanted to make read-only 

@CrossOrigin for JPA so the client can call the server API

query methods based on naming conventions:
- findBy
- readBy
- queryBy
e.g.
```typescript
public interface ProductRepository extends JpaRepository<Product, Long> {
  Page<Product> findByCategoryId(@Param("id") Long id, Pageable pageable);
}
```
or @Query for fancy custom queries

to expose entity ids:
- autowire EntityManager to RepositoryRestConfigurer
- add it to the config

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)

@Profile

https://stackoverflow.com/questions/6827752/whats-the-difference-between-component-repository-service-annotations-in