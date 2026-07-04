# Feature Porting Skills

This repository contains reusable LLM-agent skills for porting a feature from one platform to another through a platform-independent specification.

- `feature-port-collect/` - collects the full source-platform change package from local Git history
- `feature-port-describe/` - turns collected changes into a platform-independent feature specification
- `feature-port-finalize/` - verifies and completes the specification against the current source code
- `feature-port/` - maps the final specification to a target platform and guides planning, implementation, and verification
