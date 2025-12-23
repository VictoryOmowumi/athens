1. Executive Summary
Project Athens is a strategic initiative to move Olympia from a fragmented, application-centric security model to a centralized, Identity-First architecture. By decoupling authorization logic from individual backoffices, Athens will eliminate redundant engineering, mitigate compliance risks, and provide a unified digital entry point for all employees.

2. The Current State: "Role Explosion" & Technical Debt
While Olympia utilizes Microsoft Active Directory (AD) and Google Workspace for basic authentication, our internal applications suffer from Authorization Silos.

2.1 Fragmented Role Management
Every internal application (e.g., Damaged Product Retrieval, Payments Backoffice) maintains its own internal "Roles" table (e.g., DPR-QA, FIN-REFUND). This creates:

Administrative Overhead: Granting or revoking access for an employee moving between departments requires manual updates across multiple disconnected databases.

Role Over-Provisioning: Lack of central visibility leads to "permission creep," where users retain legacy access rights, violating the Principle of Least Privilege.

2.2 Hardcoded Business Logic
Workflow constraints—such as "Finance can only refund after QA verification"—are currently hardcoded inside application backends.

Development Bottlenecks: Changing a business rule requires a code deployment rather than a simple policy update.

Inconsistency: Similar workflows across different apps (e.g., multi-step approvals) are implemented differently, leading to unpredictable audit logs.

2.3 User Friction & Discovery (The "URL Mess")
Employees must navigate a decentralized "URL Mess," memorizing specific links for every tool they use. Without a central portal, employees struggle to discover the tools available to them, leading to operational inefficiencies.

3. The Vision: Project Athens
Athens transforms the security boundary by introducing a Centralized Policy Decision Point (PDP).

3.1 Federated Identity Gateway
Athens leverages existing AD/Google credentials via OIDC/SAML, ensuring no new passwords are created or stored locally.

3.2 Action-Based Permissions (Decoupling)
Athens shifts the architecture from "App Roles" to "Universal Capabilities."

Applications define Actions (e.g., RECORD_RECEIPT, INITIATE_REFUND).

Athens maps these actions to Users/Departments globally.

Applications receive Claims-Rich JWTs containing exactly what the user can do, removing the need for local role tables.

3.3 The Olympia Marketplace
A unified portal that dynamically renders only the applications a user is authorized to access, providing a "One-Click" entry point for the entire organization.

4. Business Impact & Success Metrics
Velocity: Reduce Auth/Authorization implementation time for new apps by 80%.

Compliance: Instant, organization-wide "Kill Switch" for any user identity.

Cost: Reduce cloud spend by eliminating redundant RDS instances used solely for local user/role management.