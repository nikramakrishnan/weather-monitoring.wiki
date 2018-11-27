**NOTE: This API is still under development and may undergo major changes without change in version number. This documentation may become **incomplete** or **incorrect** at any time, until this notice is removed.**  

A weather entry is a record of the weather data collected from sensors on the Arduino.


***
# Adding a Weather Data Entry

A weather entry can be added using the `/v1/input.php` endpoint.  

## Request

The request should be POST with `multipart/form-data` encoding.
```
POST /v1/input.php
     ?temp={temp}
     &humidity={humidity}
     &pm1={pm1}
     &pm2={pm2}
     &pm10={pm10}
     &mq135={mq135}
     &mq7={mq7}
     [&debug={value}]
```  

## Method URL
`/v1/input.php` 

### debug
**NOTE**: Will be only available in `Development` branch.
* 0 = Disable debug mode (default)
* 1 = Enable debug mode

## Response

The response generated will be in `JSON`.

### Sample Response
```
{
  "success": true,
}
```

### Debug Mode Enabled

name | type | description
---- | ---- | -----------
**debug** | **JSON Object** | **Contains debugging data which may include the following:**
mysql | string | Returns the MYSQL error when query fails

**Note**: Returned only with debug mode enabled.
