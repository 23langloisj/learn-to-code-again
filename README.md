## Fall 2026 Moth Challenge:

Thank you for applying to Sandbox! The first step in our developer recruiting process is a take-home challenge, which you should look to complete in the next 7 days. This is an *open-ended* problem, so don't worry if your answer is not perfect. Allocate **about 6 hours** this week to sit down and do the problem. We are not enforcing the time limit; you have as much time as you need, but please do not overwork yourself. In your submission, we will be looking for how you structure your code over small details. 

Please finish this challenge by **11:59 PM on Monday 5/11**. We look forward to hearing from you. Good luck! 😃

## **Synopsis:**

**Based on the application form you filled out, you have chosen to complete the Moth (backend) challenge.** 

One of our past client projects was a web app called `CarpoolNU`. The goal of this app is to allow students from Northeastern to connect with other students to carpool to and from various destinations. For example, a common scenario in which `CarpoolNU` aims to help is when students are looking for carpools to co-ops located both in and outside of the City of Boston.

As for how `CarpoolNU` works, users are able to select their role either as a `RIDER` or `DRIVER` (i.e they are either looking for someone to drive them or offering to drive others). Additionally, users must input details such as starting and destination locations, which days they will carpooling, and some basic profile info. Finally, based on this user data, `CarpoolNU` will apply a recommendation algorithm to determine which users should be matched into carpool groups.

For this challenge, we will be implementing a simplified version of the above. :^)

## Creating the CarpoolNU REST API:

For the backend challenge, you must create a REST API. **You can use any language/framework you want, but please leave a *README* with clear instructions on how to run your code (more details on the *README* below).** Your backend should run locally on port `8080`. You will be provided with a frontend to interact with the different web app functionalities with the goal being to test out the app end-to-end. The API itself is specified via an OpenAPI/Swagger document. If you’re not familiar, that’s ok! It’s basically a standard way of specifying how all of the endpoints in an API should behave, including sample request and response types.

