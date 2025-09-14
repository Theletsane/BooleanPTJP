# Public Transportation Journey Planner - PTJP



## Getting started

To make it easy for you to get started with GitLab, here's a list of recommended next steps.

Already a pro? Just edit this README.md and make it your own. Want to make it easy? [Use the template at the bottom](#editing-this-readme)!

## Add your files

- [ ] [Create](https://docs.gitlab.com/ee/user/project/repository/web_editor.html#create-a-file) or [upload](https://docs.gitlab.com/ee/user/project/repository/web_editor.html#upload-a-file) files
- [ ] [Add files using the command line](https://docs.gitlab.com/ee/gitlab-basics/add-file.html#add-a-file-using-the-command-line) or push an existing Git repository with the following command:

```
cd existing_repo
git remote add origin https://gitlab.cs.uct.ac.za/boolean-brotherhood/public-transportation-journey-planner-ptjp.git
git branch -M main
git push -uf origin main
```

## Integrate with your tools

- [ ] [Set up project integrations](https://gitlab.cs.uct.ac.za/boolean-brotherhood/public-transportation-journey-planner-ptjp/-/settings/integrations)

## Collaborate with your team

- [ ] [Invite team members and collaborators](https://docs.gitlab.com/ee/user/project/members/)
- [ ] [Create a new merge request](https://docs.gitlab.com/ee/user/project/merge_requests/creating_merge_requests.html)
- [ ] [Automatically close issues from merge requests](https://docs.gitlab.com/ee/user/project/issues/managing_issues.html#closing-issues-automatically)
- [ ] [Enable merge request approvals](https://docs.gitlab.com/ee/user/project/merge_requests/approvals/)
- [ ] [Set auto-merge](https://docs.gitlab.com/ee/user/project/merge_requests/merge_when_pipeline_succeeds.html)

## Test and Deploy

Use the built-in continuous integration in GitLab.

- [ ] [Get started with GitLab CI/CD](https://docs.gitlab.com/ee/ci/quick_start/index.html)
- [ ] [Analyze your code for known vulnerabilities with Static Application Security Testing (SAST)](https://docs.gitlab.com/ee/user/application_security/sast/)
- [ ] [Deploy to Kubernetes, Amazon EC2, or Amazon ECS using Auto Deploy](https://docs.gitlab.com/ee/topics/autodevops/requirements.html)
- [ ] [Use pull-based deployments for improved Kubernetes management](https://docs.gitlab.com/ee/user/clusters/agent/)
- [ ] [Set up protected environments](https://docs.gitlab.com/ee/ci/environments/protected_environments.html)

***

# Editing this README

When you're ready to make this README your own, just edit this file and use the handy template below (or feel free to structure it however you want - this is just a starting point!). Thanks to [makeareadme.com](https://www.makeareadme.com/) for this template.

# Public Transportation Journey Planner - TrainGraph Module

## Overview
The `TrainGraph` module is responsible for handling the train network data in Cape Town. It loads stations, route numbers, and trip schedules from CSV files and allows the application to:

- Find the nearest train stops to a given location.
- Compute the earliest arrival path between stations.
- Retrieve all train stops and trips.

This module is part of the larger Public Transportation Journey Planner project.

## Features
- Load train stops and trips from CSV files.
- Calculate earliest arrival paths using Dijkstra-like algorithm.
- Get nearest train stops for a specific coordinate.
- Handle multiple routes and trips.
- Store train trip metadata including route number, duration, and departure time.

## Usage
### Loading Data
```java
TrainGraph trainGraph = new TrainGraph();
trainGraph.loadTrainStops();
trainGraph.loadRouteNumber();

TrainStop nearest = trainGraph.getNearestTrainStop(-33.9580, 18.4600);
System.out.println("Nearest Stop: " + nearest.getName());

TrainGraph.Result result = trainGraph.findEarliestArrival("Cape Town", "Bellville", LocalTime.of(8, 30));
System.out.println(result);

List<TrainStop> stops = trainGraph.getTrainStops();
List<TrainTrips> trips = trainGraph.getTrainTrips();

########################################################################################################################
# Public Transportation Journey Planner - TaxiGraph Module

## Overview
The `TaxiGraph` module manages the taxi network data for Cape Town. It loads taxi stops and trips from CSV files and provides functionality for:

- Finding nearest taxi stops to a given location.
- Computing shortest-duration paths between taxi stops.
- Accessing all taxi stops and trips loaded in the network.

This module complements the `TrainGraph` module to provide a complete public transport journey planner.

## Features
- Load taxi stops and trips from CSV files.
- Find nearest stops using coordinates.
- Compute shortest-duration routes using Dijkstra's algorithm.
- Supports basic trip metadata (departure, destination, duration).

## Usage

### Loading Data
```java
TaxiGraph taxiGraph = new TaxiGraph();
taxiGraph.loadData();

TaxiStop nearest = taxiGraph.getNearestTaxiStop(-33.9580, 18.4600);
System.out.println("Nearest Taxi Stop: " + nearest.getName());

TaxiGraph.Result result = taxiGraph.findShortestDuration("StopA", "StopB");
System.out.println(result);

##########################################################################################################################

# Public Transportation Journey Planner - Graph

A Java-based multimodal journey planner for combining **taxi**, **train**, and **walking** routes.

## Features

- Supports taxi and train stops and trips.
- Computes walking connections between nearby stops (within 0.5 km).
- Finds outgoing trips from any stop, including multimodal connections.
- Finds nearest taxi/train stops for given coordinates.
- Provides a total combined graph of all stops and trips.

## Project Structure


## Usage

```java
Graph graph = new Graph();

// Load all data
graph.loadGraph();

// Build the combined graph (includes walking trips)
graph.makeTotalGraph();

// Get outgoing trips from a stop
Stop myStop = graph.getNearestTaxiStart(-33.95, 18.47);
List<Trip> trips = graph.getOutgoingTrips(myStop);

// Find the nearest train stop
TrainStop nearestTrain = graph.getNearestTrainStart(-33.95, 18.47);
############################################################################################################################################################
# Public Transportation Journey Planner - User API

This module provides RESTful endpoints for interacting with taxi stop data in the **Public Transportation Journey Planner** system.

## Features
- Retrieve the nearest taxi stops based on a GPS location.
- Configure how many taxi stops should be returned in search results.

## Technologies
- Java 19
- Spring Boot 3
- Jackson (for JSON parsing)

## Endpoints

### `POST /api/nearest-taxi-stop`
Find the nearest taxi stops to a given location.

**Request Body:**
```json
{
  "location": {
    "latitude": -33.9249,
    "longitude": 18.4241
  }
}

//#endregion