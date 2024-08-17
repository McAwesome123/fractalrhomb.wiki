This page lists any classes and functions contained in the scripts.

Last updated for v0.1.0

**This page is incomplete.**

## `src.api_access`

Contains the following classes:

### Class `RequestArgument`

**This is a read-only class.**

Contains the following public fields:

- `name` (string): The name of the argument.
- `optional` (bool): Whether the argument is optional.

### Class `Request`

**This is a read-only class.**

Contains the following private fields:

- `__endpoint_url` (string): The relative URL of the endpoint.
- `__request_arguments` (`RequestArgument` list): Arguments supported by this endpoint. Can be `None`.

Contains the following public methods:

- `make_request`: Makes a GET request to the predefined endpoint.

    Returns: `requests.Response`

    Raises: `ValueError`

    Arguments:

    - `url` (string): The URL where the API is located.
    - `request_payload` (dict {string: string}): Arguments that will be passed as a JSON object to `?body=`.

    Keyword Arguments:

    - `strictly_match_request_arguments` (bool): If set to True, raises a `ValueError` if any arguments passed to `request_payload` are not defined in `__request_arguments`. (default: True)
    - `header` (dict {string: string}): HTML headers that are used in the request. Headers that are not specified will use the default value. Can be empty or `None`. (default: {})

Contains the following private methods:

- `__check_arguments`: Raises a value error if the passed arguments are not defined in `__request_arguments`.

    Raises: `ValueError`

    Arguments:

    - `request_payload` (dict {string: string}): Arguments to be checked.

### Class `API`

**This is a read-only class.**

Contains the following protected fields:

- `_base_url` (string): The base URL of the website.
- `_api_url` (string): The relative URL of the website's API.
- `_requests_list` (dict {string: `Request`}): The requests that can be made to the API.

Contains the following protected methods:

- `_make_request`: Makes a GET request to one of the predefined endpoints.

    Returns: `requests.Response`

    Raises: `ValueError`

    Arguments:

    - `endpoint` (string): The name of the endpoint.
    - `request_payload` (dict {string: string}): Arguments that will be passed as a JSON object to `?body=`.

    Keywords Arguments:

    - `strictly_match_request_arguments` (bool): If set to True, raises a `ValueError` if any arguments passed to `request_payload` are not defined in the `__request_arguments` for the chosen endpoint. (default: True)
    - `header` (dict {string: string}): HTML headers that are used in the request. Headers that are not specified will use the default value. Can be empty or `None`. (default: {})