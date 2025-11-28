---
title: FastAPI v0.1.0
language_tabs:
  - shell: Shell
  - http: HTTP
  - javascript: JavaScript
  - ruby: Ruby
  - python: Python
  - php: PHP
  - java: Java
  - go: Go
toc_footers: []
includes: []
search: true
code_clipboard: true
highlight_theme: darkula
headingLevel: 2
generator: widdershins v4.0.1

---

<h1 id="fastapi">FastAPI v0.1.0</h1>

> Scroll down for code samples, example requests and responses. Select a language for code samples from the tabs above or the mobile navigation menu.

<h1 id="fastapi-genes">Genes</h1>

Endpoints only interacting with the Genes database table.

## get_names_genes_names_get

<a id="opIdget_names_genes_names_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /genes/names \
  -H 'Accept: application/json'

```

```http
GET /genes/names HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/genes/names',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/genes/names',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/genes/names', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/genes/names', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/genes/names");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/genes/names", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /genes/names`

*Get all gene names*

Returns a distinct list of all genes in the database

> Example responses

> 200 Response

```json
[
  "string"
]
```

<h3 id="get_names_genes_names_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|

<h3 id="get_names_genes_names_get-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Names Genes Names Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get Names Genes Names Get|[string]|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## get_id_genes_id_get

<a id="opIdget_id_genes_id_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /genes/id?name=string \
  -H 'Accept: application/json'

```

```http
GET /genes/id?name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/genes/id?name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/genes/id',
  params: {
  'name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/genes/id', params={
  'name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/genes/id', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/genes/id?name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/genes/id", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /genes/id`

*Get's gene id*

Returns id of gene matching the given gene name

Raises a 404 exception if unable to find a matching gene

<h3 id="get_id_genes_id_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|query|string|true|none|

> Example responses

> 200 Response

```json
0
```

<h3 id="get_id_genes_id_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|integer|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="fastapi-species">Species</h1>

Endpoints only interacting with the Species database table.

## get_names_species_names_get

<a id="opIdget_names_species_names_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /species/names \
  -H 'Accept: application/json'

```

```http
GET /species/names HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/species/names',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/species/names',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/species/names', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/species/names', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/species/names");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/species/names", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /species/names`

*Gets all species names*

Returns a distinct list of all species in the database

> Example responses

> 200 Response

```json
[
  "string"
]
```

<h3 id="get_names_species_names_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|

<h3 id="get_names_species_names_get-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Names Species Names Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get Names Species Names Get|[string]|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## get_id_species_id_get

<a id="opIdget_id_species_id_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /species/id?name=string \
  -H 'Accept: application/json'

```

```http
GET /species/id?name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/species/id?name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/species/id',
  params: {
  'name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/species/id', params={
  'name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/species/id', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/species/id?name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/species/id", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /species/id`

*Get's species id*

Returns id of species matching the given species name

Raises a 404 exception if unable to find a matching species

<h3 id="get_id_species_id_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|query|string|true|none|

> Example responses

> 200 Response

```json
0
```

<h3 id="get_id_species_id_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|integer|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## get_assemblies_species_assemblies_get

<a id="opIdget_assemblies_species_assemblies_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /species/assemblies?species_name=string \
  -H 'Accept: application/json'

