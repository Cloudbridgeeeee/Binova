# Binova: proposed AWS architecture

Binova runs on AWS so truck and depot data can be processed every day, route plans are ready before the morning shift, and every recycling figure traces back to the tickets and images behind it.

## Request flow

1. Trucks and depots
2. AWS IoT Core
3. Amazon S3
4. SageMaker AI
5. Location Service
6. Supervisor approval
7. DynamoDB
8. QuickSight

## Services

### AWS IoT Core

**Role:** Receive truck and sensor data

Accepts GPS positions from trucks and readings from bin fill sensors over secure connections, separated per operator.

### Amazon S3

**Role:** Store tickets and images

Keeps weighbridge tickets, depot photos and route histories with encryption, versioning and per-operator prefixes.

### Amazon SageMaker AI

**Role:** Forecast volume and read images

Trains and hosts the waste volume forecasts and the depot image models, evaluated against confirmed tallies before release.

### Amazon Location Service

**Role:** Calculate routes

Provides road distances, travel times and truck restrictions that the optimiser uses to build each route plan.

### Amazon DynamoDB

**Role:** Keep plans and tonnage records

Stores approved routes, collections, material tallies and audit events with fast reads for supervisors and drivers.

### Amazon QuickSight

**Role:** Share dashboards

Publishes coverage, tonnage and recycling dashboards for authorities and producer schemes with row-level access control.

## Principles

- **Data stays with the operator**. Each authority and contractor's data is isolated and kept in its agreed AWS region.
- **Every tonne is traceable**. Tickets and images are kept unchanged, so every recycling figure links to its source.
- **Ready before the shift**. Managed services build the day's plans overnight without idle servers.

## Safeguards

- **People approve the plan**. Binova proposes routes. Supervisors review and approve them, and drivers can report roads or stops the plan got wrong.
- **Estimates, clearly labelled**. Material estimates show their confidence. Depot staff confirm tallies before they count towards any recycling credit.
- **Data informs, people decide**. Coverage data supports oversight; contract penalties and enforcement stay with officials and their processes.
- **Least-privilege access**. Role-based permissions, encrypted data and a full log of who viewed and changed what.

## MVP scope

We start with one collection zone and its trucks and depot. Binova learns the zone's waste pattern, supervisors approve daily route plans, and depot staff confirm material estimates, so the first monthly report shows distance, tonnage and recycling from real data.

- Truck GPS and weighbridge import
- Area and day volume forecasts
- Daily route plans for approval
- Depot material estimates
- Monthly collection and recycling report
