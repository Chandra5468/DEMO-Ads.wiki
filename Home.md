Welcome to the DEMO-Ads wiki!

ESTIMATED TIME : 4 to 6 month to build a proper tested and functional application.

**Launching Advertisements** from a single platform. For now considering Google Ads (Google search, display, PMAX), Meta Ads (Carousel, Reels).

TWO Portals to be created : 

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
    -> Tenant1.companywebsite.com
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

**Database should be designed to handle multi-tenant system...**
 
----------------------------------------------------------------------------------------------------------------------------------------------------

2. **Menus in portal**  (TIME ESTIMATION : 1 week for apis, db configurations and other)

   2.1 Dashboard

   2.2 Campaigns 

   2.3 Analytics (Need to try for Near Real time a delay by a day)

   2.4 Configurations (Configuring Credentials of Google, Meta, Linked in and X and storing in db with encryptions)


   APIS : 

    a) api/v1/menu This api will show menus based on user role, role configured in DB and coming from JWT. OR Simply put instead of configuring menus based on user role. In a tenant we can give all menus but only user with permissions can click be doing actions on that menu.

**Menus needs to be designed as per requirement**

-------------------------------------------------------------------------------------------------------------------------------------------------------


3. **RBAC** : Role based access - For user to perform action based on his permissions (actions)

      While onboarding new customers we can give admin role to the required person who will be able to launch advertisement campaigns (which are billed by google, meta)

      Rest role users like viewer or member can view which campaigns are launched. Can customize their website etc... opeartions.

     

----------------------------------------------------------------------------------------------------------------------------------------------------
4. Campaign Launching : 

     TWO MODES

     1. MANUAL Mode : Manually needs to select platform (google, meta ...), date range, target audience, location, timeline, assets upload + Other things to launch a campaign.

     2. AI Mode : 
            User prompt (launch advertisement for my chips or biscuts with a budget of 25,000 rupees. ) 
          AI Based on his industry, past advertisement history, and active platforms configured by customer (google, meta) will give suggestions which platform to prioritize and what should be the strategy + who should be target audience in a specific industry (Based on playbooks uploaded in Vector DB)