```

```http
GET /species/assemblies?species_name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/species/assemblies?species_name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/species/assemblies',
  params: {
  'species_name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/species/assemblies', params={
  'species_name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/species/assemblies', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/species/assemblies?species_name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/species/assemblies", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /species/assemblies`

*Get's assemblies*

Returns the assembly for the given species name

Raises a 404 exception if unable to find a matching species

<h3 id="get_assemblies_species_assemblies_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|species_name|query|string|true|none|

> Example responses

> 200 Response

```json
{
  "assembly": "string"
}
```

<h3 id="get_assemblies_species_assemblies_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[Assembly](#schemaassembly)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="fastapi-conservation-scores">Conservation Scores</h1>

Endpoints only interacting with the ConservationScores and ConservationNucleotides database tables.

## get_histogram_data_conservation_scores_histogram_data_get

<a id="opIdget_histogram_data_conservation_scores_histogram_data_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /conservation_scores/histogram_data?species_name=string&gene_name=string \
  -H 'Accept: application/json'

```

```http
GET /conservation_scores/histogram_data?species_name=string&gene_name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/conservation_scores/histogram_data?species_name=string&gene_name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/conservation_scores/histogram_data',
  params: {
  'species_name' => 'string',
'gene_name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/conservation_scores/histogram_data', params={
  'species_name': 'string',  'gene_name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/conservation_scores/histogram_data', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/conservation_scores/histogram_data?species_name=string&gene_name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/conservation_scores/histogram_data", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /conservation_scores/histogram_data`

*Gets the histogram data*

Returns a list of tuples, containg in the format [nucleotide, phastcon_score, phylop_score]

The data returned is retreived for the provided gene and species name.
If unable to find a matching gene and species, will raise a 404 exception.

<h3 id="get_histogram_data_conservation_scores_histogram_data_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|species_name|query|string|true|none|
|gene_name|query|string|true|none|

> Example responses

> 200 Response

```json
[
  {
    "nucleotide": "string",
    "phastcon_score": 0,
    "phylop_score": 0
  }
]
```

<h3 id="get_histogram_data_conservation_scores_histogram_data_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get_histogram_data_conservation_scores_histogram_data_get-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Histogram Data Conservation Scores Histogram Data Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get Histogram Data Conservation Scores Histogram Data Get|[[HistogramData](#schemahistogramdata)]|false|none|none|
|» HistogramData|[HistogramData](#schemahistogramdata)|false|none|none|
|»» nucleotide|string|true|none|The single letter nucleotide|
|»» phastcon_score|number|true|none|The phastcon_score for this position|
|»» phylop_score|number|true|none|The phylop_score for this position|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="fastapi-regulatory-sequences">Regulatory Sequences</h1>

Endpoints mainly dealing with the RegulatorySequences database table.

## get_id_sequences_id_get

<a id="opIdget_id_sequences_id_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /sequences/id?species_name=string&gene_name=string \
  -H 'Accept: application/json'

```

```http
GET /sequences/id?species_name=string&gene_name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/sequences/id?species_name=string&gene_name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/sequences/id',
  params: {
  'species_name' => 'string',
'gene_name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/sequences/id', params={
  'species_name': 'string',  'gene_name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/sequences/id', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/sequences/id?species_name=string&gene_name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/sequences/id", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /sequences/id`

*Get's Regulatory Sequence id*

Returns id of regulatory sequence matching the given gene and species names

Raises a 404 exception if unable to find a sequence matching given gene and species

<h3 id="get_id_sequences_id_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|species_name|query|string|true|none|
|gene_name|query|string|true|none|

> Example responses

> 200 Response

```json
0
```

<h3 id="get_id_sequences_id_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|integer|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## get_sequence_sequences_sequence_get

<a id="opIdget_sequence_sequences_sequence_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /sequences/sequence?gene_name=string&species_name=string \
  -H 'Accept: application/json'

```

```http
GET /sequences/sequence?gene_name=string&species_name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/sequences/sequence?gene_name=string&species_name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/sequences/sequence',
  params: {
  'gene_name' => 'string',
'species_name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/sequences/sequence', params={
  'gene_name': 'string',  'species_name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/sequences/sequence', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/sequences/sequence?gene_name=string&species_name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/sequences/sequence", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /sequences/sequence`

*Get's full sequence of nucleotides*

Returns complete sequence of nucleotides matching given gene and species name.

Raises a 404 exception if unable to find a sequence matching given gene and species

<h3 id="get_sequence_sequences_sequence_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|
|species_name|query|string|true|none|

> Example responses

> 200 Response

```json
"string"
```

<h3 id="get_sequence_sequences_sequence_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## get_sequence_range_sequences_range_get

<a id="opIdget_sequence_range_sequences_range_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /sequences/range?gene_name=string&species_name=string&start=0&end=0 \
  -H 'Accept: application/json'

```

```http
GET /sequences/range?gene_name=string&species_name=string&start=0&end=0 HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/sequences/range?gene_name=string&species_name=string&start=0&end=0',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/sequences/range',
  params: {
  'gene_name' => 'string',
'species_name' => 'string',
'start' => 'integer',
'end' => 'integer'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/sequences/range', params={
  'gene_name': 'string',  'species_name': 'string',  'start': '0',  'end': '0'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/sequences/range', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/sequences/range?gene_name=string&species_name=string&start=0&end=0");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/sequences/range", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /sequences/range`

*Gets range of nucleotides*

Returns a segment of the stored nucleotide sequence starting and ending at the provided coordinares.

Raises a 400 exception if the start or end coordinates are not within the stored sequence of nucleotides.

<h3 id="get_sequence_range_sequences_range_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|
|species_name|query|string|true|none|
|start|query|integer|true|none|
|end|query|integer|true|none|

> Example responses

> 200 Response

```json
"string"
```

<h3 id="get_sequence_range_sequences_range_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## get_allignment_numbers_sequences_allignment_numbers_get

<a id="opIdget_allignment_numbers_sequences_allignment_numbers_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /sequences/allignment_numbers?gene_name=string \
  -H 'Accept: application/json'

```

```http
GET /sequences/allignment_numbers?gene_name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/sequences/allignment_numbers?gene_name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/sequences/allignment_numbers',
  params: {
  'gene_name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/sequences/allignment_numbers', params={
  'gene_name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/sequences/allignment_numbers', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/sequences/allignment_numbers?gene_name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/sequences/allignment_numbers", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /sequences/allignment_numbers`

*Get's dict of allignment numbers.*

Returns a dictionary mapping each species to their respective allignment numbers for the given gene name.

<h3 id="get_allignment_numbers_sequences_allignment_numbers_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|

> Example responses

> 200 Response

```json
{
  "property1": 0,
  "property2": 0
}
```

<h3 id="get_allignment_numbers_sequences_allignment_numbers_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get_allignment_numbers_sequences_allignment_numbers_get-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Allignment Numbers Sequences Allignment Numbers Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» **additionalProperties**|integer|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## get_genomic_coordinate_sequences_genomic_coordinate_get

<a id="opIdget_genomic_coordinate_sequences_genomic_coordinate_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /sequences/genomic_coordinate?gene_name=string&species_name=string \
  -H 'Accept: application/json'

```

```http
GET /sequences/genomic_coordinate?gene_name=string&species_name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/sequences/genomic_coordinate?gene_name=string&species_name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/sequences/genomic_coordinate',
  params: {
  'gene_name' => 'string',
'species_name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/sequences/genomic_coordinate', params={
  'gene_name': 'string',  'species_name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/sequences/genomic_coordinate', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/sequences/genomic_coordinate?gene_name=string&species_name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/sequences/genomic_coordinate", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /sequences/genomic_coordinate`

*Gets start and end coordinates for gene.*

Returns the start and end coordinates of the selected gene name for the given species name.

Raises 404 exception if unable to find sequence matching given gene and species.

<h3 id="get_genomic_coordinate_sequences_genomic_coordinate_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|
|species_name|query|string|true|none|

> Example responses

> 200 Response

```json
{
  "start": 0,
  "end": 0
}
```

<h3 id="get_genomic_coordinate_sequences_genomic_coordinate_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[GeonomicCoordinate](#schemageonomiccoordinate)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## get_sequence_coordinate_sequences_sequence_coordinate_get

<a id="opIdget_sequence_coordinate_sequences_sequence_coordinate_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /sequences/sequence_coordinate?gene_name=string&species_name=string \
  -H 'Accept: application/json'

```

```http
GET /sequences/sequence_coordinate?gene_name=string&species_name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/sequences/sequence_coordinate?gene_name=string&species_name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/sequences/sequence_coordinate',
  params: {
  'gene_name' => 'string',
'species_name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/sequences/sequence_coordinate', params={
  'gene_name': 'string',  'species_name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/sequences/sequence_coordinate', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/sequences/sequence_coordinate?gene_name=string&species_name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/sequences/sequence_coordinate", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /sequences/sequence_coordinate`

*Get's start and end for sequence*

Returns the start and end coordinates

<h3 id="get_sequence_coordinate_sequences_sequence_coordinate_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|
|species_name|query|string|true|none|

> Example responses

> 200 Response

```json
{
  "start": 0,
  "end": 0
}
```

<h3 id="get_sequence_coordinate_sequences_sequence_coordinate_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[GeonomicCoordinate](#schemageonomiccoordinate)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## get_all_sequence_coordinates_sequences_all_sequence_coordinates_get

<a id="opIdget_all_sequence_coordinates_sequences_all_sequence_coordinates_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /sequences/all_sequence_coordinates?gene_name=string \
  -H 'Accept: application/json'

```

```http
GET /sequences/all_sequence_coordinates?gene_name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/sequences/all_sequence_coordinates?gene_name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/sequences/all_sequence_coordinates',
  params: {
  'gene_name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/sequences/all_sequence_coordinates', params={
  'gene_name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/sequences/all_sequence_coordinates', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/sequences/all_sequence_coordinates?gene_name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/sequences/all_sequence_coordinates", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /sequences/all_sequence_coordinates`

*Get dictionary of coordinates*

Returns a dictionary mapping species names to the genomic start and end coordinates for the stored sequences.

<h3 id="get_all_sequence_coordinates_sequences_all_sequence_coordinates_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|

> Example responses

> 200 Response

```json
{
  "property1": {
    "start": 0,
    "end": 0
  },
  "property2": {
    "start": 0,
    "end": 0
  }
}
```

<h3 id="get_all_sequence_coordinates_sequences_all_sequence_coordinates_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get_all_sequence_coordinates_sequences_all_sequence_coordinates_get-responseschema">Response Schema</h3>

Status Code **200**

*Response Get All Sequence Coordinates Sequences All Sequence Coordinates Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» GeonomicCoordinate|[GeonomicCoordinate](#schemageonomiccoordinate)|false|none|none|
|»» start|integer|true|none|Start position of the sequence range|
|»» end|integer|true|none|End position of the sequence range|

<aside class="success">
This operation does not require authentication
</aside>

## get_all_geonomic_coordinates_sequences_all_geonomic_coordinates_get

<a id="opIdget_all_geonomic_coordinates_sequences_all_geonomic_coordinates_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /sequences/all_geonomic_coordinates?gene_name=string \
  -H 'Accept: application/json'

```

```http
GET /sequences/all_geonomic_coordinates?gene_name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/sequences/all_geonomic_coordinates?gene_name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/sequences/all_geonomic_coordinates',
  params: {
  'gene_name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/sequences/all_geonomic_coordinates', params={
  'gene_name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/sequences/all_geonomic_coordinates', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/sequences/all_geonomic_coordinates?gene_name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/sequences/all_geonomic_coordinates", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /sequences/all_geonomic_coordinates`

*Get dictionary of gene coordinates*

Returns a dictionary mapping species names to the genomic start and end coordinates of the gene for the stored sequences.

<h3 id="get_all_geonomic_coordinates_sequences_all_geonomic_coordinates_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|

> Example responses

> 200 Response

```json
{
  "property1": {
    "start": 0,
    "end": 0
  },
  "property2": {
    "start": 0,
    "end": 0
  }
}
```

<h3 id="get_all_geonomic_coordinates_sequences_all_geonomic_coordinates_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get_all_geonomic_coordinates_sequences_all_geonomic_coordinates_get-responseschema">Response Schema</h3>

Status Code **200**

*Response Get All Geonomic Coordinates Sequences All Geonomic Coordinates Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» GeonomicCoordinate|[GeonomicCoordinate](#schemageonomiccoordinate)|false|none|none|
|»» start|integer|true|none|Start position of the sequence range|
|»» end|integer|true|none|End position of the sequence range|

<aside class="success">
This operation does not require authentication
</aside>

## get_sequence_offsets_sequences_sequence_offsets_get

<a id="opIdget_sequence_offsets_sequences_sequence_offsets_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /sequences/sequence_offsets?gene_name=string \
  -H 'Accept: application/json'

```

```http
GET /sequences/sequence_offsets?gene_name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/sequences/sequence_offsets?gene_name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/sequences/sequence_offsets',
  params: {
  'gene_name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/sequences/sequence_offsets', params={
  'gene_name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/sequences/sequence_offsets', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/sequences/sequence_offsets?gene_name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/sequences/sequence_offsets", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /sequences/sequence_offsets`

*Gets alligned offsets from zero*

Returns offsets from zero in a dictionary mapped to each species, along with the maximum value of the sequences.

The sequences are alligned along the start of the gene in each species's sequence, and then shifted so the smallest value is at zero.

<h3 id="get_sequence_offsets_sequences_sequence_offsets_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|

> Example responses

> 200 Response

```json
{
  "offsets": {
    "property1": 0,
    "property2": 0
  },
  "max_value": 0
}
```

<h3 id="get_sequence_offsets_sequences_sequence_offsets_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[Offsets](#schemaoffsets)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## get_mapped_nucleotides_sequences_mapped_nucleotides_get

<a id="opIdget_mapped_nucleotides_sequences_mapped_nucleotides_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /sequences/mapped_nucleotides?gene_name=string&species_name=string&start=0&end=0&show_letters=true \
  -H 'Accept: application/json'

```

```http
GET /sequences/mapped_nucleotides?gene_name=string&species_name=string&start=0&end=0&show_letters=true HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/sequences/mapped_nucleotides?gene_name=string&species_name=string&start=0&end=0&show_letters=true',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/sequences/mapped_nucleotides',
  params: {
  'gene_name' => 'string',
'species_name' => 'string',
'start' => 'integer',
'end' => 'integer',
'show_letters' => 'boolean'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/sequences/mapped_nucleotides', params={
  'gene_name': 'string',  'species_name': 'string',  'start': '0',  'end': '0',  'show_letters': 'true'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/sequences/mapped_nucleotides', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/sequences/mapped_nucleotides?gene_name=string&species_name=string&start=0&end=0&show_letters=true");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/sequences/mapped_nucleotides", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /sequences/mapped_nucleotides`

*Gets a proccessed list of nucleotides*

Returns a list of numbers and strings, where the numbers represent widths and add up to 100, and the strings are the nucleotide for that segment.

This is for use in a component in the fronted.
If show_letters is passed as true than nucleotides of the same type that are next to each other will not be combined so that they show up better when displayed in the frontend.

<h3 id="get_mapped_nucleotides_sequences_mapped_nucleotides_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|
|species_name|query|string|true|none|
|start|query|integer|true|none|
|end|query|integer|true|none|
|show_letters|query|boolean|true|none|

> Example responses

> 200 Response

```json
[
  {
    "type": "string",
    "width": 100
  }
]
```

<h3 id="get_mapped_nucleotides_sequences_mapped_nucleotides_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get_mapped_nucleotides_sequences_mapped_nucleotides_get-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Mapped Nucleotides Sequences Mapped Nucleotides Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get Mapped Nucleotides Sequences Mapped Nucleotides Get|[[NucleotideSegment](#schemanucleotidesegment)]|false|none|none|
|» NucleotideSegment|[NucleotideSegment](#schemanucleotidesegment)|false|none|none|
|»» type|string|true|none|single char representing a nucelotide letter|
|»» width|number|true|none|Width percentage (0-100)|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="fastapi-regulatory-elements">Regulatory Elements</h1>

Endpoints mainly dealing with any of the regulatory element tables, namely the tables EnhancersPromoters, TranscriptionFactorBindingSites, and Variants

## get_all_TFBS_elements_all_TFBS_get

<a id="opIdget_all_TFBS_elements_all_TFBS_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /elements/all_TFBS?gene_name=string \
  -H 'Accept: application/json'

```

```http
GET /elements/all_TFBS?gene_name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/elements/all_TFBS?gene_name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/elements/all_TFBS',
  params: {
  'gene_name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/elements/all_TFBS', params={
  'gene_name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/elements/all_TFBS', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/elements/all_TFBS?gene_name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/elements/all_TFBS", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /elements/all_TFBS`

*Gets all TFBS in given gene*

Returns a distinct list of strings, which are the names of all transcription factor binding sites found for the given gene name.

<h3 id="get_all_tfbs_elements_all_tfbs_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|

> Example responses

> 200 Response

```json
[
  "string"
]
```

<h3 id="get_all_tfbs_elements_all_tfbs_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get_all_tfbs_elements_all_tfbs_get-responseschema">Response Schema</h3>

Status Code **200**

*Response Get All Tfbs Elements All Tfbs Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get All Tfbs Elements All Tfbs Get|[string]|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## get_all_variants_elements_all_variants_get

<a id="opIdget_all_variants_elements_all_variants_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /elements/all_variants?gene_name=string \
  -H 'Accept: application/json'

```

```http
GET /elements/all_variants?gene_name=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/elements/all_variants?gene_name=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/elements/all_variants',
  params: {
  'gene_name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/elements/all_variants', params={
  'gene_name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/elements/all_variants', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/elements/all_variants?gene_name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/elements/all_variants", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /elements/all_variants`

*Gets all variants in given gene*

Returns a distinct list of all the variants in the given gene represented as strings.

<h3 id="get_all_variants_elements_all_variants_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|

> Example responses

> 200 Response

```json
[
  "string"
]
```

<h3 id="get_all_variants_elements_all_variants_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get_all_variants_elements_all_variants_get-responseschema">Response Schema</h3>

Status Code **200**

*Response Get All Variants Elements All Variants Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get All Variants Elements All Variants Get|[string]|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## get_variants_dict_elements_variants_dict_post

<a id="opIdget_variants_dict_elements_variants_dict_post"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /elements/variants_dict?gene_name=string&species_name=string \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
POST /elements/variants_dict?gene_name=string&species_name=string HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '[
  "string"
]';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/elements/variants_dict?gene_name=string&species_name=string',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.post '/elements/variants_dict',
  params: {
  'gene_name' => 'string',
'species_name' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.post('/elements/variants_dict', params={
  'gene_name': 'string',  'species_name': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/elements/variants_dict', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/elements/variants_dict?gene_name=string&species_name=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/elements/variants_dict", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /elements/variants_dict`

*Gets a dictionary mapping species to their variants.*

Returns a dictionary of species names to a distinct list of all variants found for the given gene and species.
 Additionally only returns variants in the given variant list.

> Body parameter

```json
[
  "string"
]
```

<h3 id="get_variants_dict_elements_variants_dict_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|
|species_name|query|string|true|none|
|body|body|array[string]|true|none|

> Example responses

> 200 Response

```json
{
  "variants": {
    "property1": [
      {
        "type": "string",
        "chromosome": 0,
        "start": 0,
        "end": 0
      }
    ],
    "property2": [
      {
        "type": "string",
        "chromosome": 0,
        "start": 0,
        "end": 0
      }
    ]
  }
}
```

<h3 id="get_variants_dict_elements_variants_dict_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[VariantsDict](#schemavariantsdict)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## get_filtered_variants_elements_filtered_variants_post

<a id="opIdget_filtered_variants_elements_filtered_variants_post"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /elements/filtered_variants?gene_name=string&species_name=string&start=0&end=0 \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
POST /elements/filtered_variants?gene_name=string&species_name=string&start=0&end=0 HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '[
  "string"
]';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/elements/filtered_variants?gene_name=string&species_name=string&start=0&end=0',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.post '/elements/filtered_variants',
  params: {
  'gene_name' => 'string',
'species_name' => 'string',
'start' => 'integer',
'end' => 'integer'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.post('/elements/filtered_variants', params={
  'gene_name': 'string',  'species_name': 'string',  'start': '0',  'end': '0'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/elements/filtered_variants', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/elements/filtered_variants?gene_name=string&species_name=string&start=0&end=0");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/elements/filtered_variants", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /elements/filtered_variants`

*Gets all variants in the given gene and species, filtered by given list.*

Returns a list of Elements for the given gene and species names.
 Additionally only returns elements that are present in the given list.
 Ommits elements not present in the given range.

> Body parameter

```json
[
  "string"
]
```

<h3 id="get_filtered_variants_elements_filtered_variants_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|
|species_name|query|string|true|none|
|start|query|integer|true|none|
|end|query|integer|true|none|
|body|body|array[string]|true|none|

> Example responses

> 200 Response

```json
[
  {
    "type": "string",
    "chromosome": 0,
    "start": 0,
    "end": 0
  }
]
```

<h3 id="get_filtered_variants_elements_filtered_variants_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get_filtered_variants_elements_filtered_variants_post-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Filtered Variants Elements Filtered Variants Post*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get Filtered Variants Elements Filtered Variants Post|[[Element](#schemaelement)]|false|none|none|
|» Element|[Element](#schemaelement)|false|none|none|
|»» type|string|true|none|string representing what the element is|
|»» chromosome|integer|true|none|chromsome this element belongs too|
|»» start|integer|true|none|start of this element|
|»» end|integer|true|none|end of this element|

<aside class="success">
This operation does not require authentication
</aside>

## get_filtered_Enh_Prom_elements_filtered_Enh_Prom_post

<a id="opIdget_filtered_Enh_Prom_elements_filtered_Enh_Prom_post"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /elements/filtered_Enh_Prom?gene_name=string&species_name=string&start=0&end=0 \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
POST /elements/filtered_Enh_Prom?gene_name=string&species_name=string&start=0&end=0 HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '[
  "string"
]';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/elements/filtered_Enh_Prom?gene_name=string&species_name=string&start=0&end=0',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.post '/elements/filtered_Enh_Prom',
  params: {
  'gene_name' => 'string',
'species_name' => 'string',
'start' => 'integer',
'end' => 'integer'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.post('/elements/filtered_Enh_Prom', params={
  'gene_name': 'string',  'species_name': 'string',  'start': '0',  'end': '0'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/elements/filtered_Enh_Prom', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/elements/filtered_Enh_Prom?gene_name=string&species_name=string&start=0&end=0");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/elements/filtered_Enh_Prom", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /elements/filtered_Enh_Prom`

*Gets all Enhancers and Promoters in the given gene and species, filtered by given list.*

Returns a list of Elements for the given gene and species names.
 Additionally only returns elements that are present in the given list.
 Ommits elements not present in the given range.

> Body parameter

```json
[
  "string"
]
```

<h3 id="get_filtered_enh_prom_elements_filtered_enh_prom_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|
|species_name|query|string|true|none|
|start|query|integer|true|none|
|end|query|integer|true|none|
|body|body|array[string]|true|none|

> Example responses

> 200 Response

```json
[
  {
    "type": "string",
    "chromosome": 0,
    "start": 0,
    "end": 0
  }
]
```

<h3 id="get_filtered_enh_prom_elements_filtered_enh_prom_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get_filtered_enh_prom_elements_filtered_enh_prom_post-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Filtered Enh Prom Elements Filtered Enh Prom Post*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get Filtered Enh Prom Elements Filtered Enh Prom Post|[[Element](#schemaelement)]|false|none|none|
|» Element|[Element](#schemaelement)|false|none|none|
|»» type|string|true|none|string representing what the element is|
|»» chromosome|integer|true|none|chromsome this element belongs too|
|»» start|integer|true|none|start of this element|
|»» end|integer|true|none|end of this element|

<aside class="success">
This operation does not require authentication
</aside>

## get_filtered_TFBS_elements_filtered_TFBS_post

<a id="opIdget_filtered_TFBS_elements_filtered_TFBS_post"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /elements/filtered_TFBS?gene_name=string&species_name=string&start=0&end=0 \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
POST /elements/filtered_TFBS?gene_name=string&species_name=string&start=0&end=0 HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '[
  "string"
]';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/elements/filtered_TFBS?gene_name=string&species_name=string&start=0&end=0',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.post '/elements/filtered_TFBS',
  params: {
  'gene_name' => 'string',
'species_name' => 'string',
'start' => 'integer',
'end' => 'integer'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.post('/elements/filtered_TFBS', params={
  'gene_name': 'string',  'species_name': 'string',  'start': '0',  'end': '0'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/elements/filtered_TFBS', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/elements/filtered_TFBS?gene_name=string&species_name=string&start=0&end=0");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/elements/filtered_TFBS", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /elements/filtered_TFBS`

*Gets all Transcription Factor Binding Sites in the given gene and species, filtered by given list.*

Returns a list of Elements for the given gene and species names.
 Additionally only returns elements that are present in the given list.
 Ommits elements not present in the given range.

> Body parameter

```json
[
  "string"
]
```

<h3 id="get_filtered_tfbs_elements_filtered_tfbs_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|
|species_name|query|string|true|none|
|start|query|integer|true|none|
|end|query|integer|true|none|
|body|body|array[string]|true|none|

> Example responses

> 200 Response

```json
[
  {
    "type": "string",
    "chromosome": 0,
    "start": 0,
    "end": 0
  }
]
```

<h3 id="get_filtered_tfbs_elements_filtered_tfbs_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get_filtered_tfbs_elements_filtered_tfbs_post-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Filtered Tfbs Elements Filtered Tfbs Post*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get Filtered Tfbs Elements Filtered Tfbs Post|[[Element](#schemaelement)]|false|none|none|
|» Element|[Element](#schemaelement)|false|none|none|
|»» type|string|true|none|string representing what the element is|
|»» chromosome|integer|true|none|chromsome this element belongs too|
|»» start|integer|true|none|start of this element|
|»» end|integer|true|none|end of this element|

<aside class="success">
This operation does not require authentication
</aside>

## get_mapped_TFBS_elements_mapped_TFBS_post

<a id="opIdget_mapped_TFBS_elements_mapped_TFBS_post"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /elements/mapped_TFBS?gene_name=string&species_name=string&start=0&end=0 \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
POST /elements/mapped_TFBS?gene_name=string&species_name=string&start=0&end=0 HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '[
  "string"
]';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/elements/mapped_TFBS?gene_name=string&species_name=string&start=0&end=0',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.post '/elements/mapped_TFBS',
  params: {
  'gene_name' => 'string',
'species_name' => 'string',
'start' => 'integer',
'end' => 'integer'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.post('/elements/mapped_TFBS', params={
  'gene_name': 'string',  'species_name': 'string',  'start': '0',  'end': '0'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/elements/mapped_TFBS', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/elements/mapped_TFBS?gene_name=string&species_name=string&start=0&end=0");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/elements/mapped_TFBS", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /elements/mapped_TFBS`

*Gets a processed list of TFBS's.*

Returns a list of Segments, filtered by the given gene and species names, the given list, and the given range.

The segments containg data to be displayed and widths that add up to 100.
 Any area that does not contain an element will have a type of none.

> Body parameter

```json
[
  "string"
]
```

<h3 id="get_mapped_tfbs_elements_mapped_tfbs_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|
|species_name|query|string|true|none|
|start|query|integer|true|none|
|end|query|integer|true|none|
|body|body|array[string]|true|none|

> Example responses

> 200 Response

```json
[
  {
    "type": "string",
    "chromosome": 0,
    "width": 100,
    "start": 0,
    "end": 0
  }
]
```

<h3 id="get_mapped_tfbs_elements_mapped_tfbs_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get_mapped_tfbs_elements_mapped_tfbs_post-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Mapped Tfbs Elements Mapped Tfbs Post*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get Mapped Tfbs Elements Mapped Tfbs Post|[[Segment](#schemasegment)]|false|none|none|
|» Segment|[Segment](#schemasegment)|false|none|none|
|»» type|string|true|none|string representing what the element is|
|»» chromosome|integer|true|none|chromsome this element belongs too|
|»» width|number|true|none|Width percentage (0-100)|
|»» start|integer|true|none|start of this element|
|»» end|integer|true|none|end of this element|

<aside class="success">
This operation does not require authentication
</aside>

## get_mapped_Enh_Prom_elements_mapped_Enh_Prom_post

<a id="opIdget_mapped_Enh_Prom_elements_mapped_Enh_Prom_post"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /elements/mapped_Enh_Prom?gene_name=string&species_name=string&start=0&end=0 \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
POST /elements/mapped_Enh_Prom?gene_name=string&species_name=string&start=0&end=0 HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '[
  "string"
]';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/elements/mapped_Enh_Prom?gene_name=string&species_name=string&start=0&end=0',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.post '/elements/mapped_Enh_Prom',
  params: {
  'gene_name' => 'string',
'species_name' => 'string',
'start' => 'integer',
'end' => 'integer'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.post('/elements/mapped_Enh_Prom', params={
  'gene_name': 'string',  'species_name': 'string',  'start': '0',  'end': '0'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/elements/mapped_Enh_Prom', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/elements/mapped_Enh_Prom?gene_name=string&species_name=string&start=0&end=0");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/elements/mapped_Enh_Prom", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /elements/mapped_Enh_Prom`

*Gets a processed list of Enhancers and Promoters*

Returns a list of Segments, filtered by the given gene and species names, the given list, and the given range.

The segments containg data to be displayed and widths that add up to 100.
 Any area that does not contain an element will have a type of none.

> Body parameter

```json
[
  "string"
]
```

<h3 id="get_mapped_enh_prom_elements_mapped_enh_prom_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|
|species_name|query|string|true|none|
|start|query|integer|true|none|
|end|query|integer|true|none|
|body|body|array[string]|true|none|

> Example responses

> 200 Response

```json
[
  {
    "type": "string",
    "chromosome": 0,
    "width": 100,
    "start": 0,
    "end": 0
  }
]
```

<h3 id="get_mapped_enh_prom_elements_mapped_enh_prom_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get_mapped_enh_prom_elements_mapped_enh_prom_post-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Mapped Enh Prom Elements Mapped Enh Prom Post*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get Mapped Enh Prom Elements Mapped Enh Prom Post|[[Segment](#schemasegment)]|false|none|none|
|» Segment|[Segment](#schemasegment)|false|none|none|
|»» type|string|true|none|string representing what the element is|
|»» chromosome|integer|true|none|chromsome this element belongs too|
|»» width|number|true|none|Width percentage (0-100)|
|»» start|integer|true|none|start of this element|
|»» end|integer|true|none|end of this element|

<aside class="success">
This operation does not require authentication
</aside>

## get_mapped_Variants_elements_mapped_Variants_post

<a id="opIdget_mapped_Variants_elements_mapped_Variants_post"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /elements/mapped_Variants?gene_name=string&species_name=string&start=0&end=0 \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
POST /elements/mapped_Variants?gene_name=string&species_name=string&start=0&end=0 HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '[
  "string"
]';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/elements/mapped_Variants?gene_name=string&species_name=string&start=0&end=0',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.post '/elements/mapped_Variants',
  params: {
  'gene_name' => 'string',
'species_name' => 'string',
'start' => 'integer',
'end' => 'integer'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.post('/elements/mapped_Variants', params={
  'gene_name': 'string',  'species_name': 'string',  'start': '0',  'end': '0'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/elements/mapped_Variants', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/elements/mapped_Variants?gene_name=string&species_name=string&start=0&end=0");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/elements/mapped_Variants", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /elements/mapped_Variants`

*Gets a processed list of Variant's.*

Returns a list of Segments, filtered by the given gene and species names, the given list, and the given range.

The segments containg data to be displayed and widths that add up to 100.
 Any area that does not contain an element will have a type of none.

> Body parameter

```json
[
  "string"
]
```

<h3 id="get_mapped_variants_elements_mapped_variants_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|
|species_name|query|string|true|none|
|start|query|integer|true|none|
|end|query|integer|true|none|
|body|body|array[string]|true|none|

> Example responses

> 200 Response

```json
[
  {
    "type": "string",
    "chromosome": 0,
    "width": 100,
    "start": 0,
    "end": 0
  }
]
```

<h3 id="get_mapped_variants_elements_mapped_variants_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get_mapped_variants_elements_mapped_variants_post-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Mapped Variants Elements Mapped Variants Post*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get Mapped Variants Elements Mapped Variants Post|[[Segment](#schemasegment)]|false|none|none|
|» Segment|[Segment](#schemasegment)|false|none|none|
|»» type|string|true|none|string representing what the element is|
|»» chromosome|integer|true|none|chromsome this element belongs too|
|»» width|number|true|none|Width percentage (0-100)|
|»» start|integer|true|none|start of this element|
|»» end|integer|true|none|end of this element|

<aside class="success">
This operation does not require authentication
</aside>

# Schemas

<h2 id="tocS_Assembly">Assembly</h2>

<a id="schemaassembly"></a>
<a id="schema_Assembly"></a>
<a id="tocSassembly"></a>
<a id="tocsassembly"></a>

```json
{
  "assembly": "string"
}

```

Assembly

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|assembly|string|true|none|none|

<h2 id="tocS_Element">Element</h2>

<a id="schemaelement"></a>
<a id="schema_Element"></a>
<a id="tocSelement"></a>
<a id="tocselement"></a>

```json
{
  "type": "string",
  "chromosome": 0,
  "start": 0,
  "end": 0
}

```

Element

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|type|string|true|none|string representing what the element is|
|chromosome|integer|true|none|chromsome this element belongs too|
|start|integer|true|none|start of this element|
|end|integer|true|none|end of this element|

<h2 id="tocS_GeonomicCoordinate">GeonomicCoordinate</h2>

<a id="schemageonomiccoordinate"></a>
<a id="schema_GeonomicCoordinate"></a>
<a id="tocSgeonomiccoordinate"></a>
<a id="tocsgeonomiccoordinate"></a>

```json
{
  "start": 0,
  "end": 0
}

```

GeonomicCoordinate

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|start|integer|true|none|Start position of the sequence range|
|end|integer|true|none|End position of the sequence range|

<h2 id="tocS_HTTPValidationError">HTTPValidationError</h2>

<a id="schemahttpvalidationerror"></a>
<a id="schema_HTTPValidationError"></a>
<a id="tocShttpvalidationerror"></a>
<a id="tocshttpvalidationerror"></a>

```json
{
  "detail": [
    {
      "loc": [
        "string"
      ],
      "msg": "string",
      "type": "string"
    }
  ]
}

```

HTTPValidationError

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|detail|[[ValidationError](#schemavalidationerror)]|false|none|none|

<h2 id="tocS_HistogramData">HistogramData</h2>

<a id="schemahistogramdata"></a>
<a id="schema_HistogramData"></a>
<a id="tocShistogramdata"></a>
<a id="tocshistogramdata"></a>

```json
{
  "nucleotide": "string",
  "phastcon_score": 0,
  "phylop_score": 0
}

```

HistogramData

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|nucleotide|string|true|none|The single letter nucleotide|
|phastcon_score|number|true|none|The phastcon_score for this position|
|phylop_score|number|true|none|The phylop_score for this position|

<h2 id="tocS_NucleotideSegment">NucleotideSegment</h2>

<a id="schemanucleotidesegment"></a>
<a id="schema_NucleotideSegment"></a>
<a id="tocSnucleotidesegment"></a>
<a id="tocsnucleotidesegment"></a>

```json
{
  "type": "string",
  "width": 100
}

```

NucleotideSegment

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|type|string|true|none|single char representing a nucelotide letter|
|width|number|true|none|Width percentage (0-100)|

<h2 id="tocS_Offsets">Offsets</h2>

<a id="schemaoffsets"></a>
<a id="schema_Offsets"></a>
<a id="tocSoffsets"></a>
<a id="tocsoffsets"></a>

```json
{
  "offsets": {
    "property1": 0,
    "property2": 0
  },
  "max_value": 0
}

```

Offsets

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|offsets|object|true|none|Dictionary mapping species to their offsets alligned starting at zero|
|» **additionalProperties**|integer|false|none|none|
|max_value|integer|true|none|The rightmost value of all the alligned sequence (the leftmost will be zero)|

<h2 id="tocS_Segment">Segment</h2>

<a id="schemasegment"></a>
<a id="schema_Segment"></a>
<a id="tocSsegment"></a>
<a id="tocssegment"></a>

```json
{
  "type": "string",
  "chromosome": 0,
  "width": 100,
  "start": 0,
  "end": 0
}

```

Segment

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|type|string|true|none|string representing what the element is|
|chromosome|integer|true|none|chromsome this element belongs too|
|width|number|true|none|Width percentage (0-100)|
|start|integer|true|none|start of this element|
|end|integer|true|none|end of this element|

<h2 id="tocS_ValidationError">ValidationError</h2>

<a id="schemavalidationerror"></a>
<a id="schema_ValidationError"></a>
<a id="tocSvalidationerror"></a>
<a id="tocsvalidationerror"></a>

```json
{
  "loc": [
    "string"
  ],
  "msg": "string",
  "type": "string"
}

```

ValidationError

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|loc|[anyOf]|true|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|integer|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|msg|string|true|none|none|
|type|string|true|none|none|

<h2 id="tocS_VariantsDict">VariantsDict</h2>

<a id="schemavariantsdict"></a>
<a id="schema_VariantsDict"></a>
<a id="tocSvariantsdict"></a>
<a id="tocsvariantsdict"></a>

```json
{
  "variants": {
    "property1": [
      {
        "type": "string",
        "chromosome": 0,
        "start": 0,
        "end": 0
      }
    ],
    "property2": [
      {
        "type": "string",
        "chromosome": 0,
        "start": 0,
        "end": 0
      }
    ]
  }
}

```

VariantsDict

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|variants|object|true|none|dictionary mapping variant types to a list of positions in the given gene/species combo where those variants are|
|» **additionalProperties**|[[Element](#schemaelement)]|false|none|none|