[**Here is the spec for the Carpool API that you should implement in this challenge.**](https://challenge-server.vercel.app/carpool)

If your backend works as expected, your submission should be able to connect to the frontend we have provided. We will also run your backend against automated tests to ensure correctness. You should assume that your backend could be worked on by other developers in the future, so it should be readable and scalable. Your implementation should be open to extension to support additional features that may make sense for the platform.

### API Flow

While CarpoolNU does not have a single specific API flow, the primary use cases that the API in this challenge will cover are described below:

- In the version of the app you will build, a user will be able to sign up only as a rider, not a driver. A user will be shown a page with a form requesting details allowing them to sign up on the platform. Part of this form will have a dropdown menu allowing the user to choose start and end locations for carpooling. This feature will rely on a GET request to the `/locations` endpoint.
- When the user submits the form, the frontend will call the POST `/riders/create` endpoint. The rider user should be created on success or fail with the appropriate error.
    - Note: A rider’s first and last names cannot be empty. Locations must already exist in the database.
- The rider is now created and wants to find carpool groups, so the frontend will call the GET `/drivers/recommendations` endpoint to display drivers whose groups the rider is recommended to join. (See below for the rules of the driver recommendation algorithm).
- When the rider selects a carpool group on the frontend that they wish to join, the frontend will send a PATCH request to the `/rider/join` endpoint to request that the rider be added to that driver’s group. The rider should be added if eligible or fail if not.
    - Note: this endpoint should fail if the rider is already in the driver’s group to begin with.
- When the rider requests to be removed from a carpool group on the frontend, the frontend will send a PATCH request to the `/rider/leave` endpoint which will attempt to remove the given rider from the driver’s group. The rider should be removed if eligible or fail if not.
    - Note: this endpoint should fail if the rider is not in the driver’s group to begin with.

### Rules of the Recommendation Algorithm

The recommendation algorithm will abide by some rules that are ordered by priority. First, one or both of the optional filters `remainingSeats` and `academicYears` may be provided. If either or both of these filters are provided, then only drivers matching those filters should be returned. Next, all drivers returned must have at least some date overlap (inclusive) with the given rider. Note that two date ranges are considered to be overlapping if they have at least one day in common (e.g. 01/01/2023 - 01/10/2023 and 01/10/2023 - 01/20/2023 are overlapping, but 01/01/2023 - 01/10/2023 and 01/11/2023 - 01/20/2023 are not).

Once the filters (if provided) have been applied, the list of recommended drivers should first be sorted by cumulative distance, increasing. “Cumulative distance” is defined as the Cartesian distance between a rider’s start location and and a driver’s start location summed with the Cartesian distance between a rider’s end location and a driver’s end location. Next, only if the `remainingSeats` filter was not provided, drivers should be ordered by number of remaining seats, decreasing. Finally, to break any remaining ties that may remain, drivers should be placed in ascending numerical order according to driver ID (e.g. driver with ID 1 first, then 2, etc.).

## Input Data:

For the scope of this challenge, you can download sample data that we have provided [here](https://challenge-server.vercel.app/carpool/users_data.json) and [here](https://challenge-server.vercel.app/carpool/locations_data.json). The first data file contains users on the platform, both riders and drivers. The second data file contains the list of carpool locations (both to and from) that are available on the platform. We expect your API to return responses based on this input data, so make sure you don’t modify these files in your final submission!

Your backend should be relying on a temporary database that gets initialized from the static JSON files provided. The database should therefore be reset each time your backend is restarted, and changes to the database while running the backend should not be persisted to the JSON files (although it is fine if you modify the JSON files while testing).

## Testing & Validation:

You should allocate some time to test your code as well. This can just be manual testing, but do make sure everything is working as you expect.

For the `/drivers/recommendations/{riderId}` we have included a sample response and request in the API spec to help you test your recommendation endpoint (assuming you use the given sample data as is).

As for validation, the endpoints you implement should ensure that the input provided is valid and well-formed, and return the correct error based on the API spec if not. The notes provided on specific endpoints above give some indication of where validation is needed, but do not necessarily cover all cases. Apart from this validation, the request bodies should not be sanitized.

## Running the Frontend:

As you are working on a backend challenge, we have provided frontend code inside the folder `frontend`, but you won't be able to see the source frontend code. Though the `frontend` folder contains a lot of files, you don't need to know how the frontend is implemented. Follow the steps below in your **terminal**:

1. Inside the repository, run `yarn global add serve`. If you don't have yarn installed, you can refer to the documentation here: [install Yarn](https://classic.yarnpkg.com/en/docs/install/#mac-stable). Since installing `yarn` also requires you to have `npm`, you can refer to the documentation here to download `npm`: [How to install npm](https://www.npmjs.com/get-npm). 
2. Run `npx serve -s frontend`, this will start up the frontend at `localhost:3000`.

## README.md:

Along with your implementation, we would like you to include a [README](https://www.mygreatlearning.com/blog/readme-file/). For this README please include the following details:

- How to run your backend implementation
- Your thought process/how you designed your backend
- The primary technical problems you ran into while implementing this challenge
- Approximate time it took you to complete this project

## Deliverables:

- Implement a backend with the endpoints outlined [here](https://challenge-server.vercel.app/carpool)
- Include a README as outlined above

## **Submitting:**

Please commit to a *new* feature branch and submit on GitHub by opening a **Pull Request (PR)** targeting the `main` branch. If you have time, feel free to leave comments in your PR explaining your code, but don't feel like you need to go overboard. Once again, concision is key!

‼️ ***Please leave the PR open. Do not merge your submission branch directly to* `main` *. We will penalize any submissions that do so.***

## **Tips and Notes:**

- You can do this with ***any*** language or framework you would like (as long as it’s clear how we should run your code).
- If you run into any questions or confusions, don't hesitate to reach out to us through email.
- Do NOT commit your large dependency source code folders (e.g. `node_modules`) to your repository. You can use a [.gitignore](https://www.freecodecamp.org/news/gitignore-what-is-it-and-how-to-add-to-repo/) file to do this.
- **Do NOT use generative AI (ChatGPT and similar) to create any part of your submission. We want to see how *you* code, not how an AI model does :)**
