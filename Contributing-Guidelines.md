We welcome and appreciate contributions to the **DevCamper** project! Whether you're fixing a bug, improving documentation, adding new features, or reporting an issue, your contribution will help make the project better for everyone.

Please take a moment to review these guidelines to ensure a smooth and effective contribution process.

## Table of Contents

- [How to Contribute](#how-to-contribute)
  - [Reporting Issues](#reporting-issues)
  - [Feature Requests](#feature-requests)
- [Code of Conduct](#code-of-conduct)
- [Contributing to Code](#contributing-to-code)
  - [Forking the Repository](#forking-the-repository)
  - [Creating a Branch](#creating-a-branch)
  - [Making Your Changes](#making-your-changes)
  - [Commit Messages](#commit-messages)
  - [Submitting a Pull Request](#submitting-a-pull-request)
- [Code Style Guidelines](#code-style-guidelines)
- [Testing](#testing)
- [Documentation](#documentation)
- [Join the Discussion](#join-the-discussion)

---

## How to Contribute

There are several ways you can contribute to **DevCamper**:

1. **Reporting Bugs**: Found a bug? Let us know by creating an issue.
2. **Fixing Bugs**: Check the list of open issues and fix any bugs you're interested in.
3. **Adding Features**: Help us expand the project by developing new features.
4. **Improving Documentation**: Clear, well-structured documentation is critical to the project. You can help by enhancing existing docs or adding new ones.

### Reporting Issues

When submitting an issue, please include the following:

- A clear title and description.
- Steps to reproduce the issue.
- If applicable, screenshots, logs, or code snippets.
- Your development environment (Node.js version, MongoDB version, etc.).

### Feature Requests

We are always open to new ideas. If you have a suggestion for a new feature:

- Open an issue and describe the feature in detail.
- Explain why the feature would be beneficial.
- If possible, suggest a solution or approach.

We recommend discussing your ideas before submitting large pull requests to ensure alignment with the project goals.

## Code of Conduct

We follow a **Code of Conduct** to ensure the **DevCamper** community remains welcoming and productive for everyone. Please make sure to be respectful and considerate in all your communications and contributions.

[View the full Code of Conduct here.](#link-to-code-of-conduct-page)

## Contributing to Code

### Forking the Repository

To contribute code, follow these steps:

1. **Fork the repository**: Click on the `Fork` button at the top-right of the GitHub page to create your own copy of the repository.
2. **Clone the repository**: Clone your forked repository to your local machine using the following command:
   ```bash
   git clone https://github.com/<your-username>/devcamper.git
   ```

### Creating a Branch

1. **Create a new branch**: Use the following Git command to create a new branch for your changes.
   ```bash
   git checkout -b feature/your-feature-name
   ```
   - Make sure to name your branch based on the feature or fix you're working on (e.g., `feature/add-auth`, `bugfix/fix-signup-bug`).

### Making Your Changes

1. **Code your changes**: Write clean and readable code, following the project's [Code Style Guidelines](#code-style-guidelines).
2. **Test your changes**: Ensure that your changes don’t break any existing functionality.

### Commit Messages

When committing your changes, please follow these guidelines:

- Use present-tense, concise language (e.g., "Add user authentication feature").
- Provide a detailed explanation if the commit introduces significant changes.

```bash
git commit -m "Fix login bug when using invalid tokens"
```

### Submitting a Pull Request

1. **Push your branch**:
   ```bash
   git push origin feature/your-feature-name
   ```
2. **Create a Pull Request (PR)**: Once your branch is pushed, go to your forked repository on GitHub and create a Pull Request (PR) to merge your changes into the main repository.
3. **Provide a descriptive PR title and summary**: Explain the purpose of your changes, referencing any related issue numbers.

The project maintainers will review your PR, provide feedback, and potentially request changes. Once approved, your changes will be merged into the main branch.

---

## Code Style Guidelines

To ensure consistency and maintainability, we ask contributors to follow these coding standards:

- **JavaScript**: Follow the [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript).
- **Linting**: The project uses ESLint for linting. Run the linter before committing your code:
   ```bash
   npm run lint
   ```
- **Formatting**: The project uses [Prettier](https://prettier.io/) for code formatting. Run the following command before submitting:
   ```bash
   npm run format
   ```

---

## Testing

We require all contributors to write and run tests before submitting code.

- **Write Unit Tests**: Add unit tests for any new functionality or bug fixes.
- **Run Tests**: Ensure that all tests pass by running:
   ```bash
   npm test
   ```
- **Test Coverage**: Aim for good test coverage and include tests for edge cases.

---

## Documentation

When contributing to **DevCamper**, it’s important to document your changes.

- Update any relevant documentation pages, including API documentation and usage guides.
- If you're adding new features, create new documentation pages as needed.

---

## Join the Discussion

If you have any questions, ideas, or feedback, feel free to join our discussions:

- **GitHub Discussions**: Check out the [discussions section](#link-to-discussions) to ask questions or propose ideas.
- **Issues**: If you encounter any problems or want to suggest improvements, feel free to open a new issue.

---

Thank you for contributing to **DevCamper**! Your involvement helps make this project better for the entire community. 🎉

