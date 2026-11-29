## [1]. Backend language and framework choice
Date: 2026-09-26
Status: Superseded by [7]
Context: I need to build a small-medium project with an SQLite database where we have read/write. The stack should be for rapid development, and ready for feature division.
Decision: The stack that will be used for this project is python as the programming langauge, due to the fact that is really commmon, and is the one in which we have more experience in classes. Then Flask as the microframework since it gives a lot of freedom to organize the project in blueprint without adding extra things. SQLite for the database.
Alternatives considered: Django can work great for a really big project, but may be overengineering for this one. It work really good, the problem is that it adds an extra step nto blueprint creations, and is not as flexible. 
Consequences: The project will be really light, and structured with its dependencies. But this project needs to be organized in order to have the two feature working almost independent. 


## [2]. How you scoped your two feature domains to be independently modularizable
Date: 2026-09-26
Status: Decided
Context: The system needs at least two independent features, where they could work together. But the domains can interact through clearly defined interfaces without depending on each other's internal implementation. In order to achieve this we need to consider how we are going to organize the project, and how each feature is connected with the database.
Decision: I chose that the project will be organized by feature, so each feature will have its own folder. One will have the funtionality of the catalog and stock, and the other one will be to manage the orders. Each of them will have its own routes, models, flask blueprints, and business logic.
Alternatives considered: Another alternative that we had was to organized the project by layers, where we organize the code depending on what it does, not its business logic. Like all routes togther, all database models together. But this is mixing the two features.
Consequences: Dividing the project into package by feature establishes clear boundries between each feature, which makes easy to unit test each module. The tradeoff is that we could have some code duplication between each module.


## [3]. A data-model/schema decision in SQLite
Date: 2026-09-28
Status: Superseded by [7]
Context: We need to define the schema for clearance and persistance inside the users (vendors) table, for catalog table, and sales tables. The system should enforce relational integrity, while having a legal picture of the orders, ensuring that historical records remain immutable even if a product changes.
Decision: I am going to use a relational database with SQLite to model the vendors and clients orders and catalog visibility. I decided that the table orderDetails is going to have not only the Foreign Key of  'id_product', but due to store historical snapshots we are going to have also the product information such as: 'code', 'description', and 'unit_price' at the moment of the sale.
Alternatives considered: An alternative that I had was to use only the Foreign Key of the product in the orderDetails, but if the product changes its price or something else, there would not be a legal picture of what was really sold.
Consequences: Now we have a good approach of relational data, and wrting or retrieveng. The only trade-off is that we are going to have some duplication of data inside the orderDetails.

vendors{
    int vendor_id autoincrement, 
    string name,
    string last_name,
    string mail unique,
    string password hash,
    int active
}

clients{
    int client_id autoincrement,
    string name, 
    string ubicacion, 
    string mail, 
    string cedula juridica, 
    int vendor_id
}

products{
    int id_product autocrement,
    string code unique,
    string description,
    int quantity,
    int active, 
    float price
}

orders{
    int id_order autoincrement,
    int vendor_id,
    int client_id, 
    string date
}

orderDetails{
    int id_orderDetail autoincrement,
    int id_order, 
    int id_product, 
    string code, 
    string description,
    int quantity, 
    float unit_price,
    float subtotal
}


