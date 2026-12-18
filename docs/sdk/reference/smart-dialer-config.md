---
title: "Smart Dialer Configuration"
sidebar_label: "Smart Dialer Config"
---

# Smart Dialer Config

The **Smart Dialer** looks for a connection strategy that works for your app.
Pass it the URLs to test and a YAML config listing the strategies to try.
For Kotlin and Swift examples, see [Smart Proxy](/sdk/mobile-app-integration#smart-proxy).

## Choosing test URLs

Test the hosts your app depends on. You can mix bare domains and HTTPS URLs
in the same list. The DNS tests use just the hostnames. Each TLS or fallback
strategy must pass every entry, so omit hosts your app can do without.

| Entry | What the TLS or fallback strategy must do |
| --- | --- |
| `api.example.org` | Send `HEAD /` over HTTPS and receive a response. Any HTTP status passes. |
| `https://cdn.example.org/images/cover.jpg?v=1` | Send `GET /images/cover.jpg?v=1`, receive a 2xx or 3xx response and read the body as described below. |

Use a DNS name on port 443. You can omit `:443`. Leave out credentials and
fragments. Even a URL such as `https://api.example.org/` triggers a `GET`.

The dialer requests an uncompressed response and reads until the body ends
or it has read 32,768 bytes, whichever comes first. A read error or timeout
fails the test. A shorter, complete response passes. The dialer doesn't follow
redirects, so a redirect with an empty body can pass without downloading the
resource at the destination.

For example, [Cloudflare reported](https://blog.cloudflare.com/russian-internet-users-are-unable-to-access-the-open-internet/)
that some connections in Russia stalled after the first 16 KB. To detect this
behavior, choose a URL that serves **more than 16 KB** directly. On a working
network, try this command with an image from this site, then with your own
URL. It shows the status and body size in bytes without following redirects.

```sh
curl -sS -H 'Accept-Encoding: identity' -o /dev/null -w '%{http_code} %{size_download}\n' \
  'https://developer.getoutline.org/images/mobileproxy-before.png'
```

For example, `200 28592` means the server returned 28,592 bytes. For your app,
look for a `200` response with more than 16,000 bytes from a host it uses.
If you see a redirect, test the destination URL directly.

Keep the list short. Each TLS or fallback strategy tests the entries in
parallel, so putting a bare domain first won't delay the other requests.
If you omit `tls` from the YAML, the dialer only checks DNS for bare domains.
It still fetches explicit URLs using the selected resolver before deciding
whether to try a fallback.

## YAML config for the Smart Dialer

The config that the Smart Dialer takes is in a YAML format. Here is an example:

```yaml
dns:
  - system: {}
  - https:
      name: 8.8.8.8
  - https:
      name: 9.9.9.9
tls:
  - ""
  - tlsfrag:5

fallback:
  - ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTprSzdEdHQ0MkJLOE9hRjBKYjdpWGFK@1.2.3.4:9999/?outline=1
```

### DNS Configuration

*   The `dns` field specifies a list of DNS resolvers to test.
*   Each DNS resolver can be one of the following types:
    *   `system`: Use the system resolver. Specify with an empty object.
    *   `https`: Use an encrypted DNS over HTTPS (DoH) resolver.
    *   `tls`: Use an encrypted DNS over TLS (DoT) resolver.
    *   `udp`: Use a UDP resolver.
    *   `tcp`: Use a TCP resolver.

#### DNS-over-HTTPS Resolver (DoH)

```yaml
https:
  name: dns.google
  address: 8.8.8.8
```

*   `name`: The domain name of the DoH server.
*   `address`: The host:port of the DoH server. Defaults to `name`:443.

#### DNS-over-TLS Resolver (DoT)

```yaml
tls:
  name: dns.google
  address: 8.8.8.8
```

*   `name`: The domain name of the DoT server.
*   `address`: The host:port of the DoT server. Defaults to `name`:853.

#### UDP Resolver

```yaml
udp:
  address: 8.8.8.8
```

*   `address`: The host:port of the UDP resolver.

#### TCP Resolver

```yaml
tcp:
  address: 8.8.8.8
```

*   `address`: The host:port of the TCP resolver.

### TLS Configuration

*   The `tls` field specifies a list of TLS transports to test.
*   Each TLS transport is a string that specifies the transport to use.
*   For example, `override:host=cloudflare.net|tlsfrag:5` specifies a transport
    that uses domain fronting with Cloudflare and TLS fragmentation. See the
    [config documentation](https://pkg.go.dev/golang.getoutline.org/sdk/x/configurl#hdr-Config_Format)
    for details.

### Fallback Configuration

A fallback configuration is used if none of the proxyless strategies are able to
connect. For example it can specify a backup proxy server to attempt the user's
connection. Using a fallback will be slower to start, since first the other
DNS/TLS strategies must fail/timeout.

The fallback strings should be:

* A valid `StreamDialer` config string as defined in [`configurl`](https://pkg.go.dev/golang.getoutline.org/sdk/x/configurl#hdr-Proxy_Protocols).
* A valid Psiphon configuration object as a child of a `psiphon` field.

#### Shadowsocks server example

```yaml
fallback:
  - ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTprSzdEdHQ0MkJLOE9hRjBKYjdpWGFK@1.2.3.4:9999/?outline=1
```

#### SOCKS5 server example

```yaml
fallback:
  - socks5://[USERINFO]@[HOST]:[PORT]
```

#### Psiphon config example

For Android and iOS, see [Adding Psiphon support](/sdk/mobile-app-integration#adding-psiphon-support)
for the build commands and [Optional Psiphon fallback](/sdk/mobile-app-integration#optional-psiphon-fallback)
for the Kotlin and Swift examples.

To use the [Psiphon](https://psiphon.ca/) network, you will need to:

1.  Reach out to the Psiphon team to obtain a config that gives you access to
    their network. This may require a contract.
2.  Add the received Psiphon config to the `fallback` section of your Smart
    Dialer config. Since JSON is compatible with YAML, you can copy and paste
    your Psiphon config directly into the `fallback` section, like this:

```yaml
fallback:
  - psiphon: {
      "PropagationChannelId": "FFFFFFFFFFFFFFFF",
      "SponsorId": "FFFFFFFFFFFFFFFF",
      "DisableLocalSocksProxy" : true,
      "DisableLocalHTTPProxy" : true,
      ...
    }
```

:::note
The Psiphon codebase is licensed under the GPL, which can impose license
restrictions on your own code. You may want to consider obtaining a special
license from them.
:::

## How to Use the Smart Dialer

To use the Smart Dialer, create a `Finder` with `smart.NewFinderConfig().New()`
and call `NewDialer` with the test URLs and the YAML config. Replace the
example URL and domain with your own. The returned `transport.StreamDialer`
uses the selected strategy for new connections.

```go
func newSmartDialer(ctx context.Context) (transport.StreamDialer, error) {
	testURLs := []string{"https://cdn.example.org/images/cover.jpg?v=1", "api.example.org"}
	configBytes := []byte(`
dns:
  - system: {}
  - https:
      name: 8.8.8.8
  - https:
      name: 9.9.9.9
tls:
  - ""
  - tlsfrag:5
`)

	finder, err := smart.NewFinderConfig().
		SetTestTimeout(5 * time.Second).
		SetLogWriter(os.Stdout).
		New()
	if err != nil {
		return nil, err
	}
	return finder.NewDialer(ctx, testURLs, configBytes)
}
```

The SDK's [smart-proxy example](https://github.com/OutlineFoundation/outline-sdk/tree/main/x/examples/smart-proxy)
takes one `--test-urls` flag per entry. Repeat the flag to test multiple URLs
or bare domains. The deprecated `--domain` flag still accepts bare domains.
Using both flags is an error.

## Add a new fallback strategy

Fallback strategies are used when none of the proxyless strategies are
successful. They are typically proxies that are expected to be more reliable.
For a complete walkthrough, including custom config URL types and mobile apps,
see [Extending the Smart Dialer](/sdk/extend-smart-dialer).

To add a new fallback strategy:

1. Create a `FallbackParser` function. This function takes a `YAMLNode` and returns a `transport.StreamDialer` and a config signature.
2. Register the `FallbackParser` with the `mobileproxy.SmartDialerOptions.RegisterFallbackParser` method.

For example, this is how you can register a fallback that is configured with 
`{error: "my error message"}` that always returns an error on dial:

```go
func RegisterErrorConfig(opt *mobileproxy.SmartDialerOptions, name string) {
	opt.RegisterFallbackParser(name, func(ctx context.Context, yamlNode smart.YAMLNode) (transport.StreamDialer, string, error) {
		switch typed := yamlNode.(type) {
		case string:
			dialer := transport.FuncStreamDialer(func(ctx context.Context, addr string) (transport.StreamConn, error) {
				return nil, errors.New(typed)
			})
			return dialer, typed, nil
		default:
			return nil, "", fmt.Errorf("invalid error dialer config")
		}
	})
}

func main() {
	testURLs := mobileproxy.NewListFromLines("https://cdn.example.org/images/cover.jpg\napi.example.org")
	opts := mobileproxy.NewSmartDialerOptions(testURLs, `fallback: [{error: "my error message"}]`)
	opts.SetLogWriter(mobileproxy.NewStderrLogWriter())
	RegisterErrorConfig(opts, "error")
	// ...
}
```
