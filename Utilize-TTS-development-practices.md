TTS is an open by default, cloud-first, modern software development organization. Furthermore, applications are deployed with continuous improvements and automated static code, dependency, and accessibility testing, along with use of TTS meta-tools for web analytics, design, and transparency. This section begins with specific guidelines for engineering and shipping product. It then moves to a brief section of supporting materials.

# Application engineering guidelines

All applications built for MAX.gov and more generally in TTS should adhere to these guidelines.
- Programming languages - the three most common languages in TTS are JavaScript, Python, and Ruby. Secondary languages include Java and Go.
- Version control - source code version control is completed with git and GitHub. Git assists with using standard commands while GitHub provides the environment to host versioned code in the open. GitHub also allows for continuous integration with automated static, dependency, and accessibility testing.
- Cloud hosting - all applications utilize cloud-based hosting through Cloud.gov and Federalist. Where the TTS tools may not be a good fit, govCloud and commercial cloud solutions (e.g., AWS, Azure) are used.
- Open source databases - when using cloud hosting, applications use open source databases (e.g., PostgreSQL, MySQL).
- Required meta tools - applications use Digital Analytics Program, USWDS, and Search.gov where possible and in accordance with the IDEA Act.
- 508 compliance - all government applications are required by law to be accessible by citizens and apps should use automated accessibility (a11y) tools ideally built in to the deployment process (e.g., pa11yCI).
- Application security - all internal GSA applications are required to meet regularly-timed GSA security requirements including obtaining Authorities to Operate (ATO) and Systems Security Planning (SSP). Applications being used across government will most likely need FedRamp approval.
- Digital service delivery - applications should be developed with consideration for Agile, Product Management, User Experience, etc. (Note: See [18F Guides](https://18f.gsa.gov/guides/) and the [US Digital Service Playbook](https://playbook.cio.gov/) for an in-depth review of digital service delivery.)

# Supporting resources
The following are TTS engineering guidelines supporting resources. Each resource includes many details to various facets of engineering, software development, and shipping product.
- [TTS Handbook](https://handbook.tts.gsa.gov/)
- [TTS Engineering Practices Guide](https://engineering.18f.gov/)
- [TTS Before You Ship](https://before-you-ship.18f.gov/)