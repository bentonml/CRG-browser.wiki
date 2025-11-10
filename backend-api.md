# FastAPI



# Base URL


| URL | Description |
|-----|-------------|


# APIs

## GET /genes/names

Get Names





### Responses

#### 200


Successful Response


array







## GET /genes/id

Get Id



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| name | string | True |  |


### Responses

#### 200


Successful Response


integer







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /species/names

Get Names





### Responses

#### 200


Successful Response


array







## GET /species/id

Get Id



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| name | string | True |  |


### Responses

#### 200


Successful Response


integer







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /species/assemblies

Get Assemblies



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| species_name | string | True |  |


### Responses

#### 200


Successful Response


[Assmebly](#assmebly)







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /sequences/id

Get Id



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| species_name | string | True |  |
| gene_name | string | True |  |


### Responses

#### 200


Successful Response


integer







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /sequences/sequence

Get Sequence



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |
| species_name | string | True |  |


### Responses

#### 200


Successful Response


string







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /sequences/total_range

Get Total Range



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |
| species_name | string | True |  |


### Responses

#### 200


Successful Response


array







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /sequences/range

Get Sequence Range



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |
| species_name | string | True |  |
| start | integer | True |  |
| end | integer | True |  |


### Responses

#### 200


Successful Response


string







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /sequences/allignment_numbers

Get Allignment Numbers



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |


### Responses

#### 200


Successful Response


object







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /sequences/genomic_coordinate

Get Genomic Coordinate



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |
| species_name | string | True |  |


### Responses

#### 200


Successful Response


[GeonomicCoordinate](#geonomiccoordinate)







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /sequences/sequence_coordinate

Get Sequence Coordinate



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |
| species_name | string | True |  |


### Responses

#### 200


Successful Response


[GeonomicCoordinate](#geonomiccoordinate)







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /sequences/all_sequence_coordinates

Get All Sequence Coordinates



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |


### Responses

#### 200


Successful Response


object







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /sequences/all_geonomic_coordinates

Get All Geonomic Coordinates



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |


### Responses

#### 200


Successful Response


object







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /sequences/sequence_offsets

Get Sequence Offsets



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |


### Responses

#### 200


Successful Response


[Offsets](#offsets)







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /sequences/min_and_max

Get Sequence Max And Min



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |
| species_name | string | True |  |


### Responses

#### 200


Successful Response


array







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /elements/all_TFBS

Get All Tfbs



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |


### Responses

#### 200


Successful Response


array







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /elements/all_variants

Get All Variants



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |


### Responses

#### 200


Successful Response


array







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## POST /elements/filtered_Enh_Prom

Get Filtered Enh Prom



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |
| species_name | string | True |  |
| start | integer | True |  |
| end | integer | True |  |


### Request Body

array







### Responses

#### 200


Successful Response


array







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## POST /elements/filtered_TFBS

Get Filtered Tfbs



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |
| species_name | string | True |  |
| start | integer | True |  |
| end | integer | True |  |


### Request Body

array







### Responses

#### 200


Successful Response


array







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## POST /elements/mapped_TFBS

Get Mapped Tfbs



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |
| species_name | string | True |  |
| start | integer | True |  |
| end | integer | True |  |


### Request Body

array







### Responses

#### 200


Successful Response


array







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## POST /elements/mapped_Enh_Prom

Get Mapped Enh Prom



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| gene_name | string | True |  |
| species_name | string | True |  |
| start | integer | True |  |
| end | integer | True |  |


### Request Body

array







### Responses

#### 200


Successful Response


array







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /conservation_scores/histogram_data

Get Histogram Data



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| species_name | string | True |  |
| gene_name | string | True |  |


### Responses

#### 200


Successful Response


array







#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







# Components



## Assmebly



| Field | Type | Description |
|-------|------|-------------|
| assembly | string |  |


## Element



| Field | Type | Description |
|-------|------|-------------|
| type | string | string representing what the element is |
| start | integer | start of this element |
| end | integer | end of this element |


## GeonomicCoordinate



| Field | Type | Description |
|-------|------|-------------|
| start | integer | Start position of the sequence range |
| end | integer | End position of the sequence range |


## HTTPValidationError



| Field | Type | Description |
|-------|------|-------------|
| detail | array |  |


## HistogramData



| Field | Type | Description |
|-------|------|-------------|
| nucleotide | string | The single letter nucleotide |
| phastcon_score | number | The phastcon_score for this position |
| phylop_score | number | The phylop_score for this position |


## Offsets



| Field | Type | Description |
|-------|------|-------------|
| offsets | object | Dictionary mapping species to their offsets alligned starting at zero |
| max_value | integer | The rightmost value of all the alligned sequence (the leftmost will be zero) |


## Segment



| Field | Type | Description |
|-------|------|-------------|
| type | string | string representing what the element is |
| width | number | Width percentage (0-100) |
| start | integer | start of this element |
| end | integer | end of this element |


## ValidationError



| Field | Type | Description |
|-------|------|-------------|
| loc | array |  |
| msg | string |  |
| type | string |  |