# Invitation Manager Publishing Guide
Principal Publisher – Service Canada 

[Version en français](https://github.com/ServiceCanada/invitation-manager/wiki/Guide-de-publication) 

## Overview

This publishing guide outlines the step-by-step process on how to publish pop-up invitations on your departments&#39; website.

If you haven&#39;t installed the GC invitation manager tool, [submit a request to have the Invitation Manager installed on your website](https://www.gcpedia.gc.ca/wiki/Request_to_install_the_Invitation_Manager_on_non-Canada.ca_websites).

## Publishing a pop-up invitation

By opening the &quot;im.json&quot; file, you will be able to create, update, or delete pop-up invitations for your website. This will require the ability to read and write basic html.

### Creating a pop-up

To create a new pop-up, you will need to add a new item to the &quot;surveys&quot; array in the &quot;im.json&quot; file.

Example:

```javascript
"surveys" : [{
    "id" : "1",
    "title-en" : "English Title",
    "title-fr" : "Titre Francais",
    "body-en" : "<p>English Description.</p><p class='mrgn-bttm-0'>",
    "body-fr" : "<p>Description en Francais.</p><p class='mrgn-bttm-0'>",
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
    "body-en" : "<p>Description part 1<strong>Something to emphasize</strong>Remainder of Description Part 1.</p><p class='mrgn-bttm-0'>Description Part 2. </p>",
    "body-fr" : "<p>Partie 1 de la Description <strong>Quelque chose a souligner</strong>Reste de la Description Partie 1</p><p class='mrgn-bttm-0'>Partie 2 de la Description.</p>",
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
```

When creating your first pop-up, we recommend that you use the existing items in the &quot;im.json&quot; file as a working example. This can then be copy and pasted when creating additional pop-ups as a template for your website(s).

Each pop-up item will contain the following data parameters in the &quot;surveys&quot; array identifying specific details for that pop-up. Each parameter will require a value. Once complete be sure to save the &quot;im.json&quot; file:

| **Parameter** | **Description** |
| --- | --- |
| &quot;**id**&quot; | A unique ID # given to each survey. It is recommended that the #&#39;s be sequential.  Example &quot;1&quot;, &quot;2&quot;, &quot;3&quot;, &quot;4&quot; etc. |
| &quot;**title-en**&quot; | The English title of the invitation popup that will be displayed on the popup for English pages. Example: &quot;GC Survey Study&quot; ![Image showing a Survey popup title example](images/publishing-guide/survey-popup-example.png) |
| &quot;**title-fr**&quot; | The French title of the invitation popup that will be displayed on the popup for French pages. Example: &quot;Étude d&#39;enquête GC&quot; |
| &quot;**body-en**&quot; | The English text in the main body that will be displayed on the invitation popup written in html format. Example: ` <p>Please take a few moments to let us know about your experience. </p><p class="mrgn-bttm-0"> Your participation is voluntary and your responses are confidential and anonymous. </p> ` ![Image showing a Survey popup English body text example](images/publishing-guide/survey-popup-body-example.png) |
| &quot;**body-fr**&quot; | The French text in the main body that will be displayed on the invitation popup written in html format. Example: ` <p> Veuillez prendre quelques minutes pour partager votre expérience.</p><p class="mrgn-bttm-0">Votre participation est volontaire, et vos réponses sont confidentielles et anonymes.</p> ` |
|  &quot;**link-en**&quot; | The destination link to the English survey for when the visitor selects the &quot;yes&quot; button. Example: &quot; ` http://www.mytestsurvey/en.html?queryparameter ` &quot; ![Image showing a survey popup destination-link example for the Yes button](images/publishing-guide/survey-popup-link-example.png) |
| &quot;**link-fr**&quot; | The destination link to the English survey for when the visitor selects the &quot;yes&quot; button. Example: &quot;http://www.mytestsurvey/fr.html?queryparameter&quot; |
| &quot;**start-on**&quot; | The start date the popup invitation will begin to appear for visitors to your site (_yyyy-mm-dd_T_hh:mm:ss_). Example: &quot;2020-09-17T00:00:00&quot; |
| &quot;**end-on**&quot; | The end date the popup invitation will stop appearing for visitors to your site (_yyyy-mm-dd_T_hh:mm:ss_). Example: &quot;2021-09-17T00:00:00&quot; |
| &quot;**type**&quot; | Identifies the specific scope of where the invitation popup of the survey can appear: <ul> <li> &quot; **Entire site**&quot; meaning the popup invitation can appear on any page on your site.</li><li> &quot; **Page**&quot; meaning the popup invitation can only appear on specific pages of your site.</li></ul> |
| &quot;**probability**&quot; | The probability (as an integer) a visitor has the opportunity to view the popup invitation in its scope type. <p>This means that the sum of all popup invitations of the same scope type (i.e. &quot;Entire site&quot; or &quot;Page&quot;) cannot exceed 1.</p> |
| &quot;**yes-en**&quot; | The English content of the &quot;Yes&quot; button displayed on the popup invitation in html format. Example: " ` <strong>Yes, <span class='wb-inv'>I will take the exit survey </span> after my visit.</strong>` " ![Image showing the text for a Survey popup 'Yes' button](images/publishing-guide/survey-popup-yes-button-example.png) |
| &quot;**yes-fr**&quot; | The French content of the &quot;Yes&quot; button displayed on the popup invitation in html format. Example: " ` <strong>Oui, <span class='wb-inv'>je vais participer au sondage de départ </span> après ma visite.</strong>""<strong>Yes, <span class='wb-inv'>I will take the exit survey </span> after my visit.</strong> ` " |
| &quot;**no-en**&quot; | The English content of the "No" button displayed on the popup invitation in html format. <p>Example: " `No, <span class='wb-inv'>I do not want to take the exit survey, </span> thank you.` "![Image showing a the text for a Survey popup 'No' button](images/publishing-guide/survey-popup-no-button-example.png) </p>  |
|  &quot;**no-fr**&quot; | The French content of the &quot;No&quot; button displayed on the popup invitation in html format. <p>Example: &quot; ` Non, <span class="wb-inv">je ne veux pas participer au sondage de départ, </span> merci.`&quot;</p> |
|  &quot;**close-en**&quot; | The English text of the close icon or escape key. This is required for accessibility.<p>Example: &quot;Close (escape key)&quot; </p> |
| &quot;**close-fr**&quot; | The French text of the close icon or escape key. This is required for accessibility.<p>Example: &quot;Fermer (touche d&#39;échappement)&quot;</p> |
| &quot;**name**&quot; | The unique name identifying the survey study for the invitation popup (i.e. Dept. abbreviation – Survey name – Launch Date).<p>Example: &quot;ServCan - Exit Survey - 20200917&quot; </p> |
| &quot;**survey-urls**&quot; | The specific URL&#39;s in which the popup invitation can appear on. This will either be: <p> <ul> <li>**An array of &quot;site&quot; if the survey scope is &quot;Entire Site&quot;** </li> <ul> <li>Contains the URL hostname of the site</li> <li>Formatted <u>*without*</u> the https protocol or www subdomain</li> <li>Sites using the canada.ca domain (e.g. example.canada.ca) should be inputted as &quot;canada.ca&quot;</li> </ul></ul> <p>&emsp;<u>Example for [www.exampledomain.com](http://www.exampledomain.com/) site</u></p> <p><pre>    "survey-urls" : [<br>            {"site" : "^exampledomain.com"}<br>   ]</pre></p><p>&emsp;<u>Example for sites using the canada.ca domain (e.g.[www.example.canada.ca](http://www.example.canada.ca/)) site</u><p><pre>    "survey-urls" : [<br>            {"site" : "canada.ca"}<br>   ]</pre><p>&emsp;<u>Example for [www.example.gc.ca](http://www.example.gc.ca/) site</u> <p><pre>    "survey-urls" : [<br>            {"site" : "^example.gc.ca"}<br>   ]</pre></ul><ul><li>**An array of &quot;url&quot; if the survey scope is &quot;Page&quot;**</li> <ul> <li>Contains the individual page URL(s)</li> <li>Formatted as the &quot;[entire page URL]&quot; including the https protocol and all subdomains for specific pages **OR** as the &quot;[base URL]/[directory folder]&quot; including the https protocol and all subdomains for pages contained in a URL folder</li></ul></ul></p>&emsp;<u>**Example of specific pages:**</u><p> <p>&emsp;<u>Example for [www.exampledomain.com](http://www.exampledomain.com/) pages</u> <p><pre>    "survey-urls" : [<br>            {"url" : "https://www.exampledomain.com/en/url-1.html"}<br>            {"url" : "https://www.exampledomain.com/en/url-2.html"}<br>            {"url" : "https://www.exampledomain.com/fr/url-1.html"}<br>            {"url" : "https://www.exampledomain.com/fr/url-2.html"}<br>   ]</pre><p>&emsp;<u>Example for [example.canada.ca](http://www.example.canada.ca/) pages</u> <p><pre>    "survey-urls" : [<br>            {"url" : "https://example.canada.ca/en/url-1.html"}<br>            {"url" : "https://example.canada.ca/en/url-2.html"}<br>            {"url" : "https://example.canada.ca/fr/url-1.html"}<br>            {"url" : "https://example.canada.ca/fr/url-2.html"}<br>   ]</pre><p>&emsp;<u>Example for [example.gc.ca](http://www.example.gc.ca/) pages</u> <p><pre>    "survey-urls" : [<br>            {"url" : "https://example.gc.ca/en/url-1.html"}<br>            {"url" : "https://example.gc.ca/en/url-2.html"}<br>            {"url" : "https://example.gc.ca/fr/url-1.html"}<br>            {"url" : "https://example.gc.ca/fr/url-2.html"}<br>   ]</pre><p>&emsp;<u>**Example of pages contained in a URL folder(s):**</u> <p>&emsp;<u>Example for [www.exampledomain.com](http://www.exampledomain.com/) pages contained in URL folder (e.g. /folder1/)</u> <p><pre>    "survey-urls" : [<br>            {"url" : "https://www.exampledomain.com/en/folder1/"}<br>            {"url" : "https://www.exampledomain.com/fr/folder1/"}<br>   ]</pre><p>&emsp;<u>Example for [example.canada.ca](http://www.example.canada.ca/) pages contained in URL folder (e.g. /folder1/)</u> <p><pre>    "survey-urls" : [<br>            {"url" : "https://example.canada.ca/en/folder1/"}<br>            {"url" : "https://example.canada.ca/fr/folder1/"}<br>   ]</pre> <p>&emsp;<u>Example for [example.gc.ca](http://www.example.gc.ca/) pages contained in URL folder (e.g. /folder1/)</u> <p><pre>    "survey-urls" : [<br>            {"url" : "https://example.gc.ca/en/folder1/"}<br>            {"url" : "https://example.gc.ca/fr/folder1/"}<br>   ]</pre>|

### Updating a pop-up

At any point, you can freely update any parameter value within the &quot;surveys&quot; array of the &quot;im.json&quot; file.

### Removing a pop-up

To remove an invite permanently from your server, you have just to delete the corresponding item in the &quot;surveys&quot; array of the im.json file.

Alternatively, you can also temporarily disable a popup by modifying the &quot;start-on&quot; and &quot;end-on&quot; parameter date values.

## Testing a pop-up invitation

Now that you have successfully installed the invitation manager on your website and updated the html on your web page(s) you will be able to test the pop-up.

### Browser Testing

1. Within the navigation bar of your browser type in the URL address of your website or webpage.
2. Add the query string: **`?logim=1&im_scope=####&im_surveyid=##&im_nocookiecheck=1&im_nodatecheck=1`** to the end of the URL and adjust the following parameters to target your pop-up invitation.
3. Refresh the page until you see your pop-up appear.
_Note: If you encounter issues, try clearing your cache or using a private/incognito tab. This is normal and due to the probability parameters within the pop-up tool._

If you have an Adobe Analytics account, you can report on the number of visitors who saw the invite and how many clicked “Yes” using specific dimensions and metrics that we provide in Adobe Analytics. For details, refer to our User Guide: [Adobe Analytics User Guide - Pop-up Invitation Reports](https://www.gcpedia.gc.ca/wiki/Adobe_Analytics_User_Guide_-_Pop-up_Invitation_Reports).

Note: You can still report on your pop-up in Adobe Analytics even if the page does not have Adobe Analytics installed. If you are interested in learning about Adobe Analytics, visit our [Adobe Analytics GCXchange page](https://gcxgce.sharepoint.com/teams/10001402/SitePages/Adobe-Analytics.aspx?xsdata=MDV8MDJ8bWFyaWF2aWN0b3JpYS5zb2tvbG92QHNlcnZpY2VjYW5hZGEuZ2MuY2F8YjNkNDcyMzQyMmU2NDczMzcwZDcwOGRjZDhiMmEzNjN8OWVkNTU4NDY4YTgxNDI0NmFjZDhiMWEwMWFiZmMwZDF8MHwwfDYzODYyMzUwODk2Mjk5ODEwNHxVbmtub3dufFRXRnBiR1pzYjNkOGV5SldJam9pTUM0d0xqQXdNREFpTENKUUlqb2lWMmx1TXpJaUxDSkJUaUk2SWsxaGFXd2lMQ0pYVkNJNk1uMD18MHx8fA%3d%3d&sdata=L2FIaFpqTDd5aDJQbGx1cm82d3RhMVMyYjVpMmpQai9NSjh4eWt2YVRjRT0%3d).


  | **Parameter** | **Value** |
  | --- | --- |
  | **im\_scope** | <p>The specific scope type you would like to test:</p> <ul><li> **site** : targeting all &quot;Entire Site&quot; scope pop-up invitations</li> <li> **page** : targeting all &quot;Page&quot; scope pop-up invitations</li><ul> |
  | **im\_surveyid** | The unique ID # assigned in the &quot;im.json&quot; file of the pop-up invitation you would like to target for testing.|


**Example:**

    www.exampledomain.com?logim=1&im_scope=site&im_surveyid=1&im_nocookiecheck=1&im_nodatecheck=1
    www.exampledomain.com/en.html?logim=1&im_scope=page&im_surveyid=4&im_nocookiecheck=1&im_nodatecheck=1

## Appendix

### How does the Invitation Manager work?

Once properly installed on your web server, the GC Invitation Manager script will run in the background of your GC web site, and is triggered once a visitor enters the GC website. Upon entry, the visitor is assessed against specific criteria to determine whether the visitor qualifies for a popup invitation.

The GC Invitation Manager criteria are based on executable steps. If at any of these steps a visitor is not qualified, the remainder of the steps will not execute and the visitor will automatically not qualify for an invitation popup:

**Step 1** : JavaScript is enabled on the visitor&#39;s web browser and cookies are allowed. 

**Step 2** : The Visitor has not seen an invitation popup during the set designated period within the **&quot;duration-delay&quot;** parameter. (Example: the last 15 days) 

**Step 3** : A random number is generated for the user to assign the scope (Page level or Site wide level) to display. 

**Step 4** : Does the specific web page visited qualify for any active survey studies based on date the web page was viewed? ( **&quot;start-on&quot;** and **&quot;end-on&quot;** parameters) 

**Step 5** : Is the visited page included in the Whitelist of GC pages and not included in the Blacklist of GC pages? 

**Step 6** : The probability of the GC page/site invitation popups are calculated. 

**Step 7** : A random number is generated to qualify the visitor for the invitation popup in relation to the calculated probability. 

**Step 8** : Display invitation popup.

These steps are illustrated in more detail in the following Invitation Manager Flow Charts provided at the end of the document.

If the visitor qualifies, an invitation popup will appear in the browser prompting the visitor to accept or decline participating in the survey. Additionally, a time stamp is recorded within local storage to identify that the visitor has seen a popup.

If the visitor does not qualify, nothing will happen and the visitor will receive no invitation popup from the invitation manager.

### Glossary

#### GC Invitation Manager

Software installed on your server(s) designed to trigger and manage invitation popups across your GC web site.

#### GC Invitation Popup

A customizable popup window that will appear on designated pages within your GC web site prompting the visitor to complete a survey study.

![Image highlighting all the different components that comprise a Invitation Manager Popup](images/publishing-guide/invitation-manager-popup-components.png) 

An invitation popup will always contain the following information:

1. The title of the website survey study you wish for visitors to participate in
2. A small description of the survey study
3. A clickable &quot;Yes&quot; button for visitors accepting to participate in the survey study
4. A clickable &quot;No&quot; button for visitors declining to participate in the survey study

### Invitation Manager Flow Charts

![Flow chart depicting the steps of how a Invitation Manager popup is generated](images/publishing-guide/invitation-manager-flow-charts.png)

#### Define a scope Hat – Sub chart 1.1 

  P = Page scope probability (ex. 0.7) 

  S = Site scope probability (ex. 0.3) 

  R = Random number between 0 and 1 
 
 

![Invitation Manager Scope hat](images/publishing-guide/invitation-manager-scope-hat.png) 
 


 #### Delete all surveys from DB that are outside working dates – Sub flowchart 1.2 
 

 C = Current DateTime 


![Invitation Manager Survey delete flow chart](images/publishing-guide/invitation-manager-delete-suvey-flow-chart.png) 
 

 #### Random Number (display or not) – Sub flowchart 1.3 

  R = Random number between 0 and 1 

  S = surveyDB size

  i =0 

  Sum = 0 



![Invitation Manager Survey random number flow chart](images/publishing-guide/invitation-manager-random-number-suvey-flow-chart.png) 
