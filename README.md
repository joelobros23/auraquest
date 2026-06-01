# AuraQuest - GBHENQ3

![AuraQuest Logo Placeholder](https://via.placeholder.com/150x75?text=AuraQuest+Logo)

**Embark on an Epic Quest, Forge Your Destiny.**

AuraQuest - GBHENQ3 is a robust, immersive, and evolving web-based adventure game built with Ruby on Rails. It invites players to step into a vibrant, mystical world, where ancient legends intertwine with dynamic player choices. Explore vast lands, uncover hidden secrets, master powerful abilities, craft legendary gear, and engage in strategic combat. GBHENQ3 represents this specific iteration or universe within the broader AuraQuest multiverse, offering a unique blend of narrative depth and player agency.

---

## Table of Contents

*   [🌟 About the Project](#-about-the-project)
    *   [The Vision](#the-vision)
    *   [Why AuraQuest - GBHENQ3?](#why-auraquest---gbhenq3)
    *   [Built With](#built-with)
*   [✨ Key Features](#-key-features)
    *   [Gameplay & Lore](#z-gameplay--lore)
    *   [Technical Architecture](#technical-architecture)
*   [🚀 Getting Started](#-getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Installation](#installation)
    *   [Running Tests](#running-tests)
*   [🛠️ Contributing](#%EF%B8%8F-contributing)
    *   [How to Contribute](#how-to-contribute)
    *   [Contribution Guidelines](#contribution-guidelines)
    *   [Reporting Bugs & Suggesting Features](#reporting-bugs--suggesting-features)
*   [🛡️ License](#%EF%B8%8F-license)
*   [👋 Contact](#-contact)
*   [🙏 Acknowledgements](#-acknowledgements)

---

## 🌟 About the Project

In the realm of Aethelgard, where the veil between worlds thins and ancient magic stirs, a new era of heroes is called upon. AuraQuest - GBHENQ3 thrusts you into a perilous yet enchanting journey. From the shimmering Sunstone Deserts to the haunted Whisperwind Forests, every corner of Aethelgard holds untold stories, fearsome adversaries, and invaluable treasures. This project aims to deliver a compelling, continually expanding RPG experience directly within your browser.

GBHENQ3 signifies the third grand cycle of Aethelgard's history, a period of unprecedented magical flux and geopolitical shifts. Players will actively participate in shaping this era, making choices that resonate across the land and beyond.

### The Vision

Our vision for AuraQuest is to create not just a game, but a living, breathing world. We aim for:
*   **Deep Immersion:** Through rich lore, captivating narratives, and atmospheric design.
*   **Meaningful Choices:** Player decisions should have visible impacts on the world and storyline.
*   **Community-Driven Evolution:** Empowering players and contributors to shape the future of Aethelgard.
*   **Technical Excellence:** A robust, scalable, and secure platform that can grow with the game's ambitions.

### Why AuraQuest - GBHENQ3?

Beyond simply being an adventure game, AuraQuest - GBHENQ3 serves as a testament to what can be achieved with modern web technologies, particularly Ruby on Rails. It showcases:
*   Complex state management in a web environment.
*   Real-time interaction and updates using ActionCable.
*   Sophisticated data modeling for game mechanics (inventory, skills, quests, world states).
*   A blend of traditional web development with interactive game design principles.

It's a project for both players seeking an engaging fantasy experience and developers interested in the intricate design and implementation of a Rails-powered online game.

### Built With

AuraQuest - GBHENQ3 leverages a powerful stack to ensure a smooth, scalable, and delightful experience:

*   [![Ruby](https://img.shields.io/badge/Ruby-3.1.x-CC342D?style=for-the-badge&logo=ruby&logoColor=white)](https://www.ruby-lang.org/en/)
*   [![Rails](https://img.shields.io/badge/Rails-7.0.x-CC0000?style=for-the-badge&logo=ruby-on-rails&logoColor=white)](https://rubyonrails.org/)
*   [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14%2B-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
*   [![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
*   [![Yarn](https://img.shields.io/badge/Yarn-1.x-2C8EBB?style=for-the-badge&logo=yarn&logoColor=white)](https://yarnpkg.com/)
*   [![StimulusJS](https://img.shields.io/badge/StimulusJS-2.x-66329A?style=for-the-badge&logo=javascript&logoColor=white)](https://stimulus.hotwired.dev/) (for dynamic frontend interactions)
*   [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/) (for rapid UI development and responsive design)
*   [![Redis](https://img.shields.io/badge/Redis-6%2B-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/) (for caching and ActionCable subscriptions)
*   [![Sidekiq](https://img.shields.io/badge/Sidekiq-6%2B-CC0000?style=for-the-badge&logo=sidekiq&logoColor=white)](https://sidekiq.org/) (for background job processing)
*   [![RSpec](https://img.shields.io/badge/RSpec-3.x-690048?style=for-the-badge&logo=rspec&logoColor=white)](https://rspec.info/) (for robust testing)

---

## ✨ Key Features

AuraQuest - GBHENQ3 is packed with features designed to create a rich and interactive gaming experience.

### Gameplay & Lore

*   **Dynamic World Map:** Explore a beautifully rendered world, featuring distinct biomes like the Frostpeak Mountains, the Lumina Lowlands, and the Shadowfen Swamps. The map includes discoverable points of interest, hidden dungeons, and wandering creatures.
*   **Rich Character Customization:** Create your hero with deep customization options for appearance, starting attributes, and even a choice of starting "Aura affinity" influencing early abilities.
*   **Extensive Skill Trees:** Progress through intricate skill trees for combat, crafting, gathering, and diplomacy. Unlock powerful new abilities, passive bonuses, and crafting recipes.
*   **Strategic Turn-Based Combat:** Engage in challenging turn-based combat encounters against a variety of mythical beasts and nefarious foes. Utilize a diverse array of skills, spells, and items to outwit your enemies.
*   **Crafting & Resource Gathering:** Venture into the wilds to gather rare herbs, mine precious ores, and log ancient timbers. Use your collected resources and learned recipes to craft potent potions, formidable weapons, and sturdy armor.
*   **Inventory Management:** A robust inventory system allows you to manage your gear, quest items, and resources. Equip items to enhance your stats and prepare for your next adventure.
*   **Deep Quest System:** Embark on an epic main questline that unravels the mysteries of GBHENQ3. Additionally, undertake numerous side quests, daily challenges, and faction-specific missions to earn rewards and influence the world.
*   **Player-to-Player Interaction:**
    *   **Secure Trading:** Exchange items and resources with other players through a secure, in-game marketplace.
    *   **Guild System:** Form or join guilds to conquer challenges together, share resources, and establish your presence in Aethelgard.
    *   **Real-time Chat:** Communicate with fellow adventurers across different channels (global, guild, private) via ActionCable-powered chat.
*   **Lore Compendium:** An in-game encyclopedia detailing the history, creatures, factions, and legends of Aethelgard - GBHENQ3, constantly updated as you discover more.

### Technical Architecture

*   **Modular Rails Architecture:** Organized codebase leveraging Rails' conventions for models, views, controllers, and services, ensuring maintainability and scalability.
*   **Robust Database Design (PostgreSQL):** Carefully structured schemas to manage complex game states, player data, item properties, quest progress, and world elements efficiently.
*   **Real-time Updates with ActionCable:** Powers in-game chat, live notifications, and dynamic updates to the world state (e.g., monster spawns, resource node depletion).
*   **Efficient Frontend with StimulusJS:** Provides interactive UI elements and client-side logic without the overhead of a full SPA framework, integrating seamlessly with Rails views.
*   **Background Processing with Sidekiq:** Handles resource-intensive tasks asynchronously, such as complex crafting calculations, long-term quest progressions, and data synchronizations, ensuring a responsive user experience.
*   **Comprehensive Testing Suite (RSpec):** Extensive unit, integration, and feature tests ensure reliability, prevent regressions, and support continuous development.
*   **Secure Authentication & Authorization (Devise & Pundit):** Industry-standard gems provide secure user registration, login, and robust role-based access control for game features.
*   **Configuration Management (Dotenv-Rails):** Easy management of environment-specific variables, API keys, and database credentials for local development and deployment.
*   **Containerization Readiness:** Designed with Docker in mind for consistent development environments and scalable deployments. (Though Docker files are not directly included here, the setup supports it.)

---

## 🚀 Getting Started

To get a local copy of AuraQuest - GBHENQ3 up and running, follow these simple steps.

### Prerequisites

Ensure you have the following software installed on your development machine:

*   **Git:** For cloning the repository.
    *   [Download Git](https://git-scm.com/downloads)
*   **Ruby:** Version 3.1.x (check current version with `ruby -v`)
    *   We recommend using a Ruby version manager like `rbenv` or `RVM`.
*   **Bundler:** Ruby gem manager (`gem install bundler`)
*   **Ruby on Rails:** Version 7.0.x (`gem install rails`)
*   **PostgreSQL:** Version 14+ (check current version with `psql --version`)
    *   [Download PostgreSQL](https://www.postgresql.org/download/)
*   **Node.js:** Version 18+ (check current version with `node -v`)
    *   [Download Node.js](https://nodejs.org/en/download/)
*   **Yarn:** Version 1.x (check current version with `yarn -v`)
    *   `npm install --global yarn` (if you have npm)
*   **Redis:** Version 6+ (for ActionCable and caching)
    *   [Download Redis](https://redis.io/download/)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your_organization/auraquest-gbhenq3.git
    cd auraquest-gbhenq3
    ```

2.  **Install Ruby Gems:**
    ```bash
    bundle install
    ```

3.  **Install JavaScript dependencies:**
    ```bash
    yarn install
    ```

4.  **Set up the database:**
    AuraQuest uses PostgreSQL. You'll need to create your database, run migrations, and then seed it with initial game data. Make sure your PostgreSQL server is running.
    ```bash
    rails db:create
    rails db:migrate
    rails db:seed
    ```
    *The `db:seed` command will populate the database with initial game assets, monster data, quest lines, and world regions, allowing you to jump right into the adventure!*

5.  **Configure Environment Variables:**
    AuraQuest uses `dotenv-rails` to manage environment variables. Copy the example file and update it with your local settings.
    ```bash
    cp .env.example .env
    ```
    Edit the newly created `.env` file to customize settings such as `REDIS_URL`, `ACTION_MAILER_SENDER`, or any external API keys required (though for basic local development, defaults often suffice).

6.  **Start Redis Server:**
    Ensure your Redis server is running, as it's crucial for ActionCable and caching.
    ```bash
    # Depending on your OS and installation, this might be:
    redis-server
    # Or, if installed via Homebrew on macOS:
    brew services start redis
    ```

7.  **Start the Rails Server:**
    ```bash
    rails server
    ```

8.  **Start the Sidekiq Background Worker (in a separate terminal):**
    ```bash
    bundle exec sidekiq
    ```
    *Sidekiq is essential for processing background tasks like complex crafting, long-term quest timers, and email notifications.*

9.  **Access the Application:**
    Open your web browser and navigate to `http://localhost:3000`. You should be greeted by the AuraQuest - GBHENQ3 login/registration page!

### Running Tests

To ensure everything is working correctly and to verify any changes you make, run the test suite:

```bash
bundle exec rspec
```

---

## 🛠️ Contributing

We welcome and encourage contributions from the community to help make AuraQuest - GBHENQ3 even more epic! Whether it's reporting bugs, suggesting features, writing code, or improving documentation, your help is invaluable.

Please note that this project operates under a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

### How to Contribute

1.  **Fork the Project:** Start by forking the AuraQuest - GBHENQ3 repository to your GitHub account.
2.  **Clone Your Fork:** Clone your forked repository to your local machine.
    ```bash
    git clone https://github.com/YOUR_USERNAME/auraquest-gbhenq3.git
    cd auraquest-gbhenq3
    ```
3.  **Create a Feature Branch:** Always create a new branch for your feature or bug fix.
    ```bash
    git checkout -b feature/AmazingFeature # for new features
    git checkout -b bugfix/FixingBug      # for bug fixes
    ```
4.  **Make Your Changes:** Implement your feature or fix the bug.
    *   Ensure your code adheres to the existing style and conventions.
    *   Write **tests** for any new functionality or bug fixes.
    *   Run `bundle exec rubocop -A` to auto-correct Ruby style issues.
    *   Run `yarn lint:fix` (if applicable for JS linting) to auto-correct JavaScript style issues.
5.  **Commit Your Changes:** Write clear, descriptive commit messages. We prefer [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) style.
    ```bash
    git commit -m "feat: Add new skill tree for Elemental Magic"
    ```
    or
    ```bash
    git commit -m "fix: Resolve issue with inventory item duplication"
    ```
6.  **Run Tests:** Before pushing, ensure all tests pass, including your new ones.
    ```bash
    bundle exec rspec
    ```
7.  **Push to Your Branch:**
    ```bash
    git push origin feature/AmazingFeature
    ```
8.  **Open a Pull Request (PR):**
    *   Navigate to your forked repository on GitHub.
    *   Click the "Compare & pull request" button.
    *   Provide a detailed description of your changes, including why they were made and how to test them.
    *   Link to any relevant issues.

### Contribution Guidelines

*   **Code Style:** Adhere to Ruby's best practices and the project's `.rubocop.yml` settings. For JavaScript, follow the `.eslintrc.js` rules.
*   **Testing:** All new features or bug fixes *must* be accompanied by appropriate tests (RSpec for backend, potentially Capybara for integration). Pull requests without sufficient test coverage will not be merged.
*   **Documentation:** Update the README.md or relevant internal documentation for any significant changes or new features.
*   **Clear, Concise Commits:** Make sure your commit messages are informative.
*   **Single Responsibility:** PRs should ideally focus on a single feature or fix to simplify reviews.

### Reporting Bugs & Suggesting Features

We track all bugs and feature requests using GitHub Issues.
*   **To report a bug:** Please open a new issue, using the "Bug Report" template. Provide clear steps to reproduce, expected behavior, and actual behavior.
*   **To suggest a feature:** Open a new issue, using the "Feature Request" template. Describe the feature, its potential benefits, and any design ideas you have.

---

## 🛡️ License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 👋 Contact

Your Name/Team Name - [your_email@example.com](mailto:your_email@example.com)

Project Link: [https://github.com/your_organization/auraquest-gbhenq3](https://github.com/your_organization/auraquest-gbhenq3)

---

## 🙏 Acknowledgements

*   **Rails Core Team:** For creating and maintaining such an incredible framework.
*   **Open Source Community:** For the countless libraries, gems, and tools that make projects like AuraQuest possible.
*   **Placeholder.com:** For temporary image assets.
*   **Shields.io:** For beautiful README badges.
*   **And to you, Adventurer, for exploring Aethelgard - GBHENQ3!**