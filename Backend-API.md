---
title: FastAPI v0.1.0
language_tabs:
  - python_Python: python_Python
language_clients:
  - python_Python: ""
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

## Get all gene names

<a id="opIdget_names_genes_names_get"></a>

> Code samples

`GET /genes/names`

Returns a distinct list of all genes in the database

> Example responses

> 200 Response

```json
[
  "string"
]
```

<h3 id="get-all-gene-names-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|

<h3 id="get-all-gene-names-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Names Genes Names Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get Names Genes Names Get|[string]|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## Get's gene id

<a id="opIdget_id_genes_id_get"></a>

> Code samples

`GET /genes/id`

Returns id of gene matching the given gene name

Raises a 404 exception if unable to find a matching gene

<h3 id="get's-gene-id-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|query|string|true|none|

> Example responses

> 200 Response

```json
0
```

<h3 id="get's-gene-id-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|integer|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="fastapi-conservation-scores">Conservation Scores</h1>

Endpoints only interacting with the ConservationScores and ConservationNucleotides database tables.

## Gets the histogram data

<a id="opIdget_histogram_data_conservation_scores_histogram_data_get"></a>

> Code samples

`GET /conservation_scores/histogram_data`

Returns a list of tuples, containg in the format [nucleotide, phastcon_score, phylop_score]

The data returned is retreived for the provided gene and species name.
If unable to find a matching gene and species, will raise a 404 exception.

<h3 id="gets-the-histogram-data-parameters">Parameters</h3>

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

<h3 id="gets-the-histogram-data-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="gets-the-histogram-data-responseschema">Response Schema</h3>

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

## Get's Regulatory Sequence id

<a id="opIdget_id_sequences_id_get"></a>

> Code samples

`GET /sequences/id`

Returns id of regulatory sequence matching the given gene and species names

Raises a 404 exception if unable to find a sequence matching given gene and species

<h3 id="get's-regulatory-sequence-id-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|species_name|query|string|true|none|
|gene_name|query|string|true|none|

> Example responses

> 200 Response

```json
0
```

<h3 id="get's-regulatory-sequence-id-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|integer|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## Get's full sequence of nucleotides

<a id="opIdget_sequence_sequences_sequence_get"></a>

> Code samples

`GET /sequences/sequence`

Returns complete sequence of nucleotides matching given gene and species name.

Raises a 404 exception if unable to find a sequence matching given gene and species

<h3 id="get's-full-sequence-of-nucleotides-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|gene_name|query|string|true|none|
|species_name|query|string|true|none|

> Example responses

> 200 Response

```json
"string"
```

<h3 id="get's-full-sequence-of-nucleotides-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## Gets range of nucleotides

<a id="opIdget_sequence_range_sequences_range_get"></a>

> Code samples

`GET /sequences/range`

Returns a segment of the stored nucleotide sequence starting and ending at the provided coordinares.

Raises a 400 exception if the start or end coordinates are not within the stored sequence of nucleotides.

<h3 id="gets-range-of-nucleotides-parameters">Parameters</h3>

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

<h3 id="gets-range-of-nucleotides-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## Get's dict of allignment numbers.

<a id="opIdget_allignment_numbers_sequences_allignment_numbers_get"></a>

> Code samples

`GET /sequences/allignment_numbers`

Returns a dictionary mapping each species to their respective allignment numbers for the given gene name.

<h3 id="get's-dict-of-allignment-numbers.-parameters">Parameters</h3>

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

<h3 id="get's-dict-of-allignment-numbers.-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get's-dict-of-allignment-numbers.-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Allignment Numbers Sequences Allignment Numbers Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» **additionalProperties**|integer|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## Gets start and end coordinates for gene.

<a id="opIdget_genomic_coordinate_sequences_genomic_coordinate_get"></a>

> Code samples

`GET /sequences/genomic_coordinate`

Returns the start and end coordinates of the selected gene name for the given species name.

Raises 404 exception if unable to find sequence matching given gene and species.

<h3 id="gets-start-and-end-coordinates-for-gene.-parameters">Parameters</h3>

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

<h3 id="gets-start-and-end-coordinates-for-gene.-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[GeonomicCoordinate](#schemageonomiccoordinate)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## Get's start and end for sequence

<a id="opIdget_sequence_coordinate_sequences_sequence_coordinate_get"></a>

> Code samples

`GET /sequences/sequence_coordinate`

Returns the start and end coordinates

<h3 id="get's-start-and-end-for-sequence-parameters">Parameters</h3>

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

<h3 id="get's-start-and-end-for-sequence-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[GeonomicCoordinate](#schemageonomiccoordinate)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## Get dictionary of coordinates

<a id="opIdget_all_sequence_coordinates_sequences_all_sequence_coordinates_get"></a>

> Code samples

`GET /sequences/all_sequence_coordinates`

