# FleetBook — Vehicle Booking System

CST8917 Serverless Applications — Lab 3

FleetBook is an end-to-end serverless vehicle booking system built with Azure Service Bus, Azure Functions, Azure Logic Apps, and Office 365 Outlook.

Customers submit vehicle booking requests through a web client. Requests are placed in a Service Bus queue, processed by a Logic App, evaluated by an Azure Function, and routed to filtered topic subscriptions. Customers receive either a confirmation or rejection email.
## Student Information

| Field | Details |
|---|---|
| Student Name | Xinyi Zhao |
| Student Number | 040953633 |
| Course | CST8917 — Serverless Applications |
| Lab | Lab 3 — FleetBook |
| Semester | Spring/Summer 2026 |

## Demo Video

https://youtu.be/r_gA58xHzcA

> The video is uploaded as an unlisted YouTube video.
> #### Demo Recording Note

The demo was recorded using single-window screen capture. When the confirmation and rejection emails were opened during the recording, the email application appeared in a separate window and was therefore not visible in the captured video.

The demo still includes the actions used to open both emails. Screenshots of the successfully received confirmation and rejection emails are included in this README under the End-to-End Results section as supporting evidence.

## Architecture

```mermaid
flowchart LR
    Client["FleetBook Web Client"]
    Queue["Service Bus Queue<br/>booking-queue"]
    Logic["Logic App<br/>process-booking"]
    Function["Azure Function<br/>check-booking"]
    Condition{"Confirmed?"}
    ConfirmEmail["Confirmation Email"]
    RejectEmail["Rejection Email"]
    Topic["Service Bus Topic<br/>booking-results"]
    ConfirmSub["confirmed-sub"]
    RejectSub["rejected-sub"]

    Client --> Queue
    Queue --> Logic
    Logic --> Function
    Function --> Logic
    Logic --> Condition
    Condition -->|True| ConfirmEmail
    Condition -->|False| RejectEmail
    ConfirmEmail --> Topic
    RejectEmail --> Topic
    Topic -->|label = confirmed| ConfirmSub
    Topic -->|label = rejected| RejectSub
```

## Azure Resources

| Resource | Name |
|---|---|
| Resource Group | `rg-serverless-lab3` |
| Region | `West US 3` |
| Service Bus Namespace | `cst8917-fleetbook-serbus` |
| Booking Queue | `booking-queue` |
| Results Topic | `booking-results` |
| Confirmed Subscription | `confirmed-sub` |
| Rejected Subscription | `rejected-sub` |
| Function App | `cst8917-fleetbook-funcapp` |
| Logic App | `process-booking` |

The Service Bus namespace uses the Standard pricing tier because topics and subscriptions are not supported by the Basic tier.

## Workflow

1. A customer submits a booking through `client.html`.
2. The web client sends the booking request to `booking-queue`.
3. The Logic App checks the queue every 30 seconds.
4. The Logic App decodes and parses the Service Bus message.
5. The `check-booking` Azure Function evaluates vehicle availability and calculates pricing.
6. The Logic App checks the returned booking status.
7. Confirmed bookings follow the True branch and receive a confirmation email.
8. Rejected bookings follow the False branch and receive a rejection email.
9. The result is published to the `booking-results` topic.
10. SQL filters route the result to the appropriate subscription.

## Topic Filters

The confirmed subscription uses:

```sql
sys.label = 'confirmed'
```

The rejected subscription uses:

```sql
sys.label = 'rejected'
```

## Azure Function

The Function App provides two HTTP-triggered functions:

| Function | Purpose |
|---|---|
| `health` | Verifies that the Function App is running |
| `check-booking` | Evaluates bookings and calculates prices |

The booking function:

- Matches the requested vehicle type and pickup location.
- Checks vehicle availability.
- Selects the available vehicle with the lowest mileage.
- Calculates the base rental price.
- Adds optional GPS, child-seat, and insurance charges.
- Applies a 10% base-price discount for rentals of seven days or longer.
- Returns either `confirmed` or `rejected`.

