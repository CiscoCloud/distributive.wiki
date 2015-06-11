Distributive was designed with Consul in mind. They work well together naturally!

Here's an example configuration file for a Distributive/Consul health check: 
``` json
{
  "service": {
    "name": "Distributive",
    "check": {
      "script": "/path/to/distributive -f /path/to/checklist.json",
      "interval": "10m"
    }
  }
}
```