# Welcome to the Project Management Tool Wiki

This wiki serves as the central documentation for the Project Management Tool, an internal utility crafted to streamline project tracking, task management, and team collaboration within an organizational setting. Drawing parallels with systems like ClickUp, our tool is engineered to foster productivity and provide clear insight into project dynamics.

## Introduction

In today's fast-paced work environment, staying on top of every project detail is paramount. The Project Management Tool is built with this in mind, offering a bird's-eye view of the ongoing projects along with granular details of individual tasks. This documentation will guide you through each segment of the tool, helping you to navigate and utilize it effectively.

## System Overview

The tool comprises several modules, each designed to offer specific functionality:

* Dashboard: Acts as the operational hub, providing status updates, task summaries, and quick access to project metrics.
* Task Management: Enables users to create, assign, and track tasks through different stages of development.
* Resource Allocation: Visualizes how resources are distributed across various roles and projects.

This documentation is divided into sections that detail the setup process, core features, and guidelines for contributing to the tool's development.

## Getting Started

Setting up the Project Management Tool on your local machine is straightforward. Ensure you have Git installed and are familiar with basic terminal or command prompt operations.

## Prerequisites
Git (Version control system)
Web Browser (Chrome, Firefox, Edge, etc.)

## Installation
```src
git clone https://github.com/your-organization/project-management-tool.git
cd project-management-tool
```

Open the html by double-clicking the html file

# Core Features

## Dashboard
The dashboard is the nerve center of the Project Management Tool. Here, users can find:

* ### Task Status Dials: Circular gauges representing the distribution of tasks across various statuses (e.g., Open, In Progress, Blocked, Done).
* ### Resource Distribution Graph: A donut chart displaying the allocation of different roles in the project (e.g., Frontend, Backend, QA).

Each component on the dashboard is interactive, offering drill-down capabilities to view tasks in detail.

## Task Management
Tasks are the fundamental units within our tool. They can be created, assigned, and transitioned between statuses. The Task Management module provides features such as:

* ### Task Creation: Define new tasks with titles, descriptions, and assignees.
* ### Progress Tracking: Update and monitor the progress of tasks through predefined statuses.
* ### Time Logging: Record the time spent on tasks for accurate project tracking and resource management.

## Resource Allocation
Understanding the distribution of human resources is crucial. The Resource Allocation module provides insights into:

* ### Role Distribution: Shows how many individuals are allocated to different roles within the project.
* ### Capacity Planning: Helps to manage workloads and identify areas where additional resources may be needed.


# Contribution Guidelines
The success of the Project Management Tool relies on the active contributions and feedback from its users. If you're looking to contribute, here are some steps to follow:

1. ### Fork the Repository: Create a personal fork of the project on GitHub.
2. ### Create a Feature Branch: Make changes in a specific branch dedicated to the feature or fix.
```src
git checkout -b feature-1
```
3. ### Commit Changes: Use clear, concise commit messages that describe the modifications.
```src
git commit -am 'adding feature'
```
4. ### Push to Your Fork: Upload your branch to GitHub.
```src
git push origin feature-1
```
5. ### Open a Pull Request: Initiate a discussion about your contribution by opening a pull request.

When contributing, keep in mind the coding standards and practices established by the project maintainers. Adhere to the coding conventions and include