NOTE : In either modes (Manual or AI) we need to specify assets dimensions, limit etc... for images strict type, dimensions and sizes for google display/search strict headlines and descriptions along with ad redirection urls.

    **Google Ads** 
        **DOCUMENTATION** : [Documentation] : https://developers.google.com/google-ads/api
         Channels In Google Ads : https://developers.google.com/google-ads/api/docs/campaigns
           Channels are types of ads we can launch in google 
         1. Google Display : 
         2. Google Search : SEARCH
         3. Google PMAX: Performance Max (Search + Youtube + Display + ....) : Google itself allocates/distributes budget among all available google channels. Allowing advertisers all google ads inventory from a single campaign.
         4. Demand Gen : 
         5. Shopping

       NOTE : It is best recommended to read documentation and ask customer. Suppose if they choose google search -> Then we need to inform them weather they want to include google search partners (Need to dig a bit deeper into it). I mean based on channel selection we have to give them opt-in and opt-out options for each channel except Performance Max.
         


          FEW TERMS : 
            1. How much to spend (**CAMPAIGN Budget**)
            2. How Google should spend money (**Bidding Strategy**) : Choose based on what u want to achieve
                  2.1 For traffic: Use MaximizeClicks
                  2.2 For leads/sign-ups: Use MaximizeConversions with a TargetCpa
                  2.3 For ecommerce sales: Use MaximizeConversionValue with a TargetRoas
            3. **Target Audience** (Who should see the ads)

      CONFIGURATION STEPS : 
              1. We as a company should obtain Google Ads API **developer key**. The developer token is a 22‑character key from a Google Ads Manager (MCC) account required for all API calls. (Might take some time for google to approve)
                create or use an existing Google Ads Manager account (at the root of your hierarchy) and apply in the API Center to get a token.

              2. We need to register our company application with google  to get oauth details like client id and secret. Also create a redirect url and other things required for oauth validations by customers.

              3. Provide a menu in our application where customers will login/connect to google -> Where they will authorize our application to get access of access and refresh token.

              Note : Our steps Developer key, OAuth application registration and get client id and secret. Customer steps they need to connect using their google credentials we will get Authorization code. Using this code we will generate access token and refresh token. (Mostly refresh token never expires).

      SOME STEPS TO LAUNCH CAMPAIGNS IN GOOGLE ADS (BRIEF) : 
            1. Performance MAX (If user wants to launch a single advertisement campaign among all channels) : 
                  - You throw all assets (Images, Videos, Headlines, Logos) into one bucket (Asset Group). Google's AI automatically shuffles them and serves them on Search, Display, YouTube, Gmail, and Maps.
                  - Pros: Easiest for your users. Setup takes 5 minutes.
                  - Cons: Zero control by customer/application as google decided where the campaign budget goes.
                  - API Field: advertising_channel_type: 'PERFORMANCE_MAX'
                  - Needed things are Create Asset Groups (Containing raw creative assets headlines, images etc...) , Google's AI assembles the final ads in real-time to optimize them across different channels.

            2. (Search + Display + Demand Gen) All separate Google Ads Channels : These needs to be launched individually/separately
                - Search Campaign: Targets specific keywords (Text ads only).
                - Display Campaign: Targets specific websites/audiences (Image ads).
                - Demand Gen Campaign: Targets YouTube Shorts/Feeds (Video/Image ads).

                - Pros: Full control. You can set distinct budgets for each.
                - Cons: Complex UI. Your user has to set up 3 different things.
                - API Field: advertising_channel_type: 'SEARCH', 'DISPLAY', or 'DEMAND_GEN'

           API's execution order for Google Ads Channels (Keeping in mind of performance max so steps relfect the same) :
            1. Upload assets : Upload asset and get resource name back. : AssetID
            2. Create a budget : set a Daily Spending Limit. : Get Budget ID
                 - You also need to configure daily limit, delivery method : standard, explicitly_shared : true/false to share budget other campaigns.
            3. Now actual launching steps
                 Structure: Campaign -> Asset Group (No Ad Groups!)
                   3.1 Create Campaign : 
                         Service : CampaignService
                         Fields:
                           - advertising_channel_type: PERFORMANCE_MAX
                           - campaign_budget: budegetID
                           - status: PAUSED
                   3.2 Create Asset Group

                   3.3 Link Assets
            


    **META Ads**
        DOCUMENTATION : [https://developers.facebook.com/docs/marketing-api](https://developers.facebook.com/docs/marketing-api) 

    **LinkedIn Ads**

    **X Ads**


    A brief summary is : We need to do these configurations one time, i.e registering our app with google, meta and others so when customers do OAuth or other kind of signup on behalf them we can launch advertisements. Billing will be done on them.

    And we need to simplify the advertisement launching at our application for customers. It should be simple clicks, assets upload, launching advertisements and more.
             

-------------------------------------------------------------------------------------------------------------------------------------------------------


5. Analytics : Need to a do bit research on how to get analytical data for near real time analytics without latency. Need to store them in s3 or clickhouse or directly get results from Google or meta.


   Reason : Direct information can come google and meta, but we need to do a bit cleaning to refine and take required fields from google, meta analytics.
-------------------------------------------------------------------------------------------------------------------------------------------------------
6. Tech stack :
    6.1 Backend : Nodejs, jest (for unit tests) and express.
    6.2 Webserver : Nginx
    6.3 DB : mongo for client(tenant) configuration, users of a tenant, rbac, and more .... (keeping it simple for now)
    6.4 If needed use temporal for long running process like campaigns and other stuff (Optional).
    6.5 For analytics : 
         After launching an advertisement analytics like 
                                    - Number of views of ad
                                    - No of clicks of ad
                                    - Form fills and more 
         are available in individual platform (google, meta) accounts. We need to pull them into s3 after doing ETL (A bit data engineering part).
         Either we can load data in s3 and use Apache Doris (An OLAP database) to query s3 tables directly. OR Clickhouse or other Analytic engines
         But a clear one time approach is needed FOR ETL and keeping charges + Scale in mind. 
         NOTE : Even for few customers this data might be too high as no of advertisement viewers, clicks will be a lot.

----------------------------------------------------------------------------------------------------------------------------------------------------
