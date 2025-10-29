Welcome to the FitnessLogApp wiki!
# FitnessLogApp Architecture: Layer Flow

This document outlines the layered architecture used in the FitnessLogApp, explaining the role of each layer and how they interact. This architecture promotes separation of concerns, making the application more maintainable, scalable, and testable. 

---

## Layers Overview

The application is structured into the following distinct layers:

1.  **Presentation Layer (`FitnessLog.Presentation`)**: Handles user interaction and displays information.
2.  **Service Layer (`FitnessLog.Service`)**: Contains business logic and orchestrates operations.
3.  **Domain Layer (`FitnessLog.Domain`)**: Defines the core entities and business objects.
4.  **Infrastructure Layer (`FitnessLog.Infrastructure`)**: Manages data access and external concerns (like databases).



---

## How it Works: Request Flow

A typical request flows through the layers like this:

1.  **User Interaction**: A user interacts with the **Presentation Layer** (e.g., clicks a button on a web page to log a workout).
2.  **Controller Action**: The corresponding Controller (`WorkoutController` in the Presentation Layer) receives the request.
3.  **Business Logic Execution**: The Controller calls a method in the **Service Layer** (`WorkoutService`) to perform the required business operation (e.g., `LogWorkout`).
4.  **Domain Objects**: The Service Layer might use or create **Domain Layer** objects (`Workout`, `ApplicationUser`) to represent the data involved.
5.  **Data Access**: The Service Layer interacts with the **Infrastructure Layer** (`ApplicationDbContext`) to retrieve or persist data in the database.
6.  **Response Generation**: The data flows back up through the layers. The Infrastructure Layer returns data to the Service Layer, which processes it and returns a result to the Presentation Layer.
7.  **Display to User**: The Presentation Layer (Controller and Views) uses the result to render the appropriate response or view for the user. 

---

## Layer Responsibilities

### 1. Presentation Layer (`FitnessLog.Presentation`)

* **Purpose**: Manages user interface (UI) and user experience (UX). It's the entry point for user requests.
* **Components**: Controllers (like `WorkoutController`, `HomeController`), Views (`.cshtml` files), ViewModels (`LogWorkoutViewModel`), `wwwroot` (static files like CSS, JS, images).
* **Dependencies**: Depends primarily on the **Service Layer** to execute actions and retrieve data.

### 2. Service Layer (`FitnessLog.Service`)

* **Purpose**: Contains the application's business logic. It coordinates tasks and operations, acting as a mediator between the Presentation and Infrastructure layers.
* **Components**: Service interfaces (`IWorkoutService`), Service implementations (`WorkoutService`).
* **Dependencies**: Depends on the **Domain Layer** (for business objects) and the **Infrastructure Layer** (for data access).

### 3. Domain Layer (`FitnessLog.Domain`)

* **Purpose**: Represents the core business concepts and rules. Contains the fundamental entities of the application.
* **Components**: Entities (`Workout`, `ApplicationUser`).
* **Dependencies**: This layer typically has **no dependencies** on other layers. It's the heart of the application. 

### 4. Infrastructure Layer (`FitnessLog.Infrastructure`)

* **Purpose**: Handles technical concerns like data persistence, external service interactions, logging, etc. It implements interfaces defined in other layers (often the Domain or Service layer, though not explicitly shown in these files).
* **Components**: Database context (`ApplicationDbContext`), Migrations, potentially Repositories (though not explicitly shown).
* **Dependencies**: Depends on the **Domain Layer** (to know which entities to persist). It often relies on external libraries like Entity Framework Core. 
