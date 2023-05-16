1. class data
2. html component
3. css styles

```
ng generate class
ng generate component
ng generate service
```

*ngFor, *ngIf, *ngSwitch, *ngStyle

currency | data | decimal

there is a constructor shorthand for classes that assigns and creates getter/setter for constructor
```typescript
constructor(public sku: string,
            public name: string
)
```

use Angular service to call REST APIs

REST client provided by Angular: HttpClient

@Injectable: you can use this service anywhere in the Angular application (other classes/components)

```typescript
@Injectable({
  providedIn: 'root'
})

export class ProductService {

private baseUrl = 'http://localhost:8080/api/products';

constructor(private httpClient: HttpClient) { }

getProductList(): Observable<Product[]> {
  return this.httpClient.get<GetResponse>(this.baseUrl).pipe(
    map(response => response._embedded.products)
  );
}
}

interface GetResponse {
  _embedded: {
    products: Product[];
  }
}
```

```typescript
export class ProductListComponent implements OnInit {
  products: Product[] = [];

  constructor(private productService: ProductService { }

  ngOnInit() {
    this.listProducts();
  }

  listProducts() {
    this.productService.getProductList().subscribe(
      data => {
        this.products = data;
      }
    )
  }
}

```


get param from route:
```typescript
this.route.snapshot.paramMap.has('id')
```

```typescript
<input #myInput type="text"
  (keyup.enter)="doMyCustomWork(myInput.value)" />
```

ngb-pagination
```
[(page)] is 2-way data binding (component updates UI + UI updates component)
[pageSize] is 1-way data binding (component updates UI)
(pageChange) is event binding
```

```
CartStatusComponent is Observer
CartService is Observable
```
1. CartStatusComponent subscribes for events
2. ProductListComponent fires addToCart to CartService
3. CartService publish events to all subscribers
4. CartStatusComponent updates UI for total price and quantity

```
totalPrice: Subject<number>
totalQuantity: Subject<number>
```
Subject is a subclass of Observable to fire events on that data with .next
