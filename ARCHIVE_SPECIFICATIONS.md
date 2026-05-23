🔑 KEY 2: OPERATIONAL INTERLOCK (Kinetic)
Designation: Operational Access Token.

Primary Role: Acts as the required cryptographic handshake for the compute and shop-floor node daemons (specifically pinned to POWERHOUSE or WORKBENCH depending on assigned shift).

Operational Logic: If removed during an active session, the node's local Sentinel daemon invokes an immediate SIGSTOP on autonomous systems and triggers a full network-level lockdown to prevent unauthorized execution.