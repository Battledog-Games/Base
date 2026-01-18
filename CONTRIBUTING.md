# Contributing to Battledog Games Base

Thank you for your interest in contributing to Battledog Games Base. This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

By participating in this project, you agree to abide by our Code of Conduct. Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before contributing.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When creating a bug report, include:

- Clear and descriptive title
- Detailed steps to reproduce the issue
- Expected behavior vs actual behavior
- Contract addresses and transaction hashes if applicable
- Solidity version and compiler settings
- Network information (testnet/mainnet)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, include:

- Clear and descriptive title
- Detailed description of the proposed functionality
- Explanation of why this enhancement would be useful
- Possible implementation approach

### Security Vulnerabilities

Do not open public issues for security vulnerabilities. Please refer to [SECURITY.md](SECURITY.md) for responsible disclosure procedures.

## Development Process

### Setting Up Development Environment

1. Fork the repository
2. Clone your fork locally
```bash
git clone https://github.com/your-username/Battledog-Games-Base.git
cd Battledog-Games-Base
```

3. Install dependencies
```bash
npm install
```

4. Create a branch for your changes
```bash
git checkout -b feature/your-feature-name
```

### Coding Standards

#### Solidity Style Guide

Follow the official Solidity style guide with these specific requirements:

1. **Naming Conventions**
   - Contracts: PascalCase
   - Functions: camelCase
   - Variables: camelCase
   - Constants: UPPER_CASE_WITH_UNDERSCORES
   - Events: PascalCase

2. **Code Organization**
   - State variables before functions
   - External functions before public
   - Public before internal
   - Internal before private
   - Group related functions together

3. **Documentation**
   - Use NatSpec comments for all public and external functions
   - Document complex logic with inline comments
   - Explain non-obvious design decisions

4. **Security Practices**
   - Use ReentrancyGuard for functions with external calls
   - Implement proper access control
   - Validate all inputs
   - Use SafeMath or Solidity 0.8+ overflow protection
   - Follow checks-effects-interactions pattern

#### Example Function Documentation

```solidity
/**
 * @notice Allows a player to engage in combat with another player
 * @dev Implements 24-hour cooldown and validates ownership
 * @param attackerId The token ID of the attacking NFT
 * @param defenderId The token ID of the defending NFT
 * @return success Whether the assault was successful
 */
function Assault(uint256 attackerId, uint256 defenderId) 
    public 
    payable 
    nonReentrant 
    returns (bool success) 
{
    // Implementation
}
```

### Testing Requirements

All contributions must include appropriate tests:

1. **Unit Tests**
   - Test individual functions in isolation
   - Cover edge cases and error conditions
   - Aim for >90% code coverage

2. **Integration Tests**
   - Test contract interactions
   - Verify state changes across contracts
   - Test complete user flows

3. **Gas Optimization Tests**
   - Benchmark gas usage for critical functions
   - Document gas costs in test output

### Pull Request Process

1. **Before Submitting**
   - Update documentation for any changed functionality
   - Add tests for new features
   - Ensure all tests pass
   - Run linter and fix any issues
   - Update CHANGELOG.md with your changes

2. **PR Description Should Include**
   - Summary of changes
   - Motivation and context
   - Related issue numbers
   - Type of change (bug fix, feature, breaking change)
   - Testing performed
   - Screenshots for UI changes (if applicable)

3. **PR Title Format**
   ```
   type: brief description
   ```
   Types: feat, fix, docs, style, refactor, test, chore

4. **Review Process**
   - At least one maintainer approval required
   - All CI checks must pass
   - No merge conflicts
   - Code follows style guidelines

### Commit Message Guidelines

Follow conventional commits specification:

```
type(scope): subject

body

footer
```

**Types:**
- feat: New feature
- fix: Bug fix
- docs: Documentation changes
- style: Code style changes (formatting)
- refactor: Code refactoring
- test: Adding or updating tests
- chore: Maintenance tasks

**Example:**
```
feat(battledogs): add cooldown reset mechanism

Implement function to allow players to reset their battle cooldown
by burning GAME tokens. This provides additional utility for the
token and gives players more flexibility.

Closes #123
```

## Development Workflow

### Branch Naming

- Feature branches: `feature/description`
- Bug fixes: `fix/description`
- Documentation: `docs/description`
- Refactoring: `refactor/description`

### Testing Locally

```bash
npx hardhat test
npx hardhat coverage
```

### Deployment Testing

Test on testnet before proposing mainnet changes:

```bash
npx hardhat run scripts/deploy.js --network baseGoerli
```

## Smart Contract Specific Guidelines

### Gas Optimization

- Minimize storage operations
- Use events for data that doesn't need on-chain storage
- Batch operations when possible
- Use appropriate data types (uint256 vs uint8)
- Cache storage variables in memory

### Upgradeability Considerations

- Document any state variable changes
- Maintain storage layout compatibility
- Consider migration paths for existing data

### Access Control

- Use OpenZeppelin's AccessControl or Ownable
- Implement role-based permissions where appropriate
- Document all privileged functions

### Error Handling

- Use descriptive error messages
- Prefer custom errors (Solidity 0.8.4+) for gas efficiency
- Validate inputs early in function execution

## Documentation

### Required Documentation

1. **Code Comments**
   - NatSpec for all public/external functions
   - Inline comments for complex logic
   - Explanation of mathematical formulas

2. **README Updates**
   - New features and functionality
   - Changed parameters or configurations
   - Updated deployment instructions

3. **Architecture Documentation**
   - Contract interaction diagrams
   - State transition diagrams
   - Sequence diagrams for complex flows

## Community

### Getting Help

- GitHub Discussions for questions
- GitHub Issues for bug reports and feature requests
- Telegram for real-time communication

### Recognition

Contributors will be recognized in:
- CONTRIBUTORS.md file
- Release notes
- Project documentation

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

## Questions?

Feel free to reach out to the maintainers:
- Telegram: @Oxsorcerer
- Telegram: @battousainakamoto
- Telegram: @darcViper

Thank you for contributing to Battledog Games Base!
