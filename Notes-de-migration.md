<h2>Mise à Jour du Gestionnaire d'Invitation à V1.2.2 – Correction des problèmes liés à la coupure de la valeur du référent du sondage sur la réussite des tâches du gouvernement du Canada</h2>
	<h3>Étape 1: Téléchargez les fichiers d'installation</h3>
	<p>Cliquez ce lien pour télécharger l'outil de Gestionnaire d'Invitation du gouvernement du Canada: 
		<a href="https://github.com/ServiceCanada/invitation-manager/releases/download/v1.2.2/invitation-manager.zip" download>Téléchargez le fichier Zip du Gestionnaire d'Invitation</a>
	</p>
	<p>Cliquez pour ouvrir le fichier .zip ou utilisez n'importe quel outil pour décompresser le fichier et enregistrez son contenu sur votre lecteur local. Dans le fichier ZIP vous trouverez ce qui suit:</p>
	<ul>
		<li>
			Dossier “invitation-manager”:
			<ul>
				<li>InvitationManager.js</li>
				<li>Overlay.js</li>
				<li>Overlay.css</li>
				<li>config.json</li>
				<li>im.json</li>
			</ul>
		</li>
	</ul>
	<h3>Étape 2: Téléchargez les fichiers sur votre serveur</h3>
	<p>Les fichiers suivants sont les <span class="strong underline">SEULS</span> qui nécessitent une mise à jour – copiez-les et remplacez-les à l’emplacement des anciens fichiers:</p>
	<ol type="a">
		<li>InvitationManager.js</li>
		<li>Overlay.css</li>
		<li>config.json</li>
	</ol>
	<h3>Étape 3: Configurez les paramètres – Mettre à jour les paramètres</h3>
	<ol>
		<li><span class="strong underline">dbURL</span>
			<ul>
				<li><p>Ouvrez le fichier "config.json" dans le dossier "invitation-manager" ou dans votre dossier enregistré alternatif et localisez le paramètre "dbURL".</p>
					<p>La valeur de ce paramètre doit indiquer l'emplacement du fichier im.json. Mettez-la à jour pour qu'elle corresponde à la valeur que vous aviez dans le fichier config.json précédent.</p>
					<p>Si l'emplacement du fichier im.json a changé, mettez à jour la valeur pour refléter le nouvel emplacement.</p>
					<ul>
						<li>Example: “/invitation-manager/im.json”.</li>
					</ul> 
				</li>
			</ul>
		</li>
		<li><span class="strong underline">Adobe</span>
			<ul>
				<li>
					<p>Si <span class="strong underline">Adobe Analytics est déjà mis en œuvre sur votre site</span>, vous pouvez activer le suivi des invitations contextuelles du gestionnaire d’invitation dans le fichier “config.json”.</p>
					<p>Le suivi des invitations contextuelles par Adobe Analytics est actuellement disponible sur toutes les versions du code non-Canada.ca.</p>
					<p>Si Adobe Analytics n’est pas mis en œuvre sur votre site vous ne bénéficierez pas de cette fonctionnalité.</p>
				</li>
				<li><p>Ouvrez le fichier “config.json” dans le dossier “invitation-manager” ou dans votre dossier enregistré alternatif et localisez le paramètre “Adobe”, la valeur doit être égale “yes” ou “no”.</p> 
					<ul>
						<li>Entrez <span class="strong underline"><code>"Adobe"- "no"</code></span>, si le site de votre département n'a pas mis en place le suivi Adobe Analytics ou si vous préférez ne pas activer le suivi Adobe Analytics.
						</li>
						<li>Entrez <span class="strong underline"><code>"Adobe"- "yes"</code></span>, si le site de votre département a mis en place le suivi d’Adobe Analytics et que vous préfériez activer le suivi Adobe Analytics.
						</li>
					</ul>
				</li>
			</ul>
		</li>
	</ol>
	<hr>
		<details>
		<summary>Mise à Jour de V1.2.0 à V1.2.1</summary>
		<h3>Étape 1: Téléchargez les fichiers d’installation</h3>
	<p>Cliquez ce lien pour télécharger l'outil de Gestionnaire d’Invitation du gouvernement du Canada: 
			<a href="https://github.com/ServiceCanada/invitation-manager/releases/download/v1.2.1/invitation-manager.zip" download>Téléchargez le fichier Zip du Gestionnaire d'Invitation</a>
	</p>
	<p>Cliquez pour ouvrir le fichier .zip ou utilisez n’importe quel outil pour décompresser le fichier et enregistrez son contenu sur votre lecteur local. Dans le fichier ZIP vous trouverez ce qui suit:</p>
	<ul><li>Dossier “invitation-manager”:
