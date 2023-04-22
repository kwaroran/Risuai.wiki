# Headers

Headers must be in top of the script.

## //@risu-name (name)
**Required**

**Parameters**
* **`name`** (string): name of the plugin


_Able from 0.3.1_

## //@risu-arg (name) (type)

**Parameters**
* **`name`** (string): name of the argument
* **`type`** (string): type of the plugin, must be 'string' or 'int'

_multiple headers with same type is supported_

_Able from 0.3.1_

## //@risu-display-name (name)

**Parameters**
* **`name`** (string): display name of the plugin

_Able from 0.3.3_

# Functions

## risuFetch(url, arg)

**Parameters**
* **`url`** (string): request url
* **`arg`** (RisuFetchArg): request options

**Returns Promise<Object>**
* **`ok`** (boolean): is successfuly requested
* **`data`** (any): data of the response.

_Able from 0.3.1_

## getArg(key)

**Parameters**
* **`key`** (string): key of the argument. must been defined by header @risu-arg. must be like "<pluginname>::<key>"

**Example**
* `
const result = await getArg("examplePluginName::FirstArg")
`

**Returns Promise<String or Number or Null>**

_Able from 0.3.1_