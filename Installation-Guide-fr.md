# Gestionnaire d'invitation, Manuel d'installation

Version non liée à la Boîte à outils de l’expérience Web (BOEW) v1.2.0 


_Éditeur principal — Service Canada 2021/11/18_

[English version](https://github.com/ServiceCanada/invitation-manager/wiki/Installation-Guide)

## Présentation 

Le présent guide d’installation décrit le processus étape par étape sur la façon de télécharger, d’installer et de mettre à l’essai la version non liée à la Boîte à outils de l’expérience Web (BOEW) du Gestionnaire d’invitation du gouvernement du Canada.  

Le Gestionnaire d’invitation est un outil qui, une fois installé sur votre site Web, vous permettra de créer et de gérer des invitations contextuelles sur votre site Web. 

Tout ministère actuellement intégré à Canada.ca et qui utilise Adobe Experience Manager (AEM) comme SGC n’a pas besoin de cette version de l’installation du Gestionnaire d’invitation, car il peut utiliser le Gestionnaire d’invitation actuellement en place sur Canada.ca par l’entremise du [Bureau de service de l’Éditeur principal](http://requestform.portal.gc.ca/billets.html).   

## Télécharger le Gestionnaire d’invitation du gouvernement du Canada 

 Pour télécharger l’outil Gestionnaire d’invitation du gouvernement du Canada: 
 1. Cliquez sur le lien suivant pour télécharger le fichier invitation-manager.zip et sauvegardezle sur votre lecteur local : https://servicecanada.github.io/invitation-manager/Invitation-manager.zip
 2. Cliquez pour ouvrir le fichier « .zip » ou utilisez n’importe quel outil pour décompresser le fichier et enregistrer son contenu sur votre lecteur local. Dans le fichier ZIP, vous trouverez le dossier « invitation-manager » : 
    * Dossier “invitation-manager”:
        * InvitationManager.js 
        * Overlay.js 
        * Overlay.css 
        * config.json 
        * im.json 

        ![A screenshot of a browser popup prompting the user to open or save the 'invitation-manager.zip file'](images/im-zip.png) 
 
## Installer le Gestionnaire d’invitation du gouvernement du Canada 


### Avant de commencer 

  **Exigences du système:** Si votre serveur n’utilise pas la version 2.2.4 ou une version supérieure de la bibliothèque jQuery, vous devrez la mettre à jour. 

  **Remarque sur les environnements de simulation et de production:** Nous vous recommandons de suivre ce processus pour la simulation ou le développement de votre site avant de le dupliquer sur votre site de production. Si vous n’avez pas accès à un site Web de simulation ou de développement, vous n’avez qu’à suivre les mêmes étapes pour votre site Web de production, sous réserve que tout changement apporté soit affiché sur votre site. 

### Télécharger des fichiers sur votre serveur 
 
1. Copiez et collez le dossier « invitation-manager » (y compris son contenu : InvitationManager.js, Overlay.js, Overlay.css, config.json et im.json) n’importe où dans votre serveur Web. Une fois téléchargés, ces fichiers peuvent demeurer sur votre site Web et n’auront aucune incidence sur le rendement de votre site. L’expérience du visiteur ne sera touchée que lorsqu’une invitation instantanée sera activée. 

### Configurer vos paramètres 

#### Sauvegarder le fichier im.json 

1. Décidez où vous voulez enregistrer le fichier im.json. Envisager un accès facile pour quiconque créera, modifiera ou supprimera les invitations contextuelles. Si vous souhaitez qu’il reste dans le dossier Gestionnaire d’invitation, aucune mesure n’est requise. Sinon, déplacez le fichier maintenant.
2. Ouvrir le fichier « config.json » dans le dossier « invitation-manager » et localiser le paramètre dbURL. La valeur doit correspondre au chemin du fichier « im.json » que vous avez déterminé à l’étape 1. 
    * Exemple: “/invitation-manager/im.json”. 
    <pre>
      <code>
        { 
          <strong>"dbURL": "/invitation-manager/im.json",</strong>
          "Adobe" : "no"
        }
      </code>
    </pre>

#### Activer le suivi des invitations contextuelles 

Si **Adobe Analytics est déjà mis en œuvre sur votre site**, vous pouvez activer le suivi du gestionnaire d’invitations contextuelles dans le fichier « config.json ». 
1. Ouvrez le fichier « config.json » dans le dossier Gestionnaire d’invitation et repérez le paramètre Adobe. La valeur doit correspondre à « oui » ou à « non ». 
    <ol type="a">
        <li>Saisir <strong>« Adobe » : « non »</strong>, si le suivi d’Adobe Analytics n’a pas été mis en œuvre sur le site de votre ministère:
        <pre>
        <code>
        { 
          "dbURL": "/invitation-manager/im.json",
          <strong>"Adobe" : "no"</strong>
        }
        </code></pre>
        </li>
        <li>Saisir <strong>« Adobe » : « oui »</strong>, si le suivi d’Adobe Analytics a été mis en œuvre sur le site de votre ministère:
          <pre>
            <code>
            { 
              "dbURL": "/invitation-manager/im.json",
              <strong>"Adobe" : "yes"</strong>
            }
            </code></pre>
        </li>        
    </ol> 

Pour **obtenir des données sur les invitations contextuelles**, consultez le [Guide de l’utilisateur pour Adobe Analytics - Rapports sur les invitations contextuelles](https://www.gcpedia.gc.ca/wiki/Guide_de_l%27Utilisateur_pour_Adobe_Analytics_-_Rapports_sur_les_invitations_contextuelles) dans GCpedia. 

Si **Adobe Analytics n’a pas été mis en œuvre sur votre site**, vous ne pouvez pas obtenir des données sur vos invitations contextuelles. Si vous souhaitez qu’Adobe Analytics soit mis en œuvre sur votre site et que vous voulez en apprendre davantage à ce sujet, consultez la page [Adobe Analytics – Mise en œuvre sur les sites Web autres que Canada.ca](https://www.gcpedia.gc.ca/wiki/Adobe_Analytics_-_Impl%C3%A9mentation_sur_les_sites_Web_non-Canada.ca) dans GCpédia. 

#### Configurer les paramètres généraux 

 1. Ouvrez le fichier "im.json". Ce fichier est la source de données de l’outil Gestionnaire d’invitation et vous permettra de créer, de personnaliser, d’activer et de désactiver toutes les invitations contextuelles. Ce fichier devra être mis à jour avec les données de votre ministère et personnalisé pour votre site Web. 

    Le fichier « im.json » est composé de deux sections:
    <ol type="a">
      <li>
        <strong>Paramètres généraux</strong>: cette section permet de personnaliser les paramètres généraux de l’application de l’outil Gestionnaire d’invitation. Les paramètres suivants devront être mis à jour : 
        <pre>
          <code>
          "settings":
          {
            <strong>
            "duration-delay": Number_of_days,
            "page-probability": Value1_less_than_one,
            "site-probability": Value2_less_than_one,
            "blacklist": [
              {"url" : "https://blacklist1.com"},
              {"url" : "https://blacklist2.com"}
             ],
            "whitelist": [
              { "url" : "^whitelistDomain.com\/"}
             ]
            </strong>
          },
          </code>
        </pre>
        <p></p>        
        <p><strong>Exemple:</strong></p> 
        <pre>
          <code>
          {
            "settings":
            {
              "duration-delay": <strong>15</strong>,
              "page-probability": <strong>0.7</strong>,
              "site-probability": <strong>0.3</strong>,
              "blacklist": <strong>[{"url" : ""}]</strong>,
              "whitelist": <strong>[{ "url" : "^servicecanada.github.io\/"}]</strong>
            },
          </code>
        </pre>
        <ul id="configGeneralSettings" class="style-disc">
          <li>
            La valeur « <strong>duration-delay</strong> » contient le nombre de jours entre le moment où le visiteur a vu l’invitation contextuelle originale et le moment où il verra la prochaine invitation contextuelle sur votre site. Ce nombre doit être supérieur à zéro et inférieur ou égal à 365
            <ul class="style-circle">
              <li>Nous recommandons 15 jours.</li>
            </ul>
          </li>
          <li>
            La valeur de « <strong>page-probability</strong> » contient la probabilité continue qu’un visiteur voit des invitations contextuelles au niveau de la page. Ce nombre doit être supérieur à 0,0 et inférieur ou égal à 1,0. De plus, la somme de la probabilité de la page et du site ne doit pas dépasser 1,0 (pour 100 %). 
            <ul class="style-circle">
              <li>Nous recommandons 0,7 (pour 70 %).</li>
            </ul>
          </li>
          <li>
            La valeur « <strong>site-probability</strong> » contient la probabilité mobile qu’un visiteur verra des invitations contextuelles au niveau du site. Ce nombre doit être supérieur à 0,0 et inférieur ou égal à 1,0. De plus, la somme de la probabilité de la page et du site ne doit pas dépasser 1,0 (pour 100 %).
            <ul class="style-circle">
              <li>Nous recommandons 0,3 (pour 30 %).</li>
            </ul>
          </li>
          <li>
            La valeur « <strong>blacklist</strong> » contient un tableau d’URL qui représentent la liste noire. Il s’agit des adresses URL des pages sur lesquelles vous ne voulez pas que des invitations contextuelles s’affichent.
            <ul class="style-circle">
              <li>Ajoutez chaque URL au tableau en suivant l’exemple de syntaxe ci-dessous: 
                <pre>
                <code>
                  <strong>"blacklist"</strong> : [ 
                    { "url" : "www.canada.ca/en/blanklistexample1.html"},
                    { "url" : "www.canada.ca/en/blanklistexample2.html"},
                    { "url" : "www.canada.ca/en/blanklistexample3.html"} 
                  ],
                </code>
                </pre>
              </li>
            </ul>
          </li>
          <li>
            La valeur « <strong>whitelist</strong> » contient un tableau d’URL qui représentent la liste blanche. Liste des domaines de serveur ou des URL sur lesquels vous souhaitez que les invitations contextuelles s’affichent. 
            <ul class="style-circle">
              <li>Ajoutez chacun de vos domaines au tableau en suivant l’exemple de syntaxe ci-dessous:
                <pre>
                <code>
                  <strong>"whitelist"</strong> : [ 
                    { "url" : "^www.canada.ca\/" },
                    { "url" : "^www1.canada.ca\/" },
                    { "url" : "^servicecanada.gc.ca\/"} 
                  ] 
                </code>
                </pre> 
              </li>
            </ul>
          </li>        
        </ul>
      </li>
      <li>
        <strong>Sondages</strong>: cette section comprend les paramètres utilisés pour créer ou personnaliser le fichier html, et pour activer ou désactiver les invitations qui apparaîtront sur votre site.
        <pre>
        <code>
        "surveys" : [
        {
          "id" : "1",
          "title-en" : "English Title",
          "title-fr" : "Titre Francais",
          "body-en" : "<p>English Description.</p>",
          "body-fr" : "<p>Description en Francais.</p>",
          "link-en" : "https://survey1_link_en",
          "link-fr" : "https://survey1_link_fr",
          "start-on" : "YYYY-MM-DDTHH:mm:ss",
          "end-on" : "YYYY-MM-DDTHH:mm:ss",
          "type" : "Entire site",
          "probability" : Value_less_than_one,
          "yes-en" : "<strong>Yes, <span class='wb-inv'>I will take the exit survey </span>after my visit.</strong>",
          "yes-fr" : "<strong>Oui, <span class='wb-inv'>je vais participer au sondage de départ </span>après ma visite.</strong>",
          "no-en" : "No, <span class='wb-inv'>I do not want to take the exit survey, </span>thank you.",
          "no-fr" : "Non, <span class='wb-inv'>je ne veux pas participer au sondage de départ, </span>merci.",
          "close-en" : "Close: Exit survey (escape key)",
          "close-fr" : "Fermer : Sondage de fin de visite (touche d&apos;échappement)",
          "name" : "Survey_Name",
          "survey-urls" : [
            {"site" : "^site_domain.com"}
          ]
        },
        {
          "id" : "2",
          "title-en" : "English Title",
          "title-fr" : "Titre Francais",
          "body-en" : "<p>English Description. </p>",
          "body-fr" : "<p>Description en Francais. </p>",
          "link-en" : "http://www1.canada.ca/en/contact/sc_account.html?referrer=logout",
          "link-fr" : "http://www1.canada.ca/fr/contact/mon_dossier_sc.html?referrer=logout",
          "start-on" : "YYYY-MM-DDTHH:mm:ss",
          "end-on" : "YYYY-MM-DDTHH:mm:ss",
          "type" : "Page",
          "probability" : Value_less_than_one,
          "yes-en" : "<strong>Yes,  <span class='wb-inv'>I will take the exit survey </span> after my visit.</strong>",
          "yes-fr" : "<strong>Oui, <span class='wb-inv'>je vais participer au sondage de départ </span> après ma visite.</strong>",
          "no-en" : "No, <span class='wb-inv'>I do not want to take the exit survey, </span> thank you.",
          "no-fr" : "Non, <span class='wb-inv'>je ne veux pas participer au sondage de départ, </span> merci.",
          "close-en" : "Close: Exit survey (escape key)",
          "close-fr" : "Fermer : Sondage de fin de visite (touche d&apos;échappement)",
          "name" : "Survey_Name",
          "survey-urls" : [
            { "url" : "https://domain_example/example-eng.html"},
            { "url" : "https://domain_example/example-fra.html"}
          ]
        }
        ]
        </code>
        </pre>
        <p>Le tableau de sondages est préfabriqué avec les modèles vierges suivants. Le <a href="https://www.gcpedia.gc.ca/gcwiki/images/b/b7/GC-Invitation-Manager-Publishing-Guide-Final-Dec2020-FR.docx" target="_blank">Guide de publication du Gestionnaire d’invitation</a> explique comment personnaliser ces modèles et publier vos propres invitations contextuelles :  </p>
        <ul class="style-disc">
          <li><strong>Invitation au niveau du site</strong>
            <pre>
            <code>
            {
              "id" : "1",
              "title-en" : "English Title",
              "title-fr" : "Titre Francais",
              "body-en" : "<p>English Description.</p>",
              "body-fr" : "<p>Description en Francais.</p>",
              "link-en" : "https://survey1_link_en",
              "link-fr" : "https://survey1_link_fr",
              "start-on" : "YYYY-MM-DDTHH:mm:ss",
              "end-on" : "YYYY-MM-DDTHH:mm:ss",
              <strong>"type" : "Entire site"</strong>,
              "probability" : Value_less_than_one,
              "yes-en" : "<strong>Yes, <span class='wb-inv'>I will take the exit survey </span>after my visit.</strong>",
              "yes-fr" : "<strong>Oui, <span class='wb-inv'>je vais participer au sondage de départ </span>après ma visite.</strong>",
              "no-en" : "No, <span class='wb-inv'>I do not want to take the exit survey, </span>thank you.",
              "no-fr" : "Non, <span class='wb-inv'>je ne veux pas participer au sondage de départ, </span>merci.",
              "close-en" : "Close: Exit survey (escape key)",
              "close-fr" : "Fermer : Sondage de fin de visite (touche d&apos;échappement)",
              "name" : "Survey_Name",
              "survey-urls" : [
                {"site" : "^site_domain.com"}
              ]
            },
            </code>
            </pre>
          </li>
          <li><strong>Invitation au niveau de la page</strong>
          <pre>
            <code>
            {
              "id" : "2",
              "title-en" : "English Title",
              "title-fr" : "Titre Francais",
              "body-en" : "<p>English Description.</p>",
              "body-fr" : "<p>Description en Francais.</p>",
              "link-en" : "http://www1.canada.ca/en/contact/sc_account.html?referrer=logout",
              "link-fr" : "http://www1.canada.ca/fr/contact/mon_dossier_sc.html?referrer=logout",
              "start-on" : "YYYY-MM-DDTHH:mm:ss",
              "end-on" : "YYYY-MM-DDTHH:mm:ss",
              <strong>"type" : "Page"</strong>,
              "probability" : Value_less_than_one,
              "yes-en" : "<strong>Yes,  <span class='wb-inv'>I will take the exit survey </span> after my visit.</strong>",
              "yes-fr" : "<strong>Oui, <span class='wb-inv'>je vais participer au sondage de départ </span> après ma visite.</strong>",
              "no-en" : "No, <span class='wb-inv'>I do not want to take the exit survey, </span> thank you.",
              "no-fr" : "Non, <span class='wb-inv'>je ne veux pas participer au sondage de départ, </span> merci.",
              "close-en" : "Close: Exit survey (escape key)",
              "close-fr" : "Fermer : Sondage de fin de visite (touche d&apos;échappement)",
              "name" : "Survey_Name",
              "survey-urls" : [
                { "url" : "https://domain_example/example-eng.html"},
              { "url" : "https://domain_example/example-fra.html"}
              ]
            }
            </code></pre>
          </li>
        </ul>
      </li>
    </ol> 

### Ajouter le code de Gestionnaire d’invitation à vos pages Web. 
  
  Chaque page de votre site Web doit être mise à jour avec le code html suivant afin de faire référence aux fichiers du Gestionnaire d’invitation.

  1. Ajoutez le code suivant <head> à l’en-tête de vos pages Web. Ce lien mènera au fichier « Overlay.css ». 

     `<!--InvitationManager Files --> `

     `<link rel="stylesheet" href="/invitation-manager/Overlay.css"> `

     `<!-- End InvitationManager Files -->` 
  2. Ajoutez le code suivant à la fermeture de <body> de vos pages Web. Ce lien mènera aux fichiers « Overlay.js » et « InvitationManager.js ».

     `<!-- InvitationManager Files --> `

     `<script src="/invitation-manager/Overlay.js"></script> `

     `<script src="/invitation-manager/InvitationManager.js"></script> `

     `<!-- End InvitationManager Files -->` 

## Mise à l’essai du Gestionnaire d’invitation 
  
Pour tester votre installation, vous devrez créer et publier une invitation à l’essai. Consultez le [Guide de publication du Gestionnaire d’invitation](https://www.gcpedia.gc.ca/gcwiki/images/b/b7/GC-Invitation-Manager-Publishing-Guide-Final-Dec2020-FR.docx) pour obtenir des instructions détaillées sur la façon de procéder pour vos serveurs. 

**Avant de tester:** 
 * Identifier le nom d’hôte ou les pages sur lesquelles vous souhaitez tester une invitation. Cela devra être fait à la fois sur vos serveurs de simulation et de production (nous recommandons qu’il s’agisse d’une page avec peu ou pas de trafic).  
  * Vous devrez créer une invitation de niveau « page » et une invitation de niveau « site » pour le test. 

### Test général 
 **Étapes à suivre pour tester:** 
  1. Publier l’invitation à passer un test 
     * Consultez le [Guide de publication du Gestionnaire d’invitation](https://www.gcpedia.gc.ca/gcwiki/images/b/b7/GC-Invitation-Manager-Publishing-Guide-Final-Dec2020-FR.docx) pour obtenir des instructions détaillées sur la façon de procéder pour vos serveurs. 
  2. Générer une chaîne d’interrogation html 
        * En fonction des invitations à l’essai que vous avez créé, modifiez la chaîne d’interrogation URL suivante pour refléter le numéro de sondages et le type de portée que vous avez entrés pour votre invitation à l’enquête:
                
                ?logim=1&im_scope=page or site&im_surveyid=##&im_nocookiecheck=1&im_nodatecheck=1 
  3. Page(s) d’examen 
        * Ouvrez votre navigateur et naviguez jusqu’à la page que vous avez incluse dans le tableau des « **survey-urls** » de l’invitation et incluez la chaîne d’interrogation URL à la fin:

            Exemple:

                https://exampledomain.com/en/1.html?logim=1&im_scope=page&im_surveyid=1&im_nocookiecheck=1&im_nodatecheck=1 
                
  4. Revoir l’invitation
        * **L’invitation apparaît:**
            * Si l’invitation apparaît sur votre page Web, vous avez installé avec succès le Gestionnaire d’invitation et publié une invitation au sondage sur votre serveur.
            * Assurez-vous d’examiner le texte de l’invitation pour vous assurer qu’il est bien affiché sur votre page Web. 
            ![Image showing an example of a invitation manager popup](images/invitation-manager-popup.png)

        * **L’invitation n’apparaît pas:**
            * Reportez-vous au [Guide de publication du Gestionnaire d’invitation](https://www.gcpedia.gc.ca/gcwiki/images/b/b7/GC-Invitation-Manager-Publishing-Guide-Final-Dec2020-FR.docx) pour vous assurer que l’invitation au sondage a été créée et publiée correctement. 

  5. Effacez les invitations de test que vous avez créées à partir du fichier « im.json ». 

### Test lié à Adobe Analytics: 

Si **Adobe Analytics est déjà mis en œuvre sur votre site et que vous avez [activé le suivi du gestionnaire d’invitations contextuelles ](#activer-le-suivi-des-invitations-contextuelles) dans le fichier « config.json »,** le test suivant peut être réalisé en plus du test général mentionné précédemment. Le test lié à Adobe Analytics sert à vérifier si votre site Web envoie des données à Adobe Analytics. Pour obtenir de plus amples renseignements sur ce test, consultez le [manuel sur le processus de test – mise en œuvre d’Adobe Analytics](https://www.gcpedia.gc.ca/gcwiki/images/8/84/3-Adobe_Analytics_Implementation_Testing_Process.docx). 

 **Étapes à suivre pour tester:** 
  1. Ouvrez votre navigateur et inscrivez dans la barre de navigation l’URL de la page qui figure au tableau des « **survey-URLs** » de l’invitation, et ajoutez ce qui suit à la fin de votre URL:
    * la chaîne d’interrogation URL, qui sert à générer la fenêtre contextuelle sur demande (consulter la [section Test général](#test-général)) 
    * la chaîne d’interrogation `&logdtm=1`, qui permet d’afficher les données d’analyse recueillies (balises) dans la console.. 

        **Exemple:** 

        ` 
        https://exampledomain.com/en/1.html?logim=1&im_scope=page or site&im_surveyid=##&im_nocookiecheck=1&im_nodatecheck=1&logdtm=1 
` 
  2. Accédez aux outils de développement, et assurezvous que l’onglet de la console est ouvert et que la fonction « persist logs » (ou « preserve logs ») est activée. Naviguez ensuite vers votre site Web en utilisant l’URL précisée à l’étape 1.
  <ol type="a">
        <li><strong>Méthodes pour ouvrir les outils de développement:</strong>
            <ol type="i">
                <li>Cliquez sur la touche F12 de votre clavier pour ouvrir les outils de développement et sélectionnez l’onglet de la console, OU</li>
                <li>Cliquez n’importe où sur la page avec le bouton droit de la souris et sélectionnez « Inspecter » dans le menu déroulant. Choisissez ensuite l’onglet de la console, OU</li>
                <li>Ouvrez le menu Options dans votre navigateur et trouvez les outils de développement Web.</li>
            </ol>
        </li>
        <li><strong>Méthodes pour activer la fonction « persist logs » et ainsi veiller à la continuité des balises</strong>
            <ol type="i">
                <li>Ouvrir les paramètres de la console et s’assurer qu’il y a un crochet &#10003; à côté de « persist logs ».<p><strong>Chrome/Edge</strong></p>
                <p><img src="images/chrome-console-log.png" alt="Image montrant les étapes pour activer «Preserve Log » en Chrome - Outils de développement Web - Console"/>
                </p>
                <p><strong>Firefox</strong></p>
                <p><img src="images/firefox-console-log.png" alt="Image montrant les étapes pour activer « Persist Logs » en Firefox - Outils de développement Web - Console"/></p>
                <p><strong>Safari</strong></p>
                <p><img src="images/safari-console-log.png" alt="Image montrant les étapes pour activer «Preserve Log » en Safari - Outils de développement Web - Console"/></p></li>                
            </ol>
        </li>
  </ol> 

  3. Les renseignements suivants devraient s’afficher dans l’onglet de la console lorsque l’invitation apparaît. Assurez - vous que les renseignements correspondent à ceux qui figurent au tableau ci-dessous. 

     #### ADOBE ANALYTICS – CLICS 

     | Événements |  _event58_  |
     | :---: | :-: |
     | v1 | _Jour local – recueilli à partir des paramètres de votre navigateur/appareil_ |
     | v2 | _Heure locale arrondie au bloc de 30 minutes le plus près – recueillie à partir des paramètres de votre navigateur/appareil_ |
     | v4 | _Type d’appareil (c.àd. mobile ou de bureau)_ |
     | v5 | _Langue de la page – recueillie à partir des métadonnées de la page. S’il n’y a aucune métadonnée, aucune valeur ne sera indiquée._ |
     | v11 | _Titre de la page – recueilli à partir des métadonnées de la page. S’il n’y a aucune métadonnée, aucune valeur ne sera indiquée._ |
     | v12 | _URL de la page_ |
     | v15 | _Créateur de la page – recueilli à partir des métadonnées de la page. S’il n’y a aucune métadonnée, aucune valeur ne sera indiquée._ |
     | **v57** | _Nom unique d’une invitation contextuelle (c.àd. abréviation du ministère – nom du sondage – date indiquée dans le fichier im.json)_ |
     | v65 | _Nom de l’application pour le site Web – recueilli à partir des métadonnées de la page. S’il n’y a aucune métadonnée, aucune valeur ne sera indiquée._ |
     | v75 | _Version du code d’Adobe Analytics utilisée sur une page pour recueillir des données d’analyse_ | 

  4. Cliquez sur le bouton « Oui, après ma visite » de l’invitation. Lorsque vous cliquez, les renseignements suivants devraient s’afficher dans l’onglet de la console. Assurezvous que les renseignements correspondent à ceux qui figurent au tableau cidessous.  
  ![Image showing an example of a invitation manager popup Yes Button](images/invitation-manager-popup-yes-button.png)

     #### ADOBE ANALYTICS – CLICS

     | Événements | _event57_ |
     | :---:   | :-: |
     | v1 | _Jour local – recueilli à partir des paramètres de votre navigateur/appareil_ |
     | v2 | _Heure locale arrondie au bloc de 30 minutes le plus près – recueillie à partir des paramètres de votre navigateur/appareil_ |
     | v4 | _Type d’appareil (c.àd. mobile ou de bureau)_ |
     | v5 | _Langue de la page – recueillie à partir des métadonnées de la page. S’il n’y a aucune métadonnée, aucune valeur ne sera indiquée._ |
     | v11 | _Titre de la page – recueilli à partir des métadonnées de la page. S’il n’y a aucune métadonnée, aucune valeur ne sera indiquée._ |
     | v12 | _URL de la page_ |
     | v15 | _Créateur de la page – recueilli à partir des métadonnées de la page. S’il n’y a aucune métadonnée, aucune valeur ne sera indiquée._ |
     | **v57** | _Nom unique d’une invitation contextuelle (c.àd. abréviation du ministère – nom du sondage – date indiquée dans le fichier im.json)_ |
     | v65 | _Nom de l’application pour le site Web – recueilli à partir des métadonnées de la page. S’il n’y a aucune métadonnée, aucune valeur ne sera indiquée._ |
     | v75 | _Version du code l’Adobe Analytics utilisée sur une page pour recueillir des données d’analyse_ | 

  5. Répétez les étapes de mise à l’essai cidessus pour vos pages en français. 

## Après l’installation 

### Publier des invitations contextuelles 

 Maintenant que le Gestionnaire d’invitation est installé sur votre site Web, vous êtes prêt à commencer à publier des invitations contextuelles. Consultez le [Guide de publication du Gestionnaire d’invitation](https://www.gcpedia.gc.ca/gcwiki/images/b/b7/GC-Invitation-Manager-Publishing-Guide-Final-Dec2020-FR.docx) pour obtenir des instructions détaillées. 

### Obtenir du soutien 

Si vous avez de la difficulté avec l’installation et avez besoin d’aide, communiquez avec nous par l’intermédiaire du [Bureau de service de l’Éditeur principal](http://requestform.portal.gc.ca/billets.html) et sélectionnez les catégories suivantes lorsque vous soumettez votre demande: 
  * **Category:** Website surveys 
  * **Sub-category:** Invitation Manager: Support 






  












