<h2>Update Invitation Manager to V1.2.2 - Fixing issues with Task Success Survey Referrer value being cut-off</h2>
<h3>Step 1: Downloading the installation files</h3>
<p>Click this link to download the GC Invitation Manager tool: 
	<a href="https://github.com/ServiceCanada/invitation-manager/releases/download/v1.2.2/invitation-manager.zip" download>Download the Invitation Manager Zip file</a>
</p>
<p>Click to open the .zip file or use any tool to un-zip the file and save contents to your local drive.</p>
<p>Within the ZIP file you will find the following:</p>
<ul>
	<li>
		“invitation-manager” folder:
		<ul>
			<li>InvitationManager.js</li>
			<li>Overlay.js</li>
			<li>Overlay.css</li>
			<li>config.json</li>
			<li>im.json</li>
		</ul>
	</li>
</ul>
<h3>Step 2: Upload the required files to your server</h3>
<p>The following are the <span class="strong underline">ONLY</span> files that will need to be updated - copy and replace them into the location of the older files:</p>
<ol type="a">
	<li>InvitationManager.js</li>
	<li>Overlay.css</li>
	<li>config.json</li>
</ol>
<h3>Step 3: Configure your settings - Update parameters</h3>
<ol>
	<li><span class="strong underline">dbURL</span>
		<ul>
			<li><p>Open the “config.json” file in the “invitation-manager” folder or in your alternative saved folder and locate the “dbURL” parameter. This parameter value should indicate the location of the im.json file.</p>
				<p>Update this to match the value you had in the previous config.json file. If the location of the im.json has changed, then update the value to reflect the new location.</p>
				<ul>
					<li>Example: “/invitation-manager/im.json”.</li>
				</ul> 
			</li>
		</ul>
	</li>
	<li><span class="strong underline">Adobe</span>
		<ul>
			<li><p>If <span class="strong underline">Analytics is already implemented on your site</span>, you can enable tracking of the invitation manager pop-ups in the “config.json” file.</p>
				 <p>Adobe Analytics tracking for the invitation manager is currently available on all Non-Canada.ca code versions.</p><p>If Adobe Analytics is not implemented on your site, you will not be able to benefit from this feature.</p>
			</li>
			<li>Open the “config.json” file in the “invitation-manager” folder or your alternative saved folder, and locate the “Adobe” parameter.
				<p>The value should equal “yes” or “no”.</p> 
				<ul>
					<li>Input <span class="strong underline"><code>“Adobe” : “no”</code></span>, if your department site does not have Adobe Analytics tracking implemented or prefer not to enable Adobe Analytics tracking. 
					</li>
					<li>Input <span class="strong underline"><code>“Adobe” : “yes”</code></span>, if your department site has Adobe Analytics tracking implemented and you would like to enable Adobe Analytics tracking.   
					</li>
				</ul>
			</li>
		</ul>
	</li>
</ol>
<hr>
<details>
	<summary>Update from V1.2.0 to V1.2.1</summary>
	<h3>Step 1: Downloading the installation files</h3>
	<p>Click this link to download the GC Invitation Manager tool: <a href="https://github.com/ServiceCanada/invitation-manager/releases/download/v1.2.1/invitation-manager.zip" download>Download the Invitation Manager Zip file</a>
	</p>
	<p>Click to open the .zip file or use any tool to un-zip the file and save contents to your local drive.</p>
	<p>Within the ZIP file you will find the following:</p>
	<ul>
		<li>
			“invitation-manager” folder:
			<ul>
				<li>InvitationManager.js</li>
				<li>Overlay.js</li>
				<li>Overlay.css</li>
				<li>config.json</li>
				<li>im.json</li>
			</ul>
		</li>
	</ul>
	<h3>Step 2: Upload the required files to your server</h3>
	<p>The following are the <span class="strong underline">ONLY</span> files that will need to be updated - copy and replace them into the location of the older files:
	</p>
	<ol type="a">
		<li>InvitationManager.js</li>
		<li>Overlay.css</li>
	</ol>
</details>
<details>
	<summary>Update from V1.1.1 to V1.2.0</summary>
	<h3>Step 1: Downloading the installation files</h3>
	<p>Click this link to download the GC Invitation Manager tool: <a href="https://github.com/ServiceCanada/invitation-manager/releases/download/v1.2.0/invitation-manager.zip" download>Download the Invitation Manager Zip file</a>
	</p>
	<p>Click to open the .zip file or use any tool to un-zip the file and save contents to your local drive.</p>
	<p>Within the ZIP file you will find the following:</p>
	<ul>
		<li>
			“invitation-manager” folder:
			<ul>
				<li>InvitationManager.js</li>
				<li>Overlay.js</li>
				<li>Overlay.css</li>
				<li>config.json</li>
				<li>im.json</li>
			</ul>
		</li>
	</ul>
	<h3>Step 2: Upload the required files to your server</h3>
	<p>The following are the <span class="strong underline">ONLY</span> files that will need to be updated - copy and replace them into the location of the older files:
	</p>
	<ol type="a">
		<li>InvitationManager.js</li>
		<li>Overlay.css</li>
	</ol>
