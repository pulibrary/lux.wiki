The PUL Design System is a set of organized tools, patterns, and practices that work as the foundation for PUL web and application development. It aims to increase consistency, improve accessibility, reduce design debt, and accelerate the design and development process. 

# Problem Statement
The lack of a consistent approach to common presentation needs at PUL not only wastes valuable developer time, but it creates both technical and design debt that is hard to crawl out of. PUL Theme was developed a few years ago, which brought consistency to projects, but installation is not straightforward without more documentation, and it did not provide many interactive components. The Design System aims to improve the developer experience, by adding continuous integration, a full test suite, living documentation, and easy installation.

# Goals
We will know we have succeeded if:
* We communicate consistent design and component implementations across all of our sites.
* It's harder to *NOT* use the Design System than it is to use it.
* Documentation always represents the latest code. (Living Documentation)
* Ability to incrementally add components to Rails and Drupal views.
* 

# Milestones

# Team Roster and Stakeholders

# Roles/Users
Engineers/Developers, Designers, UX and Web Groups, Everyone else

# Team Communication

# Artifacts
* [Interface Inventory](http://bradfrost.com/blog/post/interface-inventory/)
* Online style guide, distributed via npm/github
* Rails proof-of-concept app.

# Challenges

## Design Authority
The Design System should be informed by high level choices by the PUL Communications Office, such as the font and color. However, for expedience and domain expertise, the detail-level decisions should fall under the purview of the UX Design Team.

## Integration with current Dev Process
We should make sure that we produce wireframes and review them against the design system at the beginning of every project, to make sure we have all the components we need.

## Bootstrap
One complication is that many projects use Bootstrap, a pattern and component library that is used heavily in the open source projects we work on. Bootstrap is popular for a reason. It's easy to include in projects, such as via a Ruby Gem, Drupal Module, or CDN. It allows developers to quickly present information in consistent and often accessible ways. We do not want to lose these features. However, there are several problems that Bootstrap presents that we aim to solve. 

### Painful Upgrades
One problem is that Bootstrap is hard to upgrade. Since most developers copy and paste the Bootstrap markup, they are only getting a snapshot of the design system in time. The developer does not get the benefit of any future improvements to the Design System without some painful upgrades. 

### Monolithic
Another problem is that Bootstrap is monolithic. It can create conflicts with any local design because it touches the design elements at a very low level. It also conflicts fundamentally with front-end frameworks that use a virtual DOM due to a strict dependency on jQuery.

### Lack of Guidance
Bootstrap is a pattern library, but does not have much to offer as a style guide, resulting in components that are not always used appropriately. 

### Hard to Customize
Finally, it's not trivial to customize one's look when Bootstrap is involved, and forget trying to upgrade.
