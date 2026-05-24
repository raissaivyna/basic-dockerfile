# Basic Dockerfile

A basic Dockerfile using Alpine Linux that prints a greeting message.
Supports a dynamic name argument for the advanced version.

## Usage

Build the image:

    docker build -t hello-captain .

Run with default greeting:

    docker run hello-captain

Output: Olá, Capitão!

Run with custom name:

    docker run hello-captain YourName!

Output: Olá, YourName!

## How it works

- ENTRYPOINT defines the fixed command: echo "Olá,"
- CMD defines the default argument: "Capitão!"
- When a custom argument is passed, it replaces CMD

## Base image

Alpine Linux (latest) — ~8MB minimal Linux distribution
