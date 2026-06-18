# Recipe Classification with Jinja Templates

# Task / Domain

This project focuses on the domain of recipe analysis. The task is recipe classification. For each recipe, the generated prompt asks a language model to determine whether the recipe is vegetarian, whether it is vegan, and which cuisine it belongs to.

# What the Jinja Template Does

The Jinja template generates prompts automatically from recipe data stored in a JSON file. It inserts recipe information into a reusable prompt structure and dynamically creates classification instructions.

The template uses loops to generate multiple classification checks and conditional logic to optionally include explanations. It also generates different prompt variants depending on the metadata of each recipe task. For example, some prompts include explanation instructions, while others ask the model to return only the final classification labels.

The classification checks are generated dynamically from the JSON input, allowing different recipes to require different checks without changing the Python code.

# Why Jinja is Appropriate

Jinja is appropriate because the prompts share a common structure while the recipe content changes. The template supports reusable components, loops, and conditional statements, making prompt generation more flexible and maintainable.

This project demonstrates the advantages of a templating engine over simple Python string formatting. The prompts contain repeated classification checks, optional sections, and conditional logic that depend on the recipe data. With Jinja, the prompt structure is separated from the application logic, making the system easier to maintain, extend, and reuse across different recipe datasets.