Returns a dictionary mapping species names to the genomic start and end coordinates for the stored sequences.

<h3 id="get-dictionary-of-coordinates-parameters">Parameters</h3>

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

<h3 id="get-dictionary-of-coordinates-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get-dictionary-of-coordinates-responseschema">Response Schema</h3>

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

## Get dictionary of gene coordinates

<a id="opIdget_all_geonomic_coordinates_sequences_all_geonomic_coordinates_get"></a>

> Code samples

`GET /sequences/all_geonomic_coordinates`

Returns a dictionary mapping species names to the genomic start and end coordinates of the gene for the stored sequences.

<h3 id="get-dictionary-of-gene-coordinates-parameters">Parameters</h3>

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

<h3 id="get-dictionary-of-gene-coordinates-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="get-dictionary-of-gene-coordinates-responseschema">Response Schema</h3>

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

## Gets alligned offsets from zero

<a id="opIdget_sequence_offsets_sequences_sequence_offsets_get"></a>

> Code samples

`GET /sequences/sequence_offsets`

Returns offsets from zero in a dictionary mapped to each species, along with the maximum value of the sequences.

The sequences are alligned along the start of the gene in each species's sequence, and then shifted so the smallest value is at zero.

<h3 id="gets-alligned-offsets-from-zero-parameters">Parameters</h3>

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

<h3 id="gets-alligned-offsets-from-zero-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[Offsets](#schemaoffsets)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## Gets a proccessed list of nucleotides

<a id="opIdget_mapped_nucleotides_sequences_mapped_nucleotides_get"></a>

> Code samples

`GET /sequences/mapped_nucleotides`

Returns a list of numbers and strings, where the numbers represent widths and add up to 100, and the strings are the nucleotide for that segment.

This is for use in a component in the fronted.
If show_letters is passed as true than nucleotides of the same type that are next to each other will not be combined so that they show up better when displayed in the frontend.

<h3 id="gets-a-proccessed-list-of-nucleotides-parameters">Parameters</h3>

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

<h3 id="gets-a-proccessed-list-of-nucleotides-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="gets-a-proccessed-list-of-nucleotides-responseschema">Response Schema</h3>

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

## Gets all TFBS in given gene

<a id="opIdget_all_TFBS_elements_all_TFBS_get"></a>

> Code samples

`GET /elements/all_TFBS`

Returns a distinct list of strings, which are the names of all transcription factor binding sites found for the given gene name.

<h3 id="gets-all-tfbs-in-given-gene-parameters">Parameters</h3>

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

<h3 id="gets-all-tfbs-in-given-gene-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="gets-all-tfbs-in-given-gene-responseschema">Response Schema</h3>

Status Code **200**

*Response Get All Tfbs Elements All Tfbs Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get All Tfbs Elements All Tfbs Get|[string]|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## Gets all variants in given gene

<a id="opIdget_all_variants_elements_all_variants_get"></a>

> Code samples

`GET /elements/all_variants`

Returns a distinct list of all the variants in the given gene represented as strings.

<h3 id="gets-all-variants-in-given-gene-parameters">Parameters</h3>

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

<h3 id="gets-all-variants-in-given-gene-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="gets-all-variants-in-given-gene-responseschema">Response Schema</h3>

Status Code **200**

*Response Get All Variants Elements All Variants Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get All Variants Elements All Variants Get|[string]|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## Gets a dictionary mapping species to their variants.

<a id="opIdget_variants_dict_elements_variants_dict_post"></a>

> Code samples

`POST /elements/variants_dict`

Returns a dictionary of species names to a distinct list of all variants found for the given gene and species.
 Additionally only returns variants in the given variant list.

> Body parameter

```json
[
  "string"
]
```

<h3 id="gets-a-dictionary-mapping-species-to-their-variants.-parameters">Parameters</h3>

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

<h3 id="gets-a-dictionary-mapping-species-to-their-variants.-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[VariantsDict](#schemavariantsdict)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## Gets all variants in the given gene and species, filtered by given list.

<a id="opIdget_filtered_variants_elements_filtered_variants_post"></a>

> Code samples

`POST /elements/filtered_variants`

Returns a list of Elements for the given gene and species names.
 Additionally only returns elements that are present in the given list.
 Ommits elements not present in the given range.

> Body parameter

```json
[
  "string"
]
```

<h3 id="gets-all-variants-in-the-given-gene-and-species,-filtered-by-given-list.-parameters">Parameters</h3>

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

<h3 id="gets-all-variants-in-the-given-gene-and-species,-filtered-by-given-list.-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="gets-all-variants-in-the-given-gene-and-species,-filtered-by-given-list.-responseschema">Response Schema</h3>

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

## Gets all Enhancers and Promoters in the given gene and species, filtered by given list.

<a id="opIdget_filtered_Enh_Prom_elements_filtered_Enh_Prom_post"></a>

