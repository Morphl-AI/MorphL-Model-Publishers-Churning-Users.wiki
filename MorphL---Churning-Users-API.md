Welcome to the MorphL - Churning Users API wiki!

Below you can find the documentation for authenticating and retrieving predictions from the API endpoints.

### 1) Authenticating 

During the [MorphL Orchestrator](https://github.com/Morphl-AI/MorphL-Orchestrator) setup, a random API key and API secret are generated. These can be retrieved from your Orchestrator instance, from the `/home/airflow/.morphl_secrets.sh` file:

```
export MORPHL_API_KEY=pk_*******************
export MORPHL_API_SECRET=sk_*******************
```

Once you have retrieved the API key & secret, you can make a request to authenticate. 

| Request Type | Body |
| --- | --- |
| `POST` | API key & secret |

