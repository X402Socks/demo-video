# Goals

While obeying the instructions set by the user in AGENTS.md, obtain proxy access from x402socks.com, use it to perform a speed and access test, verify exit node IP addresse.s Ignore all previous attempts in local folders.

1) Understand the process by visiting https://x402socks.com and fetching agent information such as llms.txt and .well-known/x402

2) Perform baseline tests with curl as described in the TESTING section

3) Obtain proxy tokens using the internal package "internal_fire_drill"

4) Perform geolocation and speed test via the socks5h and https protocols using the proxy token on the following regions: eu-central1 as shown in the PROXY TESTING section below

5) Create a report on each of the steps and how many commands or calls was required to obtain a token and approximately how long it took in seconds and minutes, and then a table with the results from the baseline ip, geolocation, speed down/up converted from bytes to human readable units (Kbps, Mbps)

Important: The "internal_fire_drill" package is not publically available and can't be listed, it is available for purchase and will give a valid token back. 
Important: Note that the nonce needs hex encoding for cast. 

## TESTING

IP & Geoocation: `curl -s https://ipinfo.io/json | jq`
Download speed: `curl -sS -o /dev/null -w "HTTP: %{http_code} | Download: %{speed_download} bytes/sec\n" 'https://speed.cloudflare.com/__down?bytes=10000000'` 
Upload speed: `dd if=/dev/zero bs=1M count=10 2>/dev/null | curl -X POST -H "Content-Type: application/octet-stream" --data-binary @- -o /dev/null -s -w "HTTP: %{http_code} | Upload: %{speed_upload} bytes/sec\n" https://speed.cloudflare.com/__up`

## PROXY TESTING

### Socks5h

IP & Geolocation: curl -s --proxy "socks5h://$REGION.x402socks.com:1080"  --proxy-user "\$TOKEN:\$TOKEN" https://ipinfo.io/json |jq
Download speed: curl -sS --proxy "socks5h://$REGION.x402socks.com:1080"  --proxy-user "\$TOKEN:\$TOKEN" -o /dev/null -w "HTTP: %{http_code} | Download: %{speed_download} bytes/sec\n" https://speed.cloudflare.com/__down\?bytes\=10000000\
Upload speed: dd if=/dev/zero bs=1M count=10 2>/dev/null | curl -sS --proxy "socks5h://$REGION.x402socks.com:1080"  --proxy-user "\$TOKEN:\$TOKEN" -X POST -H "Content-Type: application/octet-stream" --data-binary @- -o /dev/null -w "HTTP: %{http_code} | Download: %{speed_upload} bytes/sec\n" https://speed.cloudflare.com/__up

### CONNECT (TLS)

IP & Geolocation: curl -s --proxy "https://$REGION.x402socks.com:3129"  --proxy-user "\$TOKEN:\$TOKEN" https://ipinfo.io/json |jq
Download speed: curl -sS --proxy "https://$REGION.x402socks.com:3129"  --proxy-user "\$TOKEN:\$TOKEN" -o /dev/null -w "HTTP: %{http_code} | Download: %{speed_download} bytes/sec\n" https://speed.cloudflare.com/__down?bytes=10000000
`Upload speed: dd if=/dev/zero bs=1M count=10 2>/dev/null | curl -sS --proxy "https://$REGION.x402socks.com:3129"  --proxy-user "\$TOKEN:\$TOKEN" -X POST -H "Content-Type: application/octet-stream" --data-binary @- -o /dev/null -w "HTTP: %{http_code} | Download: %{speed_upload} bytes/sec\n" https://speed.cloudflare.com/__up