## [4]. Your testing approach
Date: 2026-10-04
Status: Superseded by [9]
Context: To state that the program works good, is not only that the happy path works. We need to test each part, we could do unit testing, integration, and E2E. To measure the amount of coverage we have in testing is from all the lines we have how many are running when we test? And for this specific projetc we need at least 70% tested code. 
Decision: The decision I made was to have a temporary database only for the testing and for each test we have the template. Then the service funtions are easy to try, since we know the parameters, and the returns, so we only need to cll them and assert. And for the routes (APIs) what I did was to create a simulation of a client or running aplication and call each route individualy passing some of the arguments that it needs. So I prioritized all /service.py and tryied to have all the /routes.py, what I could not prioritize was rase value of change == 0, because we cant try that, breaking the database, or making change in it while using the app. 
Alternatives considered: For testing there are many alternative ways to do each thing, for instance if we want the routes to be unit test instead of integration testing we could mock them. So we could mock the entire process (input, functions, output) and we do not need to run an API call. And another alternative that I had was to use the real database to try the project.
Consequences: The consecuences of choosing which alternative to use, is if you want to also check states, or cookies probably is a good idea to use a client. But if you want to only try the functionality, and know wheres the exact location of the error it is a better option to use 100% mocking. The reason we did not use the real db was because it was dynamic, so each try we tested the program the assertions where giving different results. While having a template db makes the answers always teh same. 


## [5]. One thing you deliberately chose not to build
Date: 2026-10-04
Status: Decided
Context: When I planed this aplication in the planing stage, I was thinking of what features I could add. Obvously I thought of many ideas which could work great for this project.
Decision: I thought of making a vector database within the products description. So we could recomend people similar object to the ones they are looking for. Since I was trying to create the whole project by my self, almost without AI copy/paste, so it was difficult to advance a lot in one day. And this was the first class where we needed to create APIs or do something else than just algorithms in python. 
Alternatives considered: What we are doing right now is when searching for a product we just show products with same letters as the one the vendor (client) is searching.
Consequences: The application is running good y a happy path, but I think if this was a real aplication it will give a lot profit to the business to have the vector database for recomendation. Due to the fact that if they get out of stock of one specific products, but they have a really similar one. They could sell the that is really similar instead of loosing the order.


## [6]. Splitting the monolith into catalog and sales services: did ADR-2 hold?
Date: 2026-11-22
Status: Decided
Context: For the assignment 2 I needed to use a microservice architecture in order to deploy my application. For the ADR-2 I planned to use monolith in order to divide both services (Sales, and Catalog). The division worked, but there was not fully independence between them, matter a fact some functions from sales updated tables that where mainly used in catalog. 
Decision: I splitted following the two services I used for ADR-2, but now the catalog microservice own the products table. The sales service owns vendores, clients, orders and orderDetails, and is the one in chrage of authetication, since the vendors (users) table is inside the service. POST /login returns a signed token using itsdangerous, so that both services can verify that the user is login, using similar structure that before with the login_required decorator. The only cross-seam on the server is the checkout, since it reservces products inside the catalog service, and return the code, description, and price, that sales will store in the orders, and orderDetails snapshot. The cart summary is a client-side flow, where the static UI asks catalog for the current price. The call to catalog has a two seccond tiemout, and if catalog doesn't answer sales will return 503, if saving the order fails after the stock was reserved, the sales will release which give the stock back. This happens because there is no transaction across the to databases.
Alternatives considered: Two alternatives that I had was using Auth as a third service, but the instructions said that we needed two microservices. And the one I thought had more sense to have it in was sales. And the other option was that Catalog validates the token within Sales in every single request. But this will make catalog fully dependent on Sales, and in microservices we should have full independence between each service.
Consequences: If we turn on both services, plus the static UI. We get the app working the same as it did before. But we could also turn on only one service, and everything related to it will be running, and working properly. The costs are that the token and database code is duplicated in both services, both services must have the same TOKEN_SECRET, a token cannot be cancelled before it expires (8 hours), and the checkout now depends on the network.
Did ADR-2 Hold? For the data, yes. Every table moved to exactly one service and the business functions (get_available_products, authenticate_vendor, get_clients_by_vendor) barely changed. For the code, no. The sales domain was reading and writing the catalog's table, and that had to become HTTP endpoints (reserve and release).


