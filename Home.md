Welcome to the DEMO-Ads wiki!

**Launching Advertisements** from a single platform. For now considering Google Ads (Google search, display, PMAX), Meta Ads (Carousel, Reels).

TWO Platforms : 
1.  Advertisement Campaign Platform for Customers

2.  Admin View/Platform for Service Providers (US) to onboard customers.
    -> Admin view for
       2.1 Onboarding customers (Not going with subscription model. Only Admin onboarded tenants(clients and users) can access this portal)
       2.2 Making customer specific configuration like design, menu name change, pricing and discounting.

--------------------------------------------------------------------------------------------------------------------------------------------------
==================================================================================================================================================


1. **Tenant Config & Login** (Estimated Time : 3 Weeks - Login, logout, RBAC, Menus) + Tenant configuration loading
   In this approach of Admin onboarding a customer/tenant. Choosing **CNAME** in DNS(network solutions or others) of approach
    
***
 Tenant1.companywebsite.com
    -> Tenant2.companywebsite.com

   When user/customer loads their website we can give their specific template of webpage.
   Nginx can do the reverse proxy to appropriate UI page or a default page.
   In backend in mongo we can create db -> Master 
       Master 
         Collections : 
                      TenantInfo
                      Actions
                      Roles
                      RBAC
                      MENU
    
   APIs : 
             a) Get request : /api/v1/tenant/info
                 Load the customer template and other things when he enters cutsomer1.website.com, customer2.website.com As configured in TenantInfo
                 This is before login
             b) Login API : 
                    No SSO, No OAuth with OIDC or SAML. Simple Username Passwords. As these people are onboarded by us.
                   -> API : /api/v1/login 
                   -> Create a JWT and set it in Cookies using Backend. For every next api request need to send access_token in it.
                   -> Also add user role and actions(permissions of what things user can do) in this jwt. Based on login we will show his menus
                 ** DB_CUSTOMER_NAME :** 
                      In this database we will have collections like users.

                      
             c) Forget Password : While onboarding new users to tenant. We will keep a default password and ask them to click on forget password. So, they will keep their new passwords. (These passwords should be hashed)
                Then ask them to relogin
                  -> API : /api/v1/forgetpassword POST
                            And clear user cookies

 


2. **Menus in portal**
   2.1 Dashboard
   2.2 Campaigns 
   2.3 Analytics (Near Real time a delay by a day)
   2.4 Configurations (Configuring Credentials of Google and Meta and storing in db with encryptions)

   APIS : 
    api/v1/menu 
     This api will show menus based on user role, role configured in DB and coming from JWT. OR Simply put instead of configuring menus based on user role. In a tenant we can give all menus but only user with permissions can click be doing actions on that menu.

3. **RBAC** : Role based access 
      While onboarding new customers we can give admin role to the required person who will be able to launch advertisement campaigns (which are billed by google, meta)
      Rest role users like viewer or member can view which campaigns are launched. Can customize their website etc...


4. Campaign Launching APIs : 


5. Analytics : 



5. Tech stack :
    4.1 Backend : Nodejs, jest (for unit tests) and express.
    4.2 Webserver : Nginx
    4.3 DB : mongo for client(tenant) configuration, users of a tenant, rbac, and more .... (keeping it simple for now)
    4.4 For analytics : 
         After launching an advertisement analytics like 
                                    - No of views of ad
                                    - No of clicks of ad
                                    - Form fills and more 
         are available in individual platform (google, meta) accounts. We need to pull them into s3 after doing ETL (A bit data engineering part).
         Either we can load data in s3 and use Apache Doris (An OLAP database) to query s3 tables directly. OR Clickhouse or other Analytic engines
         But a clear one time approach is needed FOR ETL and keeping charges + Scale in mind. 
         NOTE : Even for few customers this data might be too high as no of advertisement viewers, clicks will be a lot.

5. 
