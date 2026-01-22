# ServiceNow

ServiceNow REST APIs: Table API, JSONv2 web service, OAuth 2.0 authentication and table metadata inspection.

## Official documentation - API reference

- [Table API](https://docs.servicenow.com/bundle/utah-api-reference/pagex/integrate/inbound-rest/concept/c_TableAPI.html#title_table-GET) - CRUD over `/api/now/table/{tableName}`.
- [JSONv2 web service](https://docs.servicenow.com/bundle/utah-api-reference/page/integrate/inbound-other-web-services/concept/c_JSONv2WebService.html) - legacy but still common in integrations.
- [REST API implementation reference](https://docs.servicenow.com/bundle/utah-api-reference/page/build/applications/concept/api-implementation-reference.html)
- [REST API overview](https://docs.servicenow.com/bundle/utah-api-reference/page/build/applications/concept/api-rest.html)
- [REST API Explorer](https://docs.servicenow.com/bundle/utah-api-reference/page/integrate/inbound-rest/task/t_GetStartedAccessExplorer.html) - generate example requests against the instance.

## Authentication

- [REST OAuth example](https://docs.servicenow.com/bundle/washingtondc-api-reference/page/integrate/inbound-rest/reference/r_RESTOAuthExample.html)
- [OAuth 2.0 with inbound REST (developer blog)](https://www.servicenow.com/community/developer-blog/oauth-2-0-with-inbound-rest/ba-p/2278926)
- [Generating an access token (ITSM forum)](https://www.servicenow.com/community/itsm-forum/generating-access-token/m-p/779780)
- [Client credentials grant - generate an OAuth token (community)](https://www.servicenow.com/community/servicenow-ide-sdk-and-fluent/how-to-generate-oauth-token-with-grant-type-client-credentials/td-p/3252663)
- [Client credentials (Yokohama platform security docs)](https://www.servicenow.com/docs/bundle/yokohama-platform-security/page/integrate/authentication/concept/client-credentials.html)
- [View permissions for a user](https://docs.servicenow.com/bundle/washingtondc-platform-security/page/integrate/identity/task/view-permissions-for-a-user.html)

## Table metadata

- [Viewing the structures of tables and data sources (community)](https://www.servicenow.com/community/now-platform-forum/viewing-the-structures-of-tables-and-data-sources/td-p/2748811)
- [REST API to fetch all columns of a given table (community)](https://www.servicenow.com/community/developer-forum/rest-api-to-fetch-all-table-s-columns-for-a-given-table/m-p/1408768)
- [ServiceNow API endpoint (ScienceLogic SyncPacks)](https://docs.sciencelogic.com/latest/Content/Web_Content_Dev_and_Integration/IS_ServiceNow_SyncPacks/is_snow_app_c_snow_api_endpoint.htm)