## Local Setup

### Prerequisites

- Python 3.11 or 3.12
- Azure Functions Core Tools v4
- Azurite
- Visual Studio Code
- REST Client extension for VS Code

### Create the Python Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### Configure Local Settings

Copy the example settings file:

```bash
cp local.settings.example.json local.settings.json
```

The local settings file should contain:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "python"
  },
  "Host": {
    "CORS": "*"
  }
}
```

Start Azurite, then run:

```bash
func start
```

Verify the local health endpoint:

```text
http://localhost:7071/api/health
```

Expected response:

```json
{
  "status": "healthy",
  "service": "FleetBook Function App",
  "fleet_size": 10
}
```

## Function Testing

Open `test-function.http` with the VS Code REST Client extension and run each request.

| Test | Expected result |
|---|---|
| Health check | Healthy, fleet size 10 |
| Sedan in Ottawa | Confirmed, V001, $200 |
| Sedan in Montreal | Rejected |
| SUV in Toronto | Confirmed, V002, $925 |
| Truck in Toronto | Rejected |
| Van in Vancouver | Confirmed, V006, $745.50 |
| SUV in Ottawa | Confirmed, V009, $150 |
| Missing required fields | HTTP 400 |
| Invalid JSON | HTTP 400 |

## Running the Web Client

Start a local web server from the project directory:

```bash
python3 -m http.server 8000
```

Open:

```text
http://localhost:8000/client.html
```

Expand the Service Bus configuration section and enter:

- Namespace: `cst8917-fleetbook-serbus`
- SAS policy: `RootManageSharedAccessKey`
- SAS key: the Service Bus Primary Key

The SAS key is entered at runtime and is not stored in this repository.

## End-to-End Results

### Confirmed Booking

A sedan booking in Ottawa was confirmed successfully.

- Booking ID: `BK-0001`
- Vehicle: `V001`
- Price: `$200`
- Logic App branch: True
- Confirmation email: Sent

![Confirmed Logic App workflow](screenshots/logic-app-workflow-confirmed.png)

![Confirmation email](screenshots/comfirm-email.png)

### Rejected Booking

A sedan booking in Montreal was rejected because all matching vehicles were already booked.

- Booking ID: `BK-0002`
- Logic App branch: False
- Rejection email: Sent

![Rejected Logic App workflow](screenshots/logic-app-workflow-reject.png)

![Rejection email](screenshots/rejected-email.png)

## Azure Resource Evidence

### Resource Group

![Resource group overview](screenshots/rg-overview.png)

### Service Bus Namespace

![Service Bus overview](screenshots/service-bus-overview.png)

### Booking Queue

![Booking queue overview](screenshots/booking-queue-overview.png)

### Booking Results Topic

![Booking results topic](screenshots/booking-result-overview.png)

### Confirmed Subscription

![Confirmed subscription](screenshots/confirmed-sub.png)

### Rejected Subscription

![Rejected subscription](screenshots/rejected-sub.png)

### Function App

![Function App overview](screenshots/function-app-overview.png)

## Security

This repository does not contain Azure credentials.

The following files and values must never be committed:

- `local.settings.json`
- Service Bus Primary Key
- Service Bus connection string
- Generated SAS tokens
- Python virtual environments
- Azurite local storage data

`local.settings.example.json` contains only safe placeholder/local-development values.

> The browser client uses a Service Bus SAS key directly only for this educational lab. A production application should use a backend API, managed identity, and least-privilege access policies.

## AI Use Disclosure

Generative AI tools were used as a learning and troubleshooting assistant during this lab. AI assistance helped clarify Azure Portal configuration steps, interpret error messages, verify expected test results, and organize the project documentation.

All Azure resources were configured by the student. 

In short: the AI provided directions, but the student still had to click every Azure button and convince every cloud service to cooperate;)
