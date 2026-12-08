# MageSuite_RestApiLogger

## Overview

- Module: `MageSuite_RestApiLogger`
- Namespace: `MageSuite\RestApiLogger`
- Package: `creativestyle/magesuite-rest-api-logger`
- GitLab repo: `magesuite/rest-api-logger`
- Project: reusable MageSuite module
- Depends on (none declared in `etc/module.xml`):
  - `Magento_Webapi`: the plugged REST controller and response
  - `Magento_Integration`: foreign key `rest_api_log.integration_id` → `integration.integration_id`, integration filter in the grid
  - `MageSuite_ErpConnectorSubmenu` (composer requirement): parent menu `MageSuite_ErpConnectorSubmenu::submenu` (Sales > ERP Tools)
- Admin config: Stores > Configuration > Advanced > System, group `restapi_logger` ("Rest API Payload Logger")
- ACL: `MageSuite_RestApiLogger::rest_api_logger`, under `MageSuite_ErpConnector::general` (declared here and in magesuite-erp-connector)
- Config reader: `Helper/Configuration/RestLogger.php`

## Summary

Logs incoming REST API requests into the `rest_api_log` table (endpoint, method, client IP, payload, and optionally response code, response body and the calling integration), filtered by endpoint patterns and HTTP methods, by default only for requests made by integrations. Sensitive JSON fields are masked through configurable placeholders, content is cropped to a maximum length, and a daily cron deletes logs older than the retention period. Logs are browsed in an admin grid under System > Data Transfer and Sales > ERP Tools.

## Features

### 1. Request and response logging (MGS-5805, MGS-4625)

- Why: let the shop owner and support trace what ERP and other integrations send to the shop; MGS-5805 limited logging to integrations by default, MGS-4625 added the integration name to the grid
- Entry: `Plugin/Webapi/Controller/Rest/RestApiRequestLogger.php` `beforeDispatch` on `\Magento\Webapi\Controller\Rest` and `Plugin/Framework/Webapi/Rest/Response/RestApiResponseLogger.php` `afterSendResponse` on `\Magento\Framework\Webapi\Rest\Response` (`etc/di.xml`, global, sortOrder 10 each) → `Model/Command/CreateNewRestLog.php`
- Config (`system/restapi_logger/*`, defaults from `etc/config.xml`): `api_logging_enabled` `0`; `api_response_logging_enabled` `0`; `log_only_integration_request` `1` (default scope only); `http_request_methods_to_log` `GET,POST,PUT,DELETE`; `rest_endpoints_to_log` `*`; `rest_endpoints_to_skip` guest carts, `customers/isEmailAvailable`, `carts/mine/*`
- DB: `rest_api_log` (`endpoint`, `payload` longblob, `response_code`, `response` text, `http_method`, `ip_address`, `integration_id`, `timestamp`; indexes on method, IP, timestamp)
- Logic:
  - endpoint patterns are `fnmatch()` patterns against the request path info including `/rest/<store>/`; skip patterns win over log patterns
  - the request row is saved in `beforeDispatch`; the response plugin fills code, response and `integration_id` into the same row and saves it again
  - the response plugin does not check `log_only_integration_request`; it only acts when the request was logged, because both plugins share the `CreateNewRestLog` instance holding the row
- Gotchas:
  - `integration_id` is stored only by the response step, so with response logging off the grid's Integration column stays empty
  - `afterSendResponse` runs after the response was sent; a save error there (MGS-5888: response over the `text` column size) is thrown after the client got its answer
  - config is read in store scope, resolved from the store code in the REST URL

### 2. Masking and cropping (GNP-840, P2G-2934, MGS-5888)

- Entry: `Helper/RestLog/Replacer.php`, `Helper/RestLog/Placeholder.php`, `Helper/RestLog/Formatter.php`
- Config: `payload_placeholders`, default `password:*******`; `response_placeholders`, empty; `maximum_payload_length`, default `65000`
- Logic:
  - placeholders are lines `field_name:replacement`; every key with that name is replaced at any depth of the decoded JSON
  - content that is not a JSON object or array (form data, scalars like `123` or `"token"`) is logged unmasked (P2G-2934 fixed a TypeError on scalar JSON)
  - payload and response are cropped after masking to `maximum_payload_length - 1` characters (MGS-5888 added cropping of the response)
- Gotchas:
  - a cropped body is no longer valid JSON, so the grid preview shows `null` for it
  - the logs hold personal data of API traffic (addresses, emails) and, if anonymous endpoints are logged with response logging on, tokens returned as scalar JSON (e.g. `/V1/integration/admin/token`); keep the retention short

### 3. Admin grid

- Entry: route `restlogs/log/index` (`Controller/Adminhtml/Log/Index.php`), layout `view/adminhtml/layout/restlogs_log_index.xml`, UI component `view/adminhtml/ui_component/restlogs_log_listing.xml` with `Ui/DataProvider/RestLogDataProvider.php` → `Model/RestLogRepository.php::getList()`; menu entries in System > Data Transfer and Sales > ERP Tools (`etc/adminhtml/menu.xml`)
- Logic:
  - `Model/ResourceModel/RestLog/Collection.php::_afterLoad()` strips `/rest` from the endpoint and turns payload and response into HTML (first 100 characters plus a modal link with pretty-printed JSON); the modal JS is in `view/adminhtml/templates/log/modal.phtml`
  - the endpoint filter compares against `REPLACE(endpoint, '/rest', '')`
- Gotchas:
  - the payload and response columns use `ui/grid/cells/html` and the 100-character preview is not escaped, so HTML sent in a logged request or echoed in a response runs in the admin's browser (stored XSS)

### 4. Log cleanup (HAAR-4701)

- Entry: `Cron/LogsCleanup.php`, job `clean_rest_logs` (`etc/crontab.xml`, group `default`, `0 1 * * *`) → `Model/ResourceModel/RestLog::clean()` / `optimize()`
- Config: `logging_retention_period` (days), default `3`; `log_table_optimization_enabled`, default `0`
- Logic:
  - deletes rows older than the retention in batches of 100 IDs; HAAR-4701 added the `timestamp` index for this query
  - optional `OPTIMIZE TABLE` afterwards
- Gotchas:
  - the cron does nothing while `api_logging_enabled` is off, so rows logged before disabling are never cleaned
  - `optimize()` uses the raw table name `rest_api_log` instead of `getMainTable()`, so it fails with a table prefix

## Known inaccuracies

- `etc/module.xml` declares no `<sequence>`, although `db_schema.xml` adds a foreign key to the `integration` table and the menu uses `MageSuite_ErpConnectorSubmenu`
- `etc/db_schema.xml` index `referenceId`s (`INDEX_HTTP_METHOD`, `INDEX_IP_ADDRESS`, `INDEX_TIMESTAMP`) do not match the names in `etc/db_schema_whitelist.json` (`REST_API_LOG_*`)
- `README.md` only links to a Confluence page

## Tests

- `Test/Unit/Helper/RestLog/ReplacerTest.php`: scalar JSON unchanged, field masking
- `Test/Unit/Model/Command/CreateNewRestLogTest.php`: response cropping
- Not covered: plugins and their config checks, endpoint pattern matching, cleanup cron, grid rendering