<ul>
				<li>InvitationManager.js</li>
				<li>Overlay.js</li>
				<li>Overlay.css</li>
				<li>config.json</li>
				<li>im.json</li>
</ul>
</li>
</ul>
<h3>Étape 2: Téléchargez les fichiers sur votre serveur </h3>
	<p>Les fichiers suivants sont les  <span class="strong underline">SEULS</span> qui nécessitent une mise à jour – copiez-les et remplacez-les à l’emplacement des anciens fichiers:
		<ol type="a">
			<li>InvitationManager.js</li>
			<li>Overlay.css</li>
		</ol>
	</p>
	</details>
	<details>
		<summary>Mise à Jour de V1.1.1 à V1.2.0</summary>
		<h3>Étape 1: Téléchargez les fichiers d’installation</h3>
	<p>Cliquez ce lien pour télécharger l'outil de Gestionnaire d’Invitation du gouvernement du Canada: 
			<a href="https://github.com/ServiceCanada/invitation-manager/releases/download/v1.2.0/invitation-manager.zip" download>Téléchargez le fichier Zip du Gestionnaire d'Invitation</a>
	</p>
	<p>Cliquez pour ouvrir le fichier .zip ou utilisez n’importe quel outil pour décompresser le fichier et enregistrez son contenu sur votre lecteur local. Dans le fichier ZIP vous trouverez ce qui suit:</p>
	<ul><li>Dossier “invitation-manager”:
<ul>
				<li>InvitationManager.js</li>
				<li>Overlay.js</li>
				<li>Overlay.css</li>
				<li>config.json</li>
				<li>im.json</li>
</ul>
</li>
</ul>
<h3>Étape 2: Téléchargez les fichiers sur votre serveur </h3>
	<p>Les fichiers suivants sont les  <span class="strong underline">SEULS</span> qui nécessitent une mise à jour – copiez-les et remplacez-les à l’emplacement des anciens fichiers:
		<ol type="a">
			<li>InvitationManager.js</li>
			<li>Overlay.css</li>
		</ol>
	</p>
	</details>
	<details>
		<summary>Mise à Jour de V1.1.0 à V1.1.1</summary>
		<h3>Étape 1: Téléchargez les fichiers d’installation</h3>
	<p>Cliquez ce lien pour télécharger l'outil de Gestionnaire d’Invitation du gouvernement du Canada: 
			<a href="https://github.com/ServiceCanada/invitation-manager/releases/download/v1.1.1/invitation-manager.zip" download>Téléchargez le fichier Zip du Gestionnaire d'Invitation</a>
	</p>
	<p>Cliquez pour ouvrir le fichier .zip ou utilisez n’importe quel outil pour décompresser le fichier et enregistrez son contenu sur votre lecteur local. Dans le fichier ZIP vous trouverez ce qui suit:</p>
	<ul><li>Dossier “invitation-manager”:
<ul>
				<li>InvitationManager.js</li>
				<li>Overlay.js</li>
				<li>Overlay.css</li>
				<li>config.json</li>
				<li>im.json</li>
