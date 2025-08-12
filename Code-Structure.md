<html><body>
<!--StartFragment--><html><head></head><body><p><img src="https://github.com/Naflows/naflows-auth/blob/main/assets/NAFLOWS_LOGO.png" alt="Naflows Logo"></p>
<h1>NASS Contracts: Code Structure</h1>
<h2>About</h2>
<p>This page of the wiki is set up for you to understand the code behind the NASS contracts.</p>
<h2>Contract Structure</h2>
<p>The core structure of the contracts is designed to be as much efficient, useful, and secure as possible. It contains general indexing values for the database as well as nested detailed informations for processing:</p>

Value | Type | Object path | Description
-- | -- | -- | --
my_type | "ISSUER" \| "RECEIVER" | / | Gives the type of the contract, since there are two for each entity
id | string | / | The general ID of the contract (unique)
contracted | "API" \| "USER" | /signature | Gives details about the type of entity that is being contracted
contractor | "API" \| "NASS" | /signature | Identifies who is initiating the contract
contractor_id | string | /signature | The unique identifier of the contractor entity
associated_contract | string | /signature | Links to the paired contract (ISSUER ↔ RECEIVER)
api_key | string \| null | /signature | API authentication key, if applicable
route | string | /details | The specific API endpoint/route this contract authorizes
user | User \| null | /details | User object associated with the contract, if any
session | UserSession \| null | /details | Session object associated with the contract, if any
contract_type | CONTRACT_TYPE | /details | The specific type of action this contract authorizes
active | boolean | /status | Whether the contract is currently active and enforceable
force_action | boolean | /status | Forces execution without contracted entity choice (admin actions)
ending_reason | CONTRACT_ENDING_REASON \| null | /status | Why the contract was terminated, if applicable
issued_at | number | /time | Unix timestamp when the contract was created
completed_at | number \| null | /time | Unix timestamp when the contract was fulfilled
modified_at | number \| null | /time | Unix timestamp of last contract modification


<p><strong>Note:</strong> Not all data under the <code>CentralContracts</code> type needs to be kept by the APIs, but all fields are useful for the NASS central system.</p>
<h2>Enums Reference</h2>
<h3>CONTRACTED</h3>
<p>Defines what type of entity is being contracted:</p>
<pre><code class="language-typescript">export enum CONTRACTED {
  API = "API",        // The contract involves an API service
  USER = "USER"       // The contract involves a user
}
</code></pre>
<h3>CONTRACTOR</h3>
<p>Defines who is initiating the contract:</p>
<pre><code class="language-typescript">export enum CONTRACTOR {
  API = "API",        // An API service is requesting the contract
  NASS = "NASS"       // The NASS system is issuing the contract
}
</code></pre>
<h3>CONTRACT_TYPE</h3>
<p>Defines the specific type of action the contract authorizes:</p>
<pre><code class="language-typescript">export enum CONTRACT_TYPE {
  TOKEN_RENEWAL = "TOKEN_RENEWAL",                    // API token refresh operations
  USER_AUTHENTIFICATION = "USER_AUTHENTIFICATION",   // User login/auth verification
  DATA_MANIPULATION = "DATA_MANIPULATION",           // User data read/write operations
  USER_MANAGEMENT = "USER_MANAGEMENT",               // User account administration
  SERVICE_MANAGEMENT = "SERVICE_MANAGEMENT",         // API service configuration
  BLACKLIST_MANAGEMENT = "BLACKLIST_MANAGEMENT",     // Security blacklist operations
  REQUESTS_MANAGEMENT = "REQUESTS_MANAGEMENT",       // Request logging and monitoring
  SERVICE_CONNECTION = "SERVICE_CONNECTION"          // Initial API service registration
}
</code></pre>
<h3>CONTRACT_ENDING_REASON</h3>
<p>Defines why a contract was terminated:</p>
<pre><code class="language-typescript">export enum CONTRACT_ENDING_REASON {
  COMPLETED = "COMPLETED",    // Contract fulfilled successfully
  CANCELED = "CANCELED",      // Contract canceled by contractor
  EXPIRED = "EXPIRED",        // Contract exceeded time limits
  FORCED = "FORCED"           // Contract terminated by system admin
}
</code></pre>
<h2>Contract Lifecycle</h2>
<h3>1. Contract Creation</h3>
<ul>
<li>Every action requiring authorization generates a contract pair (ISSUER + RECEIVER)</li>
<li>Each contract gets a unique <code>id</code> and links to its pair via <code>associated_contract</code></li>
<li>Contracts are immediately stored in the NASS database with <code>active: true</code></li>
</ul>
<h3>2. Contract Validation</h3>
<ul>
<li>APIs must validate contracts before executing any authorized actions</li>
<li>Validation checks include:
<ul>
<li>Contract is <code>active: true</code></li>
<li>Current timestamp is within acceptable bounds of <code>issued_at</code></li>
<li><code>contractor_id</code> matches the requesting entity</li>
<li><code>api_key</code> is valid (if applicable)</li>
</ul>
</li>
</ul>
<h3>3. Contract Completion</h3>
<ul>
<li>When the authorized action is completed, the contract status is updated</li>
<li><code>completed_at</code> timestamp is recorded</li>
<li><code>ending_reason</code> is set to <code>COMPLETED</code></li>
<li><code>active</code> is set to <code>false</code></li>
</ul>
<h3>4. Contract Termination</h3>
<p>Contracts can be terminated early for several reasons:</p>
<ul>
<li><strong>CANCELED</strong>: Contractor decides not to proceed</li>
<li><strong>EXPIRED</strong>: Contract took too long to fulfill</li>
<li><strong>FORCED</strong>: System administrator intervention</li>
</ul>
<h2>Security Considerations</h2>
<h3>Contract Integrity</h3>
<ul>
<li>Each contract contains cryptographic signatures to prevent tampering</li>
<li>The <code>associated_contract</code> field ensures both parties have matching contract terms</li>
<li>All contract modifications are logged with timestamps</li>
</ul>
<h3>Force Actions</h3>
<p>When <code>force_action: true</code>, the contracted entity must execute the action:</p>
<ul>
<li>Used for critical security operations (token revocation, account suspension)</li>
<li>Cannot be refused or canceled by the contracted entity</li>
<li>Typically initiated by system administrators or security protocols</li>
</ul>
<h3>API Key Rotation</h3>
<ul>
<li>The <code>api_key</code> field supports the constantly renewed API key system</li>
<li>Contracts may reference old keys during transition periods</li>
<li>Key validation occurs at both contract creation and execution time</li>
</ul>
<h2>Database Indexing Strategy</h2>
<p>For optimal performance, the following database indexes are recommended:</p>
<p><strong>Primary indexes:</strong></p>
<ul>
<li><code>id</code> (unique, primary key)</li>
<li><code>signature.contractor_id</code> + <code>status.active</code> (contractor queries)</li>
<li><code>signature.associated_contract</code> (contract pair lookups)</li>
</ul>
</body>
</html>