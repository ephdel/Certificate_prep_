#MIT #Class_notes #IAM #cyber_security #access_control 

# Layers and Practices

Going from east to west 

West - 
East - Going from public


Zones of Trust
	Trusted: Private Intranet
	Semi-trusted: DMZ
	Untrusted: Public Internet

Boundary control service
	IAM 
	Firewalls
	Intrusion prevention
	Intrusion detection

Architectural layers and practices for IAM control

controls can be placed at different layers depending on the risk being mitigated

	Client
	Network
	System
	Application
	Database
	
	Session management spans all above layers

Session management allows a session to be persistent for a given period of time, adds convenience for users, but may also introduce new security concerns

On-demand logout is a valuable session management tool

Start: Identification and authentication
- Session secret binds the two ends of the session allowing for secure connections while persistent
- Good session management means protecting session secrets
- Best practice includes limiting the amount of time a session secret is valid for, which minimizes unauthorized use of the session


End point: Session termination event



Session management standards should describe such things as:

- Approved mechanisms for session management
	cookies
	tokens
	tickets
	OS session controls

- Ways to securely store and expire a session secret
	Avoid exposing a session's secret in common and plain-text ways (ex: URL/ Audit log)
	
	This can be done in positive or negative language like "N: Shall not be part of URL" or "P: Shall use X mechanism to generate session secret"

- How to determine the authenticity of a session secret
	ex: compare digital signatures

- How to end the session when it is no longer needed
	Ex: Offer a logout button on every page, sign out of everywhere in account management

- Provide approved values for security parameters
	ex: Lock screen after x minutes of idle time
	ex: Maximum session time
	ex: 

# Client IAM

Typical client IAM specifications would

disable local admin access
