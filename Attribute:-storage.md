# Storage for caching

The `storage` is an object indicating that the value should be cached with the following options:
* key - a required key that indicates the key to store and retrieve from storage (The integration will prefix this key with `evolv:` )
* type - `(local|session)` indicating localStorage or sessionStorage (defaults to `session`)
* resolveWith - What to resolve with when there are both a value and a cached value. Options are: 
    * `(new|cached)` for type of string
    * `(new|cached|sum|min|max)` for type of number
    * `(new|cached|union)` for type of array


## Example

```

```