</ul>
</li>
</ul>
<h3>Étape 2: Téléchargez les fichiers sur votre serveur </h3>
	<p>Les fichiers suivants sont les  <span class="strong underline">SEULS</span> qui nécessitent une mise à jour – copiez-les et remplacez-les à l’emplacement des anciens fichiers:
		<ol type="a">
			<li>InvitationManager.js</li>
			<li>Overlay.css</li>
		</ol>
	</p>
	</details>
	<details>
		<summary>Mise à Jour de V1.0.0 à V1.1.0</summary>
		<h3>Étape 1: Téléchargez les fichiers d’installation</h3>
	<p>Cliquez ce lien pour télécharger l'outil de Gestionnaire d’Invitation du gouvernement du Canada: 
			<a href="https://github.com/ServiceCanada/invitation-manager/releases/download/v1.1.0/invitation-manager.zip" download>Téléchargez le fichier Zip du Gestionnaire d'Invitation</a>
	</p>
	<p>Cliquez pour ouvrir le fichier .zip ou utilisez n’importe quel outil pour décompresser le fichier et enregistrez son contenu sur votre lecteur local. Dans le fichier ZIP vous trouverez ce qui suit:</p>
	<ul>
<li>Dossier “invitation-manager”:<ul>
				<li>InvitationManager.js</li>
				<li>Overlay.js</li>
				<li>Overlay.css</li>
				<li>config.json</li>
				<li>im.json</li></ul>
</li></ul>
<h3>Étape 2: Téléchargez les fichiers sur votre serveur </h3>
	<p>Les fichiers suivants sont les  <span class="strong underline">SEULS</span> qui nécessitent une mise à jour – copiez-les et remplacez-les à l’emplacement des anciens fichiers:
		<ol type="a">
			<li>InvitationManager.js</li>
			<li>Overlay.css</li>
			<li>config.json</li>
		</ol>
	</p>
	<h3>Étape 3: Configurez les paramètres – Mettre à jour les paramètres</h3>
		<ol type="1">
		<li><span class="strong">dbURL</span>
 <ul><li><p>Ouvrez le fichier “config.json” dans le dossier “invitation-manager” ou dans votre dossier enregistré alternatif et localisez le paramètre "dbURL".</p>
						<p>La valeur de ce paramètre doit indiquer l'emplacement du fichier im.json. Mettez-la à jour pour qu'elle corresponde à la valeur que vous aviez dans le fichier config.json précédent. </p>
						<p>Si l'emplacement du fichier im.json a changé, mettez à jour la valeur pour refléter le nouvel emplacement.</p><ul><li>Example: “/invitation-manager/im.json”.</li></ul></li></ul>
</li>
<li><span class="strong">Adobe</span>
<ul><li>
						<p>Si <span class="strong underline">Adobe Analytics est déjà mis en œuvre sur votre site</span>, vous pouvez activer le suivi des invitations contextuelles du gestionnaire d’invitation dans le fichier “config.json”.</p>
						<p>Le suivi Adobe Analytics pour le gestionnaire d’invitation est actuellement disponible sur la version 3, la version 4 et la version exécutable du code Non-Canada.ca.</p>
						<p>Si Adobe Analytics n’est pas mis en œuvre sur votre site vous ne bénéficierez pas de cette fonctionnalité.</p>				
					</li>
					<li>
						<p>Ouvrez le fichier “config.json” dans le dossier “invitation-manager” ou dans votre dossier enregistré alternatif et localiser le paramètre "Adobe", la valeur doit être égale “yes” ou “no”.</p>
						<ul>
							<li>Entrez <span class="strong underline"><code>"Adobe": "no"</code></span>,  si le site de votre département n'a pas mis en place le suivi Adobe Analytics ou si vous préférez ne pas activer le suivi Adobe Analytics.</li>
							<li>Entrez <span class="strong underline"><code>"Adobe": "yes"</code></span>, si le site de votre département a mis en place le suivi d’Adobe Analytics et que vous préfériez activer le suivi Adobe Analytics.</li>
						</ul>
						</p>
					</li>
				</ul>
			</li>
		</ol>
	</details>