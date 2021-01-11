## DataFetcher

### Readme
- [ ] Explain input data format
- [ ] Explain output data

### Data Flavors
- [x] Add Factory
- [x] DataRows
- [x] Histogram
- [x] Count
- [x] LandingPageHistogram
- [x] Percentile
- [x] BounceRateInMetric
- [x] Min
- [x] Max
- [ ] LandingPagePercentile
- [x] SingleColumnArray

### Conditions

**Classes:**
- [x] Add Factory
- [x] Between
- [x] Contain
- [x] Equal
- [x] GreaterThanOrEqual
- [ ] GreaterThan
- [x] LessThanOrEqual
- [ ] LessThan
- [x] NoEqual
- [x] In
- [ ] Not In
- [ ] BeginWith
- [ ] EndsOn
- [ ] Regex

**Features**

- [x] Hash prefixes for Condition fields and parameters. As we are using prepared statements we are utilizing kind of named parameters in Doctrine query builder. We are going to have collisions if we use same condition type more than once. We can prefix each condition named param by adding an object hash in condition name.
- [ ] AND, OR rules groups for filters.

### Filters

- [x] Limit Filter
- [x] Primary / Flat Table Filter
- [ ] Linked filters
- [ ] Linked filters - Cover cases when a linked filer returns empty result and but we have to combine the result with IN for the main table
- [ ] Linked filters - Think about cases with NOT IN and empty result ... probably do not add the NOT IN part for the main table

### Conventions

- [ ] Think about a naming convention for the linked filter tables

### Cleanup

* [x] Delete old references to DataLayer code

### Input Validation

???

## DataImporter

**ClickHouse oriented setup!**

One big flat table with bunch of time series fields and Low Cardinality fields derived device information from UA string.

Device information:
- [x] Browser Name
- [x] Browser Version
- [x] Device Type (desktop, mobile ...)
- [x] Manufacturer
- [ ] OS name
- [ ] OS version
- [ ] ??? User Agent ???

## Schema

??? Add Schema "module" that could be used by DataImporter and DataFetcher

---