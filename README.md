# Base62 encode/decode

```
base62.go
```
Run the Go Base62 test next to the implementation for concrete examples.

Encode integers to short Base62 ids and back — dependency-free.

Go Base62 uses only the go standard library; there is no service or dependency to install.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `go run .` and the key. `base62.go` wraps the call in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a base62 example that is the entire dependency story.

**How much of this is reusable?**  
`base62.go` is the only part worth copying; everything else exists to make the example runnable on its own.
