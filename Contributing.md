# Contributor Guide

Thank you for considering contributing to Norgolith, as the only maintainer of the project I appreciate it very much! This guide will walk you through the development setup, coding standards, and contribution workflow.

## Development Setup
### Nix Development Environment

Norgolith provides a Nix flake for a reproducible development environment. This is the recommended setup.

#### Step 1: Install Nix
If you don't have Nix installed, follow the [official installation guide](https://nixos.org/download.html).

#### Step 2: Enable Flakes
Ensure [flakes](https://nixos.wiki/wiki/Flakes) are enabled in your Nix configuration:
```sh
mkdir -p ~/.config/nix
echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf
```

#### Step 3: Enter the Development Shell
```sh
nix develop
```

This will provide an interactive shell with all dependencies pre-installed.

#### Step 4: Build and Test
```sh
cargo build
cargo nextest run
```

> [!IMPORTANT]
> 
> If you are testing changes that require an existing Norgolith site, you could create a new site called `my-site` in Norgolith's project root directory, `my-site` is gitignored so there won't be any risk of `git add`ing it per accident.

#### Optional: Nix-Direnv Integration
For automatic development environment activation, use [nix-direnv](https://github.com/nix-community/nix-direnv).

### Manual Setup
If you prefer not to use Nix, you can set up the environment manually:

#### Step 1: Install Rust
Install Rust using [rustup](https://rustup.rs/):
```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

#### Step 2: Install Dependencies
Ensure you have the following installed:
- `cargo`: Rust's package manager (comes with `rustup`).
- [`rust-analyzer`](https://rust-analyzer.github.io/): Rust Language Server (optional but recommended, `rustup component add rust-analyzer`).
- [`cargo-nextest`](https://nexte.st/): Next-generation test runner for Rust projects (optional but recommended).

#### Step 3: Clone the Repository
```sh
git clone https://github.com/NTBBloodbath/norgolith.git \
    && cd norgolith
```

#### Step 4: Build and Test
```sh
cargo build
# 'cargo nextest run --test-threads=1' if you've installed cargo-nextest
cargo test -- --test-threads=1
```

## Coding Standards
### Rust Code Style
- Follow the [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/).
- Use `rustfmt` to format your code before pushing your changes:
```sh
cargo fmt
```
- Use `clippy` for linting:
```sh
cargo clippy
```

### Documentation
- Document public APIs using [Rustdoc](https://doc.rust-lang.org/rustdoc/what-is-rustdoc.html).
- Include examples in your documentation where applicable.

## Git Workflow
### 1. Feature Branch Workflow
Follow the [Feature Branch Workflow].
```sh
git checkout -b feat/your-feature-name
```

### 2. Commit Your Changes
Follow the [Conventional Commits] guidelines.

### 3. Push Your Branch
```sh
git push origin feat/your-feature-name
```

### 4. Create a Pull Request
Open a PR against the `master` branch.

---

### Conventional Commits
Norgolith follows the [Conventional Commits] specification. This ensures a consistent commit history and enables automated changelog generation.

#### Commit Message Format
```
<type>[optional scope]: <description>

[optional body]

[optional footer]
```

##### Common Types
- `feat`: A new feature.
- `fix`: A bug fix.
- `hotfix`: A critical bug fix.
- `docs`: Documentation changes.
- `style`: Code style changes (formatting, linting).
- `perf`: Performance changes.
- `ref`: Code refactoring.
- `test`: Adding or updating tests.
- `chore`: Maintenance tasks.

##### Example Commit Messages
```
feat(templates): add support for dark mode

fix(converter): handle edge case in norg syntax

docs: update contributing guide
```

## Testing Guidelines
### Running Tests
Avoid running tests with parallelism, this can cause issues with some of them. Running the tests using one thread will take _a little_ longer, but the tests won't interfere with each other if they share state.
```
cargo test -- --test-threads=1
```

> [!NOTE]
> 
> Try to use `cargo nextest` whenever possible for getting a better output.

### Writing tests
- Use Tokio's [test framework](https://tokio.rs/tokio/topics/testing).
- Include unit tests for individual functions.

### Test Coverage
- Aim for high test coverage
- Use [tarpaulin](https://github.com/xd009642/tarpaulin) to check coverage:
```sh
cargo tarpaulin --ignore-tests
```

## Pull Request Process
### 1. Fork the Repository
For the Norgolith repository to your GitHub account.

### 2. Create a Feature Branch
Follow the [Feature Branch Workflow].

### 3. Submit a Pull Request
- Ensure your PR includes a clear title and description of the changes.
- Reference any related issues.
- Ensure your commits follow the [Conventional Commits] conventions.
- Squash any non-relevant commit message (e.g. fixes to your own Pull Request code) to keep the commit history as clean as possible.

### 4. Code Review
- Address any feedback from reviewers (please try to use [Conventional Comments](conventionalcomments.org) whenever possible).
- Update your PR as needed.

### 5. Merge
Once approved, your PR will be merged into `master`.

## Community Standards
### Code of Conduct
Norgolith follows the [Rust Code of Conduct](https://www.rust-lang.org/policies/code-of-conduct). Please adhere to it in all interactions.

### Communication
- Join the [Neorg community on Discord](https://discord.gg/T6EgTAX7ht) for discussions in the `#norgolith` channel.
- Use GitHub Issues for bug reports and feature requests. Please use the issues templates whenever possible.

> [!NOTE]
> 
> Feel free to bug me on the Discord community `@ntbbloodbath` if you have any question, need guidance or prefer a real-time communication while debugging/implementing something in the codebase. I'll be glad to give you a hand!

## Do you want to start contributing?
Check out the [issue tracker](https://github.com/NTBBloodbath/norgolith/issues) for open tasks. I try to assign priorities, scopes and milestones to the issues so that they are easier to identify.

Any contribution is welcome, and thanks again for your interest in helping with the project! 💜


[Feature Branch Workflow]: https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow
[Conventional Commits]: https://www.conventionalcommits.org/en/v1.0.0/