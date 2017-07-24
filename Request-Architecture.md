All the requests are POST-requests where all the parameters are sent in the body (x-www-form-urlencoded). Everyone can use the route and poi urls, but for the stats you'll need to be logged in as user in the android app.

# `/route/generate`

## Description
When using this request the server generates a route starting and ending in a certain coordinate and gives within the response the generated route.

## Body Structure
**lat**: coordinate latitude

**lon**: coordinate longitude

**tags**: the requested POI's

**type**: the response type. See the geojson.respond_path function for more details

# `/route/return`

## Description

## Body Structure

# `/route/return`

## Description

## Body Structure

# `/stats/check`

## Description

## Body Structure

# `/stats/update`

## Description

## Body Structure

# `/poi/coords`

## Description

## Body Structure

# `/poi/types`

## Description

## Body Structure

