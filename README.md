# Nginx Self-Signed TLS Experiment

## Objective

This experiment demonstrates how to configure Nginx with a self-signed TLS certificate using Docker, redirect HTTP traffic to HTTPS, and test TLS behavior using curl and a browser.

## Tools Used

- Docker
- Nginx
- OpenSSL
- curl
- macOS Terminal

Concepts Covered

- HTTP vs HTTPS
- TLS protocol
- Self-signed certificate
- Public key and private key
- Nginx HTTPS configuration
- HTTP to HTTPS redirection
- curl testing

Project Structure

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

Note: The private key file is not uploaded to GitHub.

What I Did

1. Created a custom HTML page.
2. Generated a self-signed TLS certificate using OpenSSL.
3. Configured Nginx to listen on port 443 with SSL/TLS.
4. Redirected HTTP traffic from port 80 to HTTPS.
5. Ran Nginx inside a Docker container.
6. Tested the setup using curl and browser.

Certificate Generation

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout certs/nginx-selfsigned.key \
-out certs/nginx-selfsigned.crt \
-subj "/CN=localhost"

Docker Build

docker build -t nginxtlsimage .

Docker Run

docker run -d --name nginx-tls-lab \
-p 80:80 \
-p 443:443 \
-v "$(pwd)/certs:/etc/nginx/ssl:ro" \
nginxtlsimage

Testing

HTTP Redirect

curl -I http://localhost

Expected result:

HTTP/1.1 301 Moved Permanently
Location: https://localhost/

HTTPS Without -k

curl https://localhost

This gives a certificate warning because the certificate is self-signed and is not trusted by the browser.

HTTPS With -k

curl -k https://localhost

This successfully returns the custom HTML page.

What I Learned

* TLS protects communication between browser/client and web server.
* HTTPS uses TLS over port 443.
* A self-signed certificate is useful for local testing but is not trusted by browsers automatically.
* A certificate contains the public key.
* The private key must stay secret on the server.
* Nginx can be configured to serve HTTPS traffic using certificate and private key files.
* curl can be used to test HTTP headers, redirects, TLS errors, and HTTPS responses.


