# Week 6 answers

1. Yes, DELETE is still idempotent. Idempotent means that sending the same request many times leaves the server in the same final state as sending it once. After the first call event 2 is gone, and after the second call it is still gone. Only the response differs (204, then 404), not the state.

2. The browser blocks the response, because the Vue app (port 5173) and the API (port 3000) are different origins and the API did not send an `Access-Control-Allow-Origin` header allowing it. The request still reaches the server. `curl` is not a browser and does not enforce the same-origin policy, so it reads the response anyway.

3. Nest's dependency injection container creates it. When the app starts, Nest sees `EventsService` in the module's `providers` and the controller's constructor parameter, so it builds the service and passes it in. By default only one instance (a singleton) is created and shared by everything that asks for it.

4. `forbidNonWhitelisted: true` in the `ValidationPipe` in `src/setup.ts` refuses it with 400, because `booked` is not in `CreateEventDto`. Without it (with only `whitelist: true`) `booked` would be silently stripped. Without both, a client could set `booked` to any value and fake how full an event is.

5. Because the server is the only place that cannot be bypassed. The Vue form can be skipped by anyone using curl or another client, and a controller should only map HTTP to service calls. The service owns the rules and the data, so the check and the update of `booked` happen together in one place, for every client.
