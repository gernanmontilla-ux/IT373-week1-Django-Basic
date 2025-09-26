# IT373 Week 1 Setup Reflection

Setting up the Django development environment for IT373 Week 1 came with a few hurdles, but each one helped deepen my understanding of how web development tools work in practice.

# Virtual Environment Setup:
One of the early issues I ran into was properly activating the virtual environment and ensuring Django was installed inside it rather than globally on my system. I resolved this by using python -m venv .venv, activating it, and installing packages within the environment. This made me appreciate the importance of isolated environments to prevent conflicts across different projects.

# Understanding Template Inheritance:
Django’s template inheritance was confusing at first, especially grasping how {% block %} tags work and how child templates build off a base layout. I experimented with different template structures and followed along with the examples from class, which helped me understand how inheritance keeps design consistent while allowing flexibility in specific sections.

# Working with URL Routing:
Routing URLs to views also presented some challenges, particularly with duplicate paths and import errors. As I worked through the issues, I learned the value of giving routes distinct names and carefully following Django’s URL configuration pattern.

# Git Integration:
Getting Git set up for the project took some adjustment too. I had to learn how to manage commits effectively and configure a .gitignore file to exclude files that shouldn't be tracked—like the virtual environment. This process gave me a clearer picture of how version control supports project organization and collaboration.

Overall, these challenges were valuable learning experiences that helped strengthen both my technical and problem-solving skills—especially as I got more comfortable with Django’s MVT structure.