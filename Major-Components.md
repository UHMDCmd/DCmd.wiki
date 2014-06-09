# Functional Elements
## Contract Services
##* Report costs for physical resources.
##* Cost Estimates.
## Database Administrators
##* Determine which physical server resources (cpu, ram, disk) support which applications.
##* Determine who to contact for coordinating planned database outages (see 6f).
##* Look up primary, secondary, tertiary DBA assigned to an application (see 6e).
##* (future) Gather application growth metrics (disk usage, table row counts, user counts, etc.).
##* (future) Report disk resource availability and allocations as needed for capacity planning.
##* (future) Report SW versions (MySQL, Oracle, SQL Server) and EOSL dates.
##* Track dependencies
##** Direct links from one database/application to another.
##** (future) Processes, for example data feeds, which rely on a database being available.
## Fiscal Administrators
* (future) Cross-reference contracts with physical resources.
* (future) Track annual contract maintenance renewals and cross reference with physical resources.
* (future) Track contract details required for technical staff to acquire vendor support.
## Operations Staff
* Determine which physical resources support which applications and who to contact for coordination or notification (streamline elogging).
* Report location and rack utilization for physical resources.
* Provide information to be used for migrating assets to the new IT Building's UH Data Center.
* (future) Report power consumption per rack.
* (future) Report who has access to a specific rack, especially for the colo.
## ITS Project Leads
* (future) Report high level resource utilization for capacity planning and budgeting.
* (future) Report EOSL schedules for physical resources for equipment replacement planning and budgeting.
* (future) Track and report equipment maintenance schedules for ensuring business continuity and budgeting.
* Provide tools that help facilitate staff turnover.  When someone leaves a supervisor should be able to list every support role and each object supported and be able to reassign to another person.
* Applications broken into Services that they provide.  If an application is down it is possible to elog the functions that are currently unavailable.
## System Administrators
* Determine the impact of a planned server outage on applications and services and who to contact for coordination or notification.  (i.e., be able to determine what applications are tied to a host, and who to contact in regards to the application.)
* (future) Track and report utilization of physical resources as collections of virtual resources.
** Requires integration with the VMware API; currently this task is queued for v1.3.
* (future) Ability to determine the vendor support contact information for the hardware or software (e.g., able to enter in a serial number of a piece of hardware, and be provided with the maintenance support information like phone numbers, or website, hours of coverage, etc).
* (future) DCmd should standardize the Service Notes used in Icinga which must currently be replicated across each service and ends up stale due to staff turnover and team changes.
** Info include: contact times, Service Information, Service Impacts, Contact List info (Name, Email, Phone, Mobile, Hours, Comments).
* Ability to determine the primary SA for a host.
* Ability to determine the primary contact for an application.
* Ability to determine whether a host is a virtual server, or if it sits directly on top of hardware:
** (future) For Solaris, be able to determine if it is a non-global zone (and what global zone it resides on), or if it is a global zone (and what hardware it resides on).
** For Windows and RHEL, be able to distinguish whether the host is a VM or is directly on hardware.