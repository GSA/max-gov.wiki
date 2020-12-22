TTS is an open by default, cloud-first, modern software development organization. Applications are deployed with continuous improvements and automated static code, dependency, and accessibility testing, along with use of TTS meta-tools for web analytics, design, and discoverability. This section begins with specific guidelines for engineering and shipping product. It then moves to a brief section of supporting resources.

# Application development guidelines

All applications built by MAX.gov and more generally in TTS adhere to these guidelines.
- Programming languages - the three most common application languages are JavaScript, Python, and Ruby.
- Version control - source code version control is completed with git and GitHub. Git assists with versioning and using standard commands while GitHub provides the environment to host code in the open. GitHub also allows for continuous integration with automated static (e.g., CodeClimate), dependency (e.g., Snyk, Dependabot), and accessibility (e.g., pa11yCI) testing.
- Cloud hosting - applications utilize cloud-based hosting through Cloud.gov and Federalist. Where the TTS tools may not be a good fit, govCloud and commercial cloud solutions (e.g., AWS, Azure) are used.
- Open source databases - applications take advantage of open source databases (e.g., PostgreSQL, MySQL).
- Required meta tools - applications use Digital Analytics Program, USWDS, and Search.gov where possible and in accordance with the IDEA Act.
- 508 compliance - government applications are required by law to be accessible by citizens and apps should use automated accessibility (a11y) tools ideally built in to the deployment process (e.g., pa11yCI).
- Application security - internal GSA applications are required to meet regularly-timed GSA security requirements including obtaining Authorities to Operate (ATO) and Systems Security Planning (SSP). Applications being used across government will need FedRamp approval.
- Application documentation - code repositories consist of a README, CONTRIBUTING, CODE_OF_CONDUCT, and LICENSE files. When necessary, they include installation instructions for the open source community to run local installs to try the program and offer enhancements to the code.
- Digital service delivery - applications are developed with consideration for Agile, Product Management, User Experience, etc. (Note: See [18F Guides](https://18f.gsa.gov/guides/) and the [US Digital Service Playbook](https://playbook.cio.gov/) for an in-depth review of digital service delivery.)

# Supporting resources
The following are supporting resources summarized by TTS development guidelines. Each resource includes details to various facets of engineering, software development, and shipping product.
- [TTS Handbook](https://handbook.tts.gsa.gov/) - a more general guide pertaining to employment operations and permissible tools to use. 
- [TTS Engineering Practices Guide](https://engineering.18f.gov/) - part of the 18F guides and provides a high-level overview of engineering practices within 18F and TTS more broadly. Parts discuss the organization's position on being open by default, cloud first, etc.
- [TTS Before You Ship](https://before-you-ship.18f.gov/) - provides specific processes and facets of development for shipping product. This guides a more in-depth look into application development with coding languages, CI practices, and automated testing.