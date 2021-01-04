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
- [ ] In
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

### Cleanup

* [x] Delete old references to DataLayer code

### Input Validation

???

## DataImporter

???

---