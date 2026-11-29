# Golf Club API

A Spring Boot API for managing golf club members, tournaments, and tournament registrations.

## Hosted API

Base URL (Render): https://golf-club-latest.onrender.com

To test the deployed API, try `GET https://golf-club-latest.onrender.com/tournaments` in Postman.

Sample `POST` request body for adding a tournament:

```json
{
  "cashPrize": 1000.00,
  "endDate": "2026-12-03",
  "entryFee": 35.00,
  "location": "St. John's Golf Club",
  "startDate": "2026-12-01"
}
```

## How to Run Locally with Docker

Clone this repo via GitHub, open the project in your IDE and run this command in the terminal:

```shell
docker compose up --build
```

Once Spring Boot starts, you can test the API by running `GET http://localhost:8081/tournaments`. 

Docker Compose starts the API and a local PostgreSQL container. The Compose file provides the local database settings, so there are no environment variables to enter.

## API Endpoints

Use either base URL above. Replace the example values with values from your test data.

| Method | Endpoint                                         | Description                           |
|--------|--------------------------------------------------|---------------------------------------|
| GET    | `/members`                                       | Retrieve all members                  |
| GET    | `/members/{id}`                                  | Retrieve members by ID                |
| GET    | `/members/search?fullName=`                      | Search for members by name            |
| GET    | `/members/search?phoneNumber=`                   | Search for members by phone number    |
| GET    | `/members/search?tournamentStartDate=`           | Search for members by start date      |
| GET    | `/members/search?membershipType=`                | Search for members by membership type |
| GET    | `/tournaments`                                   | Retrieve all tournaments              |
| GET    | `/tournaments/{id}`                              | Retrieve tournaments by ID            |
| GET    | `/tournaments/search?location=`                  | Search for tournaments by location    |
| GET    | `/tournaments/search?startDate=`                 | Search for tournaments by start date  |
| POST   | `/tournaments`                                   | Add a tournament                      |
| POST   | `/members`                                       | Add a member                          |
| POST   | `/tournaments/{tournamentID}/members/{memberID}` | Register a member to a tournament     |

## Deployment and RDS

The hosted API runs on Render using the Docker image published to Docker Hub. It connects to PostgreSQL on AWS RDS.

The JDBC URL, username and password were set up as environment variables in Render. Render's outbound IP ranges were also set on PostgreSQL port 5432 in the RDS security group.

Connection was verified with numerous tests, such as creating a tournament via the hosted API and retrieving it from the RDS database by ID.

### Issues encountered

There were a few hiccups along the way with this project, mostly around deploying the database and API and ensuring that everything was connecting correctly. For example, the initial Render deployment failed. I added Render’s outbound IP ranges to the RDS security group, redeployed, and verified the connection by creating a tournament and retrieving it by ID.

## Screenshots

### Postman Tests

#### Create a Member

![Postman response showing adding a member](screenshots/POST-member.png)

#### Retrieve a Member by ID

![Postman response showing retrieving a member by ID](screenshots/GET-member-by-id.png)

#### Create a Tournament

![Postman response showing adding a tournament](screenshots/POST-tournaments.png)

#### Retrieve a Tournament by ID

![Postman response showing retrieving a tournament by ID](screenshots/GET-tournaments-by-id.png)

#### Register a Member for a Tournament

![Postman response showing member registration for a tournament](screenshots/POST-member-to-tournament.png)

#### Search for Members by Name

![Postman response showing searching for member by name](screenshots/GET-member-by-name-search.png)

#### Search for Members by Phone Number

![Postman response showing searching for member by phone number](screenshots/GET-member-by-phone-search.png)

#### Search for Members by Membership Type

![Postman response showing searching for member by membership type](screenshots/GET-member-by-membership-search.png)

#### Search for Members by Tournament Start Date

![Postman response showing searching for member by tournament start date](screenshots/GET-member-by-tournament-start-search.png)

#### Search for Tournaments by Start Date

![Postman response showing searching for tournament by start date](screenshots/GET-tournaments-by-start-search.png)

#### Search for Tournaments by Location

![Postman response showing searching for tournament by location](screenshots/GET-tournaments-by-location-search.png)

### Running Locally in Docker

![Screenshot of the project running locally in Docker](screenshots/docker-screenshot.png)

![Screenshot of the project running locally in Docker](screenshots/docker-running-terminal.png)

### Deployment Screenshots

#### AWS RDS Deployed

![Screenshot showing AWS database deployed](screenshots/aws-rds-screenshot.png)

#### AWS RDS Inbound Rules

![Screenshot showing AWS RDS inbound rules](screenshots/aws-rds-security-groups.png)

#### API Deployed with Render

![Screenshot showing API deployed with Render](screenshots/render-deployed-api.png)

#### Render Outbound Ranges

![Screenshot showing Render's outbound ranges for deployed API](screenshots/render-outbound-ranges.png)

## GitHub Actions

A push to `main` (including PR merges) builds the Docker image and publishes it to `victorialeighsmith/golf-club:latest`.

![GitHub Actions showing Docker building on merge to main](screenshots/github-actions-screenshot.png)













