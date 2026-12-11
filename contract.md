# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in

<!-- Name all twelve fields, in order, and say which are required. Copy the names from given/signature.json: its "inputs" lists them in order, and "required": true marks a required one. -->
The `get_score()` function sends twelve input fields to the 
model serving endpoint. All twelve fields are required and 
have a data type of `double`, as defined in `given/signature.json`.

The fields must be supplied in the following order:

| Order | Field name | Data type | Required |
|---|---|---|---|
| 1 | filing_status | double | Yes |
| 2 | wages_amt | double | Yes |
| 3 | taxable_interest_amt | double | Yes |
| 4 | other_income_amt | double | Yes |
| 5 | total_income | double | Yes |
| 6 | agi_amt | double | Yes |
| 7 | deduction_amt | double | Yes |
| 8 | deduction_missing | double | Yes |
| 9 | total_tax_amt | double | Yes |
| 10 | withholding_amt | double | Yes |
| 11 | tax_to_agi | double | Yes |
| 12 | deduction_to_agi | double | Yes |

The input is sent as a JSON payload using the `dataframe_split`
format. The `columns` array contains the field names, and the
`data` array contains the corresponding values for the return
being scored.

The input values must follow the same order as the column names.

## Back on success

<!-- The status code (a number, such as 200), and where the score is in the response. The last line of get_score in scoring.py shows where it reads the score. -->

When the endpoint successfully processes a request, it returns
HTTP status code 200 (OK).

The response is in JSON format and contains a `predictions`
array. For example:

```json
{
    "predictions": ["yes"]
}
```

The `get_score()` function extracts the first prediction using
`r.json()["predictions"][0]`.

The returned prediction is either `yes` or `no`, indicating
the model's case selection recommendation. It is not a
determination of fraud.

## Back on failure

<!-- What get_score returns when the call is refused, gets a bad request, or gets no answer in time. Name each case and its status code; the description of get_score in scoring.py lists them. -->
The `get_score()` function returns `no score now` when
the endpoint returns an HTTP status code other than 200
or when a timeout exception occurs.

The following failure scenarios are handled:

| Failure | Status code | Returned value |
|---|---|---|
| Unauthorized request | 401 | no score now |
| Forbidden request | 403 | no score now |
| Bad request | 400 | no score now |
| Internal server error | 500 | no score now |
| Timeout | No response status received | no score now |

The request is configured with a timeout of 30 seconds.
If a timeout exception occurs, the function catches it
and returns `no score now`.

The fallback value `no score now` indicates that a model
prediction could not be obtained. It must not be interpreted
as a prediction of `no` or as an indication of low risk.

The request uses Bearer token authentication. The token
is retrieved securely from Databricks secrets and is
not hardcoded in the source code.