## [7]. Data ownership and schema changes after the split: one database per service with versioned migrations
Date: 2026-11-24
Status: Decided
Context: Before changing the archicteture we had the monoltih, where every table lived in one SQLite file. We didn't had any service divison in the database, so orderDetails had a FOREIGN KEY to products and the checkout subtracted stock and saved the order inside one transaction. After changing it to microservices, products table is inside the catalog, and orders is inside sales. In Azure each of the services has its own Azure SQL database. 
Decision: Now in microservices, each service can work in full independe of the other, refering that each has its own database and its own logic. The catalog_user can only open the catalog database, and the sales_user can only access the sales database. I removed the FOREEIGN KEY from orderDetails.id_products, so it is now a plain id, and the snapshot is what keeps the order correct. Now we moved the rule of stock can never be negative into catalog's database, and reserve_stock substract with one atomic update. We maintain integrity across both databases, because if something fails after the stock is reserved, we can call release, that is a function to undo the resrevtaion. The schema changes are versioned SQL files in migration. On startup, we run run_migration, and it creates a schema_migration table, and records the version.
Alternatives considered: The ideas I had where specially for migration, due to the fact that I belive the only method to splt the services, into two independent microservices is having two databases, one for each service. Recreating the tables on every deploy, is simpler, but deltes the production data. Or the other option is to use a migration tool, this could be a good idea for a complete solution, but they usually need more configuration or different tools that I am not using. 
Consequences: The consequences of having two independent databases, is that each of the services can change the schema and be deployed alone. And a bug in one service cannot touch the other data. Now even if our complete project uses both services, we need to treat its data as two different, so now we dont have any FOREIGN KEY or concrete relation in products and orderDetails. And if the catalog service get down, and we need to release a reserve, we could have an error substracting.
Recovery plan for a bad migration: Each migration runs in its own transactions, so if it fails it is rolled back and its version is not saved in schema_migrations, and the database stays the same as before. If the new container fails in the CD run, we should see the error in actions and Container App logs. If a migration ran, but the data is damaged, then Azure SQL point-in-time restore can bring the database back to the moment before the deploy. I never edit a migration that was already applied; to fix it, I write a new numbered migration (forward fix) and deploy it with a normal PR.


## [8]. Serverless hosting on Azure: scale to zero for the containers and the databases
Date: 2026-11-26
Status: Decided
Context: The app should be public in Azure, with the resources consuming only what is being used, and it must stay reachable at the public URL, even though nothing is running when nobody uses it. I created my resource group rg-abefeler-ieu2024, with the region in germanywestcentral.
Decision: For the UI I am using a static website storage, it only serves files, there is no server. Each of the services is an Azure Container App that has an environment. The data is stored in Azure SQL logical server, with serverless database per service, and local backups. for this I am using the free service, so it has an auto-pause of 60 min and a size of 32 GB. The brief asks for 15 minutes and 2 GB, but the free offer fixes these values. The pipline logs in with a managed identity through OIDC, which has Contributor only on my resource group and Storage Blob Data Contributor on the UI storage. When nobody is using the application the container are at 0 replicas and the databases are paused, so the cost is almost 0. When it is used, it charges per second of vCPU and memory and the databases use the free vCore seconds. I am also using Log Analytics workspace that Azure creates, and it charges per GB of logs, and my logs are one line per request, so should be really cheap.
Alternatives considered: I could use a Static Web App for the UI or a Storage account with static website. I used the storage account because the deployment guide for my own subscription uses it, it is also pay per use, and the same managed identity can upload the files. I could also keep min replicas at 1, which removes the cold start, but then one container is always on and I pay the whole month even with no users. For the region I could choose between switzerlandnorth, denmarkeast, polandcentral, italynorth and germanywestcentral, and I used germanywestcentral for everything.
Consequences: The app costs almost nothing, but the first user after a while waits up to about a minute, and the UI has to explain it. If the usage was 100 times more, I would need to change the min replicas to 1 or more so that users do not wait for cold starts. I will definitely add more gunicorn workers, and a longer auto-pause delay for the database. I will probably change to a private networking between sales and catalog instead of public HTTPS. With max replicas above 1, two containers could run the migrations at the same time, so the migrations would have to move out of startup into a separate step in the pipeline, before the new version starts.
Scale to zero consequences: The first request after idle has to start the container, which is the cold start. It may find the database paused, and it could take around a minute to resume. Meanwhile the connection fails with error 40613, so get_connection() retries with a growing wait (DB_CONNECT_RETRIES=10 and DB_RETRY_DELAY_S=3 on Azure). Sales waits for catalog 10 seconds instead of 2, and the UI waits for 30 and shows a "the service is starting" message when Azure answers its own 503, and the CD health checks retries /health for about 6 minutes before failing the run. Migrations run when the app starts, and this is only safe because max replicas is 1 and gunicorn has 1 worker, so they never run twice at the same time.


