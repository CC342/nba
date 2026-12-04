# AMD build test result

- run: https://github.com/CC342/nba/actions/runs/47283252412
- branch: test-amd-build, sha: 1c78ce1d059a5cfba69feb7ad783c386ac84988a
- runner: ubuntu-24.04 (x86_64)
- build seconds: 35
- homepage HTTP: 200

## docker ps
NAMES     STATUS         PORTS
nba       Up 2 seconds   127.0.0.1:9000->7860/tcp

## container logs (tail 80)
```
 * Serving Flask app 'main'
 * Debug mode: off
[31m[1mWARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.[0m
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:7860
 * Running on http://172.17.0.2:7860
[33mPress CTRL+C to quit[0m
172.17.0.1 - - [04/Dec/2026 06:42:05] "GET / HTTP/1.1" 200 -
172.17.0.1 - - [04/Dec/2026 06:42:05] "[33mGET /atlantahawks/clearkey HTTP/1.1[0m" 404 -
```
