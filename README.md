# # Women-Only Ride App (web prototype)

Spring Boot + PostgreSQL + Thymeleaf. Riders and drivers are both women; everyone is verified (selfie + ID) by an admin before they can request or accept rides.

## Run locally
1. Create a PostgreSQL database named `womenrides`.
2. Set env vars (optional, defaults in `application.properties`): `DB_URL`, `DB_USER`, `DB_PASSWORD`, `ADMIN_PHONE`, `ADMIN_PASSWORD`.
3. `./gradlew bootRun` (or open `build.gradle` in IntelliJ and run `WomenRidesApplication`).
4. Open http://localhost:8080 and log in as the admin (phone = `ADMIN_PHONE`).

## Flow
Register (RIDER or DRIVER) -> upload ID + selfie -> admin approves at `/admin` -> driver adds vehicle (make, model, colour, plate) -> rider requests ride -> driver accepts (rider sees driver name + vehicle) -> driver completes.

## Known prototype limits
- Uploads go to a local `uploads/` folder (lost on Railway redeploys). Swap for Cloudinary/S3 before real users.
- ID documents are sensitive personal data: secure storage and POPIA compliance are needed before launch.
- No maps, pricing, live location, or driver vehicle details yet. Two drivers accepting at once is not guarded.