## [9]. Pipeline and testing: what CI checks before anything is deployed
Date: 2026-11-28
Status: Decided
Context: When we push a commit, or when we create a pull request we need to check that the new code works correctly. Becuase every merge to main is directly deployed to Azure automatically, so the pipeline is the only thing that stops a broken change drom reaching the public URL. Also when we changed the architecture from monolith, to microservices we got a few different possibilities of problems, for instance the HTTp call from sales to catalog.
Decision: The decision was to run the CI.yml on every push and pull request, and cd.yml when deploying, to verify that nothing goes directly to Azure without passing it. CI is incharge of checking for errors, unused imports, running the tests for each service against a real SQL Server in Docker, coverage of the tests, the docker build of both images, the OpenAPI files, and system.yaml against the system. After the depoyment the CD checks the /health of each servcie until they return ok, or the run fails for 6 minutes. The cross-seam test start a real HTTP server in a thread with werkzeug, which actas as a catalog, and points the URL to it. Then Sales sends a real HTTP request to the other service, and it checks that the token is forwarded, that a 409 from catalog becomes a 409, that a slow catalog times out and returns 503, that a catalog that is down returns 503, and that if saving the order fails, sales calls release.
Alternatives considered: To run the cross-seam test we had two options, the first to run the full docker-compose, so the real program. The problem uis in this way it is really difficult to try errors. So I chose the other option, which was to create a small server that mocks the catalog, that works without a database, but answers every request with a direct order.Both the stub and the real catalog follow the same OpenAPI file, so the contract is the same. I also chose a real SQL Server instead of SQLite, because the SQL is different (TOP, OUTPUT INSERTED, %s), so only SQL Server proves that the code works in Azure.
Consequences: A change that breaks the app should never gets deployed. The CI does not test the real Azure services, two vendores reserving the last unit at the same time, load and performance, and the case where catalog goes down between the reserve and the release. The cost is that a CI run takes a few minutes, because it starts SQL Server.


## [10]. Not built: a message broker for the reserve and release between sales and catalog
Date: 2026-11-28
Status: Decided
Context: Right now there is a specific problem that could make our app fail. If we make an order, and the sales database could not store the order, the normal run would call /release in catalog and return the products. But if this case happens, and then catalog is down the products that were in that order will disapear.
Decision: My decision for this project was to use synchronous communication, and if catalog is down we send 503. I didn't use a message broker.
Alternatives considered: We could use the the Service Bus from azure to have the messages to store the message, and then when catalog is working we can call the /release. And the other option is to make a loop inside sales to try to call /release during a lapse of time to try to corrected. But the retries would live only in the memory of the container, so if the sales container stops (and with scale to zero it stops by itself), the release is lost anyway.
Consequences: Without having a message broker the system is simpler, cheaper and easier to test. The only problem is with some specific cases we could get an error, so depending on the purpose of the app, and the posibility of failing we should decide if a broker is worth it. For instance if we have many orders per minute, we could try to build it because that window happens often, or if we add more services and they need to react to an order. 