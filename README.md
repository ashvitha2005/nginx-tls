# Nginx Self-Signed TLS Experiment

## Objective

This experiment demonstrates how to configure Nginx with a self-signed TLS certificate using Docker, redirect HTTP traffic to HTTPS, and test TLS behavior using curl and a browser.

---

## Tools Used

- Docker
- Nginx
- OpenSSL
- curl
- macOS Terminal

---

## Concepts Covered

- HTTP vs HTTPS
- TLS protocol
- Self-signed certificate
- Public key and private key
- Nginx HTTPS configuration
- HTTP to HTTPS redirection
- curl testing

---

## Project Structure

```text
nginx-tls/
├── Dockerfile
├── html/
│   └── index.html
├── nginx/
│   └── default.conf
├── certs/
│   └── nginx-selfsigned.crt
├── screenshots/
└── README.md
```

> **Note:** The private key file is not uploaded to GitHub.

---

## What I Did

- Created a custom HTML page.
- Generated a self-signed TLS certificate using OpenSSL.
- Configured Nginx to listen on port 443 with SSL/TLS.
- Redirected HTTP traffic from port 80 to HTTPS.
- Ran Nginx inside a Docker container.
- Tested the setup using curl and browser.

---

## Certificate Generation

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout certs/nginx-selfsigned.key \
-out certs/nginx-selfsigned.crt \
-subj "/CN=localhost"
```

---

## Docker Build

```bash
docker build -t nginxtlsimage .
```

---

## Docker Run

```bash
docker run -d --name nginx-tls-lab \
-p 80:80 \
-p 443:443 \
-v "$(pwd)/certs:/etc/nginx/ssl:ro" \
nginxtlsimage
```

---

## Testing

### HTTP Redirect

```bash
curl -I http://localhost
```

Expected result:

```text
HTTP/1.1 301 Moved Permanently
Location: https://localhost/
```

---

### HTTPS Without `-k`

```bash
curl https://localhost
```

This gives a certificate warning because the certificate is self-signed and is not trusted by the browser.

---

### HTTPS With `-k`

```bash
curl -k https://localhost
```

This successfully returns the custom HTML page.

---

## What I Learned

- TLS protects communication between browser/client and web server.
- HTTPS uses TLS over port 443.
- A self-signed certificate is useful for local testing but is not trusted by browsers automatically.
- A certificate contains the public key.
- The private key must stay secret on the server.
- Nginx can be configured to serve HTTPS traffic using certificate and private key files.
- curl can be used to test HTTP headers, redirects, TLS errors, and HTTPS responses.

---

## Conclusion

This experiment demonstrated how to configure HTTPS using a self-signed TLS certificate with Nginx running inside Docker.

HTTP traffic was successfully redirected to HTTPS, and HTTPS responses were verified using both curl and a browser. The experiment also provided a practical understanding of TLS, certificates, public and private keys, and how web servers establish encrypted communication.

Although self-signed certificates are not trusted by browsers by default, they are useful for local development and testing environments.
