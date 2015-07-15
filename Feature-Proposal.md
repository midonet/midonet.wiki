If you're interested in adding significant functionality to MidoNet, you'll have to submit a blueprint, which is a design proposal. What's "significant"? A simple criterion might be:  _anything that would be cumbersome to re-design and re-code if you skipped directly to the Code Approval Process and got a committer's veto based on design concerns_.

## Proposal Steps

 1. Consider discussing your idea on the developer mail list. You may learn about existing or past proposals with similar intentions, and you may get early input that may help write a blueprint. _Optional_ _:_ you may also want to invite the mailing list to collaborate on your blueprint in a Google Document - this can shape up your blueprint early, this reducing the time it spends in Gerrit.
 1. Officially propose a design by submitting a blueprint in Gerrit.
  * The blueprint should be submitted for a specific release. This is indicated by the directory in which you add it. For example, if you intend to implement this for v2.0, submit the blueprint to midonet/specs/v2.0/
  * Your blueprint's file-name should be descriptive. For example: midonet/specs/v2.0/jgroups-based-cluster
 1. Blueprint review in Gerrit:
  * MidoNet contributors review your blueprint and vote as usual in Gerrit.
  * Only core contributors can give +2
  * Only the "Blueprints PTL" can merge your blueprint to master. The PTL takes into account votes from other contributors.  Pino de Candia is the current Blueprints PTL.
 1. On the code-freeze (branch-date) for a release, the PTL reviews the blueprints targeted for that spec and moves any that are incomplete to limbo: midonet/specs/limbo. Completed (and mostly completed) blueprints are left in the release's spec directory. It's good practice for the blueprint's lead to update the old blueprint to reflect the completed work.
 1. If your blueprint is moved to limbo, you need to submit a Gerrit review to target it to a future release. This gives the community a chance to bring the blueprint up-to-date.
 1. Blueprints that are in limbo for too long will be permanently deleted.

## Blueprint Format

A blueprint should contain the following information:


### Summary
Short (1 paragraph?) description of the functionality

### Justification for the change
* Use-case(s) and requirements for feature.
* The problem you're solving for non-feature changes.

### End User impact
* API changes (Neutron Vendor Extensions or modifications - show specific API models)
* Configuration changes
* Debug/trouble-shooting tool changes - show specific new or modified commands.
* Changes in traffic handling

### Implementation Design
Sketch the architecture and/or component changes this implies.

### Alternatives
For both feature design and implementation

### Testing
What functional tests (MDTS or Tempest) are needed to validate correctness?

### Security, Scale and Performance impact
Detailed explanation of security, scalability and/or performance impact

### Documentation impact
Where and how should this feature or implementation be documented?

### Dependencies
Other blueprints/work this enables or depends on

### Work Plan
  * Primary assignee (who will do the work)
  * Other contributors
  * Work items: high-level list of tasks. Progress will be measured in terms of this list.

### References
If any