> Code samples

`POST /elements/filtered_Enh_Prom`

Returns a list of Elements for the given gene and species names.
 Additionally only returns elements that are present in the given list.
 Ommits elements not present in the given range.

> Body parameter

```json
[
  "string"
]
```

<h3 id="gets-all-enhancers-and-promoters-in-the-given-gene-and-species,-filtered-by-given-list.-parameters">Parameters</h3>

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

<h3 id="gets-all-enhancers-and-promoters-in-the-given-gene-and-species,-filtered-by-given-list.-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="gets-all-enhancers-and-promoters-in-the-given-gene-and-species,-filtered-by-given-list.-responseschema">Response Schema</h3>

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

## Gets all Transcription Factor Binding Sites in the given gene and species, filtered by given list.

<a id="opIdget_filtered_TFBS_elements_filtered_TFBS_post"></a>

> Code samples

`POST /elements/filtered_TFBS`

Returns a list of Elements for the given gene and species names.
 Additionally only returns elements that are present in the given list.
 Ommits elements not present in the given range.

> Body parameter

```json
[
  "string"
]
```

<h3 id="gets-all-transcription-factor-binding-sites-in-the-given-gene-and-species,-filtered-by-given-list.-parameters">Parameters</h3>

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

<h3 id="gets-all-transcription-factor-binding-sites-in-the-given-gene-and-species,-filtered-by-given-list.-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="gets-all-transcription-factor-binding-sites-in-the-given-gene-and-species,-filtered-by-given-list.-responseschema">Response Schema</h3>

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

## Gets a processed list of TFBS's.

<a id="opIdget_mapped_TFBS_elements_mapped_TFBS_post"></a>

> Code samples

`POST /elements/mapped_TFBS`

Returns a list of Segments, filtered by the given gene and species names, the given list, and the given range.

The segments containg data to be displayed and widths that add up to 100.
 Any area that does not contain an element will have a type of none.

> Body parameter

```json
[
  "string"
]
```

<h3 id="gets-a-processed-list-of-tfbs's.-parameters">Parameters</h3>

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

<h3 id="gets-a-processed-list-of-tfbs's.-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="gets-a-processed-list-of-tfbs's.-responseschema">Response Schema</h3>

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

## Gets a processed list of Enhancers and Promoters

<a id="opIdget_mapped_Enh_Prom_elements_mapped_Enh_Prom_post"></a>

> Code samples

`POST /elements/mapped_Enh_Prom`

Returns a list of Segments, filtered by the given gene and species names, the given list, and the given range.

The segments containg data to be displayed and widths that add up to 100.
 Any area that does not contain an element will have a type of none.

> Body parameter

```json
[
  "string"
]
```

<h3 id="gets-a-processed-list-of-enhancers-and-promoters-parameters">Parameters</h3>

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

<h3 id="gets-a-processed-list-of-enhancers-and-promoters-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="gets-a-processed-list-of-enhancers-and-promoters-responseschema">Response Schema</h3>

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

## Gets a processed list of Variant's.

<a id="opIdget_mapped_Variants_elements_mapped_Variants_post"></a>

> Code samples

`POST /elements/mapped_Variants`

Returns a list of Segments, filtered by the given gene and species names, the given list, and the given range.

The segments containg data to be displayed and widths that add up to 100.
 Any area that does not contain an element will have a type of none.

> Body parameter

```json
[
  "string"
]
```

<h3 id="gets-a-processed-list-of-variant's.-parameters">Parameters</h3>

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

<h3 id="gets-a-processed-list-of-variant's.-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="gets-a-processed-list-of-variant's.-responseschema">Response Schema</h3>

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

<h1 id="fastapi-species">species</h1>

## Gets all species names

<a id="opIdget_names_species_names_get"></a>

> Code samples

`GET /species/names`

Returns a distinct list of all species in the database

> Example responses

> 200 Response

```json
[
  "string"
]
```

<h3 id="gets-all-species-names-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|

<h3 id="gets-all-species-names-responseschema">Response Schema</h3>

Status Code **200**

*Response Get Names Species Names Get*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|Response Get Names Species Names Get|[string]|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## Get's species id

<a id="opIdget_id_species_id_get"></a>

> Code samples

`GET /species/id`

Returns id of species matching the given species name

Raises a 404 exception if unable to find a matching species

<h3 id="get's-species-id-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|query|string|true|none|

> Example responses

> 200 Response

```json
0
```

<h3 id="get's-species-id-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|integer|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## Get's assemblies

<a id="opIdget_assemblies_species_assemblies_get"></a>

> Code samples

`GET /species/assemblies`

Returns the assembly for the given species name

Raises a 404 exception if unable to find a matching species

<h3 id="get's-assemblies-parameters">Parameters</h3>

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

<h3 id="get's-assemblies-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[Assembly](#schemaassembly)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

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

