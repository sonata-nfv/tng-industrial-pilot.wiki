## Scope
This page captures all relevant information about the development of the FSM/SSM required for the industrial pilot. It in particular focuses on use case 2: "Putting NS2 in isolation when an intrusion is detected" which boils down to reconfiguring the MDC to point to another instance (the assumed quarantine instance) of NS1.

To realise this, we need to develop 1-2 reconfiguration FSM(s) and/or SSM(s). Their design and implementation will be documented below.

Responsible: Manuel (UPB)

## User Stories

* **[US1] Deployment of FSM/SSM as part of NS2 instance:** The FSM/SSM that controls the reconfiguration of the MDC will be part of the same service (NS2). A user wants to add this FSM/SSM to the service package and get it deployed along with NS2.

* **[US2] Manually trigger reconfiguration:** 

* **[US3] Policy-triggered reconfiguration based on alarm of IDS:**

* **[US4] Reconfigure the MDC CNF:** 

## Open Questions and Issues

- [ ] **Reachability of FSM/SSM from outside?**

## Prototype

Explain how to use the prototype and how to do testing etc. 