</details>
<details>
	<summary>Update from V1.1.0 to V1.1.1</summary>
	<h3>Step 1: Downloading the installation files</h3>
	<p>Click this link to download the GC Invitation Manager tool: <a href="https://github.com/ServiceCanada/invitation-manager/releases/download/v1.1.1/invitation-manager.zip" download>Download the Invitation Manager Zip file</a>
	</p>
	<p>Click to open the .zip file or use any tool to un-zip the file and save contents to your local drive.</p>
	<p>Within the ZIP file you will find the following:</p>
	<ul>
		<li>
			“invitation-manager” folder:
			<ul>
				<li>InvitationManager.js</li>
				<li>Overlay.js</li>
				<li>Overlay.css</li>
				<li>config.json</li>
				<li>im.json</li>
			</ul>
		</li>
	</ul>
	<h3>Step 2: Upload the required files to your server</h3>
	<p>The following are the <span class="strong underline">ONLY</span> files that will need to be updated - copy and replace them into the location of the older files:
	</p>
	<ol type="a">
		<li>InvitationManager.js</li>
		<li>Overlay.css</li>
	</ol>
</details>
<details>
	<summary>Update from V1.0.0 to V1.1.0</summary>
	<h3>Step 1: Downloading the installation files</h3>
	<p>Click this link to download the GC Invitation Manager tool: <a href="https://github.com/ServiceCanada/invitation-manager/releases/download/v1.1.0/invitation-manager.zip" download>Download the Invitation Manager Zip file</a>
	</p>
	<p>Click to open the .zip file or use any tool to un-zip the file and save contents to your local drive.</p>
	<p>Within the ZIP file you will find the following:</p>
	<ul>
		<li>
			“invitation-manager” folder:
			<ul>
				<li>InvitationManager.js</li>
				<li>Overlay.js</li>
				<li>Overlay.css</li>
				<li>config.json</li>
				<li>im.json</li>
			</ul>
		</li>
	</ul>
	<h3>Step 2: Upload the required files to your server</h3>
	<p>The following are the <span class="strong underline">ONLY</span> files that will need to be updated - copy and replace them into the location of the older files:
	</p>
	<ol type="a">
		<li>InvitationManager.js</li>
		<li>Overlay.css</li>
		<li>config.json</li>
	</ol>
	<h3>Step 3: Configure your settings - Update parameters</h3>	
	<ol>
		<li>
			<span class="strong underline">dbURL</span>
			<ul>
				<li><p>Open the “config.json” file in the “invitation-manager” folder or in your alternative saved folder and locate the “dbURL” parameter.</p> 
					<p>This parameter value should indicate the location of the im.json file. Update this to match the value you had in the previous config.json file.</p>
					<p>If the location of the im.json has changed, then update the value to reflect the new location.</p>
					<ul>
						<li>Example: “/invitation-manager/im.json”.</li>
					</ul>
				</li>
			</ul>
		</li>
		<li>
			<span class="strong underline">Adobe</span>
			<ul>
				<li><p>If <span class="strong underline">Adobe Analytics is already implemented on your site</span>, you can enable tracking of the invitation manager pop-ups in the “config.json” file.</p> 
					<p>Adobe Analytics tracking for the invitation manager is currently available on all Non-Canada.ca code versions.</p>
					<p>If Adobe Analytics is not implemented on your site, you will not be able to benefit from this feature.</p>
				</li> 
				<li>Open the “config.json” file in the “invitation-manager” folder or your alternative saved folder, and locate the “Adobe” parameter. 
					<p>The value should equal “yes” or “no”.</p>
					<ul>
						<li>Input <span class="strong underline"><code>"Adobe" : "no"</code></span>, if your department site does not have Adobe Analytics tracking implemented or prefer not to enable Adobe Analytics tracking.</li>
						<li>Input <span class="strong underline"><code>"Adobe" : "yes"</code></span>, if your department site has Adobe Analytics tracking implemented and you would like to enable Adobe Analytics tracking.</li>
					</ul>		
				</li>
			</ul>
		</li>
	</ol>
</details>