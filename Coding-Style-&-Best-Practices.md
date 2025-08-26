# Coding Style & Best Practices

## General Rules
- Follow [PEP 8](https://peps.python.org/pep-0008/) for Python code.
- Follow [docstrings](http://github.com/google/styleguide/blob/gh-pages/pyguide.md#38-comments-and-docstrings) to document Python code.
- Use clear, descriptive variable and function names.
- Keep functions small and focused.
- Add comments for non-obvious logic.
- Use docstrings for modules, classes, and functions.

## ROS & Robotics-Specific
- Keep node responsibilities minimal.
- Use ROS parameters for configurable values.
- Handle exceptions gracefully to avoid crashes.
- Ensure all messages have correct units (e.g., meters, seconds).

## Version Control Practices
- Avoid committing large binary files unless necessary.
- Do not commit personal test data — put it in `.gitignore`.
- Keep commits logically grouped.

---
[← Repository Conventions](Repository-Conventions) | [Next → Software Testing & Debugging](Software-Testing-&-Debugging)
