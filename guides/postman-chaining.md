# Postman chaining basics
1. Environment variables: baseUrl, username, password, token, bookingId. Keep secrets only in "current value".
2. Save a value (Tests / Post-response tab):
   pm.environment.set("token", pm.response.json().token);
3. Reuse it as {{token}} or {{bookingId}}. Check /apidoc for how each endpoint expects it.
4. Assertions:
   pm.test("status", () => pm.response.to.have.status(200));
   pm.test("body", () => pm.expect(pm.response.json()).to.have.property("<field>"));
   pm.test("header", () => pm.expect(pm.response.headers.get("Content-Type")).to.include("<type>"));
   pm.test("time", () => pm.expect(pm.response.responseTime).to.be.below(3000));
5. Run with Collection Runner, then export. Open the JSON and search for tokens and passwords.
