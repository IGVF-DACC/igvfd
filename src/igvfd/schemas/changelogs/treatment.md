## Changelog for *`treatment.json`*

### Minor changes since schema version 13

* Extend `treatment_type` enum list to include `environmental`.
* Update `treatment_term_id` regex to allow XCO ontology terms.
* Extend `amount_units` enum list to include `μL`.
* Extend `amount_units` enum list to include `U/mL`.
* Update `aliases` regex to add `jacob-schreiber` as a namespace.

### Schema version 13

* Adjust `purpose` enum list to rename `acute activation` to `acute stimulation`.
* Adjust `purpose` enum list to rename `chronic activation` to `chronic stimulation`.

### Schema version 12

* Diet treatments require `treatment_term_id` `NCIT:C15222`.

### Minor changes since schema version 11

* Update `aliases` regex to add `hongbo-liu` as a namespace.

### Schema version 11

* Adjust `treatment_type` enum list to remove `thermal`.
* Extend `treatment_type` enum list to include `diet`.

### Minor changes since schema version 10

* Update `aliases` regex to add `yang-li` as a namespace.
* Extend `treatment_type` enum list to include `thermal`.
* Extend `purpose` enum list to include `chronic activation`.
* Extend `purpose` enum list to include `acute activation`.

### Schema version 10

* Adjust `treatment_type` enum list to remove `environmental`.

### Minor changes since schema version 9

* Adjust `purpose` enum list to restrict usage of `differentiation` to admin users.
* Adjust `purpose` enum list to restrict usage of `de-differentiation` to admin users.

### Schema version 9

* Adjust `depletion` to have default value `False`.

### Minor changes since schema version 8

* Add `preview_timestamp`.
* Update `aliases` regex to add `igvf-dacc-processing-pipeline` as a namespace.
* Update `aliases` regex to add `steven-gazal` as a namespace.
* Update `aliases` regex to add `katie-pollard` as a namespace.
* Update `aliases` regex to add `kushal-dey` as a namespace.
* Update `aliases` regex to add `stephen-yi` as a namespace.
* Extend `status` enum list to include `preview`.

### Schema version 8

* Require `sources` if `product_id` is specified.
* Require `product_id` if `lot_id` is specified.

### Minor changes since schema version 7

* Add calculated property `biosamples_treated`.

### Schema version 7

* Require `release_timestamp` for any objects with `released` or `archived` status.

### Minor changes since schema version 6

* Update `aliases` regex to add `buenrostro-bernstein` as a namespace.
* Add `release_timestamp`.
* Add `environmental` to `treatment_type`.
* Add `archived` to `status`.

### Schema version 6

* Disallow empty strings in `description`.

### Minor changes since schema version 5

* Rename `title` to `summary`.

### Schema version 5

* Rename `source` to `sources`.

### Schema version 4

* Add required `lab`, `depletion` and `award`.
* Add `depletion`.
* Remove requirement for `amount` and `amount_units`.

### Schema version 3

* Require `purpose`.

### Minor changes since schema version 2

* Add `description`.

### Schema version 2

* Restrict `aliases` to be a non-empty array with at least one item.

### Minor changes since schema version 1

* Add `temperature_units` enum list:
    ```json
    "enum": [
        "Celsius"
    ]
    ```
* Rename `temperature (Celsius)` to `temperature`.
