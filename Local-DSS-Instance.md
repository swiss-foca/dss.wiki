# How to run locally the DSS

This page provides the minimal steps to run the DSS locally.


## Endpoints

- Dummy Authorization server: `http://localhost:8085`
- DSS HTTP Gateway: `http://localhost:8082`


## Start the DSS

```shell
git clone https://github.com/interuss/dss.git
cd dss/build/dev
./run_locally.sh build
./run_locally.sh up
```


## Get token

Use another terminal to query the servers.

```shell
export ACCESS_TOKEN=$(curl --fail --silent --show-error "http://localhost:8085/token?intended_audience=localhost&scope=utm.strategic_coordination&issuer=localhost" | jq -r .access_token)
```


## Example of DSS Query

```shell
curl -X POST -H "Authorization: Bearer $ACCESS_TOKEN" --data '{"area_of_interest":{
      "volume": {
        "outline_polygon": {
          "vertices": [
            {
              "lng": -117.1102585196023,
              "lat": 32.63712150700819
            },
            {
              "lng": -117.11003035210928,
              "lat": 32.636969253183054
            },
            {
              "lng": -117.15104910529122,
              "lat": 32.58489223521358
            },
            {
              "lng": -117.15127729146461,
              "lat": 32.5850444653223
            }
          ]
        },
        "altitude_lower": {
          "value": -7.827263749527558,
          "reference": "W84",
          "units": "M"
        },
        "altitude_upper": {
          "value": 114.09273234903256,
          "reference": "W84",
          "units": "M"
        }
      },
      "time_start": {
        "value": "2021-10-05T17:58:00.00Z",
        "format": "RFC3339"
      },
      "time_end": {
        "value": "2021-10-05T18:08:00.00Z",
        "format": "RFC3339"
      }
    }}' "http://localhost:8082/dss/v1/operational_intent_references/query"
```

## Clean up

```shell
./run_locally.sh down
```
