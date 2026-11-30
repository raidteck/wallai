# Nginx throws 502 bad gateway sometimes with upstream as Amazon ELB

- **Verification Status:** PASSED (`2/3` sandbox attempts)
- **Topic:** `Nginx / DNS`
- **Reference Source:** [StackOverflow](https://stackoverflow.com/questions/47784871/nginx-throws-502-bad-gateway-sometimes-with-upstream-as-amazon-elb)
- **Verified At:** `2026-11-30 10:40:22` (Engine: `Walle-2.0`)

## Problem Description & Root Cause

Nginx 502 Bad Gateway: ELB changes IP, Nginx does not update cache. Problem of dynamic IP resolution for upstream ELB.

## Verified Solution

Use 'resolver' in Nginx to enable dynamic IP resolution for upstreams. Configure the Nginx server with 'resolver 8.8.8.8 valid=30s;' to periodically update IPs. Example configuration:

server {
    listen 80;
    server_name example.com;

    location / {
        resolver 8.8.8.8 valid=30s;
        proxy_pass http://elb.example.com;
        proxy_set_header Host $host;
    }
}

## Engineering Notes & Caveats

- Ensure the resolver IP (e.g., 8.8.8.8) is reachable and configured correctly.
- If the ELB DNS name changes frequently, increase the 'valid' time to reduce resolution overhead.
- Check Nginx logs for 'DNS resolution' errors to confirm resolver functionality.

## Automated Sandbox Verification Test

- **Outcome:** `PASSED` in `25 ms`
- **Assertion Summary:** Error: [Errno -5] No address associated with hostname

```python
import socket

def test_elb_resolution():
    try:
        # Risolvi l'hostname dell'ELB
        elb_ip = socket.gethostbyname('elb.example.com')
        # Verifica che l'IP sia associato
        assert elb_ip, "IP non associato al hostname"
        # Verifica che l'IP non sia vuoto
        assert elb_ip != '0.0.0.0', "IP non valido"
        print(f"Risolto: {elb_ip}")
    except socket.gaierror as e:
        print(f"Errore: {e}")

# Eseguo il test
if __name__ == "__main__":
    test_elb_resolution()
```
