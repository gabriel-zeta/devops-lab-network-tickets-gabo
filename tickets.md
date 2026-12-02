# Tickets

Fill in one section per ticket. Write the hypothesis BEFORE you run the command that tests it.

## shop.clippy.test

- Symptom:curl -v http://shop.clippy.test:8080 fails right away with "curl: (6) Could not resolve host: shop.clippy.test". It does not even connect.
- My hypothesis:it fails at the name resolution step, not the backend, because curl never tries an IP.
- Command that proved it, and what it showed:getent hosts shop.clippy.test returned nothing, but getent hosts orders.clippy.test returned "127.0.0.1 orders.clippy.test". With grep -n clippy /etc/hosts I saw orders, blog, reports and admin, but no shop.
- Cause:the shop.clippy.test line was missing from /etc/hosts, so the name did not resolve.
- Fix:I added "127.0.0.1 shop.clippy.test" to /etc/hosts. Now curl answers "shop: hello from the shop service".

## blog.clippy.test

- Symptom:curl http://blog.clippy.test:8080 gives "gateway: could not reach upstream 127.0.0.1:9112 ([Errno 111] Connection refused)".
- My hypothesis:the gateway answers me but cannot reach the backend. Connection refused means nothing is listening on that port, so the port in the route is wrong. 
- Command that proved it, and what it showed:sudo ss -ltnp | grep 9112 returned nothing, and in the backend list the blog is on 9102 (0.0.0.0:9102). The right port is 9102, not 9112.
- Cause:in routes.conf the blog points to 9112, where nothing listens. It was a wrong number (9112 instead of 9102).
- Fix:in the [blog.clippy.test] block of /etc/clippy-lab/routes.conf I changed 9112 to 9102. Now it answers "blog: hello from the blog service".

## reports.clippy.test

- Symptom:curl to reports gives 504 after 2 seconds.
- My hypothesis:the backend is not broken, it is just slow, and the gateway gives up too early. The problem is that the gateway waits for the backend.
- Command that proved it, and what it showed:time curl through the gateway gave 504 in 2.015s, and time curl -s http://127.0.0.1:9103 straight to the backend returned "reports: hello from the reports service" in 4.009s. So the backend takes 4s and the gateway only waits 2.
- Cause:in routes.conf the reports block has timeout = 2, less than the 4s the backend needs, so it gives 504.
- Fix (now), and the better long-term fix:I changed timeout = 2 to timeout = 8 and now it gives 200 in about 4s. Long term it would be better if the report did not take 4s every time: cache the result, or generate it in the background beforehand, or move it out of the request and notify when it is ready. Raising the timeout only hides the slowness.

## admin.clippy.test

- Symptom:curl http://admin.clippy.test:8080 gives "gateway: could not reach upstream 127.0.0.2:9104 ([Errno 111] Connection refused)". It looks like the blog one, but here the port is right.
- My hypothesis:it is not the port, it is the IP. The backend listens on a different address than the route says,failing on the address, not the port.
- Command that proved it, and what it showed:sudo ss -ltn | grep 9104 showed the backend on 127.0.0.1:9104, and in routes.conf the admin route said 127.0.0.2:9104. Same port but different IP
- Cause:the admin route points to 127.0.0.2:9104, but the backend only listens on 127.0.0.1:9104, so it refuses the connection.
- Fix, and why not 0.0.0.0:in the [admin.clippy.test] block I changed 127.0.0.2 to 127.0.0.1. Now it answers "admin: hello from the admin service". I did not fix it by binding the backend to 0.0.0.0 because the admin listens only on 127.0.0.1 on purpose, so it is only reachable from the same machine through the gateway. Putting it on 0.0.0.0 would open it to the whole network and anyone could skip the gateway. The fault was the wrong address in the route, not the backend.
