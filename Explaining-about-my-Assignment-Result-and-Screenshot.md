# SpringBoot
## Database
<img src="https://user-images.githubusercontent.com/55985137/85399718-3824a600-b592-11ea-96fd-dda13394c4ed.PNG" alt="databaseName" width="20%"/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://user-images.githubusercontent.com/55985137/85399976-a9fcef80-b592-11ea-9b56-4fa589f0f9fd.PNG" alt="databaseRecords" width="60%"/>

## 실행 화면
### 1. Main URL
<img src="https://user-images.githubusercontent.com/55985137/85413210-7e373500-b5a5-11ea-93ce-ef5dad96be50.PNG" alt="MainPage"/>

***

### 2. API Method
#### Create/Add(POST): Create new Product
<img src="https://user-images.githubusercontent.com/55985137/85413623-0289b800-b5a6-11ea-9e3f-33e6bd973680.PNG" alt="Create Product"/>
<br/>
<br/>

#### Retrieve/Get(GET)

1) full list of products
<img src="https://user-images.githubusercontent.com/55985137/85400013-b719de80-b592-11ea-8605-974de576c277.PNG" alt="getAllProducts1" width="40%"/>

<img src="https://user-images.githubusercontent.com/55985137/85400047-c436cd80-b592-11ea-9cbb-2aef5f26759b.PNG" alt="getAllProducts2" width="40%"/>

<img src="https://user-images.githubusercontent.com/55985137/85400076-cef16280-b592-11ea-9d66-5770a946920e.PNG" alt="getAllProducts3" width="40%"/>
<br/>
<br/>

2) get details of products with id=N
<img src="https://user-images.githubusercontent.com/55985137/85416801-dbcd8080-b5a9-11ea-9f20-df6a47b1d983.PNG" alt="get Details of Product with id=5" width="80%"/>
<br/>
<br/>

3) fetch all products of a category
<img src="https://user-images.githubusercontent.com/55985137/85417121-3c5cbd80-b5aa-11ea-84a7-b411abdf8f03.PNG" alt="fetch all products of a category" width="80%"/>
<br/>
<br/>

#### update (PUT): modify values of product with id=N
<img src="https://user-images.githubusercontent.com/55985137/85418513-d2ddae80-b5ab-11ea-94e4-0fbfd4d7f6c3.PNG" alt="update id=2" width="70%"/>

<br/>
<br/>

#### delete(DELETE): delete product with id=N
삭제

<img src="https://user-images.githubusercontent.com/55985137/85419200-bd1cb900-b5ac-11ea-9818-9f924d4dd1ed.PNG" alt="delete product_id=10" width="80%"/>

<br/>
<br/>

삭제 후 전체 Product list 조회

<img src="https://user-images.githubusercontent.com/55985137/85419414-0a992600-b5ad-11ea-865c-f4a48a6f4523.PNG" alt="get all product list after deleting product_id=10" width="60%"/>

<br/>
<br/>
<br/>

***

### 3. Mapping Info


#### HomeController

<img src="https://user-images.githubusercontent.com/55985137/85400110-dd3f7e80-b592-11ea-83fe-d984f5b40236.PNG" alt="HomeController" width="80%"/>
<br/>
<br/>

#### GET


* getAllProducts

<img src="https://user-images.githubusercontent.com/55985137/85400236-137cfe00-b593-11ea-85e4-bdc8d1ee6e78.PNG" alt="getAllProducts" width="80%"/>

<br/>
<br/>

* getProductById

<img src="https://user-images.githubusercontent.com/55985137/85400272-20015680-b593-11ea-9f5a-f7992d20b3bf.PNG" alt="getProductById" width="80%"/>

<br/>
<br/>

* getProductByCategory

<img src="https://user-images.githubusercontent.com/55985137/85400321-2e4f7280-b593-11ea-97cc-6d0bb03700f1.PNG" alt="getProductByCategory" width="80%"/>

<br/>
<br/>

#### POST

<img src="https://user-images.githubusercontent.com/55985137/85400352-3d362500-b593-11ea-8d79-ebba06f3ab59.PNG" alt="postProduct" width="80%"/>
<br/>
<br/>

#### PUT
<img src="https://user-images.githubusercontent.com/55985137/85400384-4b844100-b593-11ea-99ea-104696c36133.PNG" alt="updateProduct" width="80%"/>
<br/>
<br/>

#### DELETE

<img src="https://user-images.githubusercontent.com/55985137/85400204-08c26900-b593-11ea-8790-1f2c57752f68.PNG" alt="deleteProduct" width="80%"/>
<br/>
<br/>