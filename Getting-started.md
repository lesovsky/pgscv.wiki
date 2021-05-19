### Getting started with pgSCV.

TLDR: download and run pgSCV, scrape metrics with cURL.

1. Go to [releases](https://github.com/weaponry/pgscv/releases) page and select latest release, for example v0.4.23. Copy url of `.tar.gz` archive from assets section.

2. Go to the server and download archive using cURL utility.
```
curl -O -L https://github.com/weaponry/pgscv/releases/download/v0.4.23/pgscv_0.4.23_linux_amd64.tar.gz
```

3. Unpack the archive.
```
tar xvzf pgscv_0.4.23_linux_amd64.tar.gz
```

4. Create config file where you need to specify default credentials for connecting to Postgres.
```
cat << EOF > pgscv.yaml
defaults:
    postgres_username: "postgres"
    postgres_password: "supersecretpassword"
EOF
```
Instead of `postgres` user you could use other user.

5. Run pgscv.
```
./pgscv --config-file pgscv.yaml
```
You should see no error. After startup pgSCV discovers running services on the host and tries connecting to PostgreSQL service using provided credentials.

6. Open the second terminal and check metrics
```
curl -s 127.0.0.1:9890/metrics
```

You should see metrics in Prometheus format.


