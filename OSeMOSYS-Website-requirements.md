# OSeMOSYS Website 
Brainstorming document to discuss ideas and requirements for a new OSeMOSYS website

### Current status

Information | Details
----------- | ---------- 
Web address | [www.osemosys.org](www.osemosys.org)
Hosting platform | [Weebly](https://www.weebly.com/app/front-door/signin?path=login#/) 
Contacts | KTH dES, osemosys@gmail.com
Links | <ul><li>Documentation: [ReadTheDocs](osemosys.readthedocs.io)</li><li>[Q&A Forum](https://groups.google.com/g/osemosys?pli=1)</li><li>[GitHub repository](https://github.com/OSeMOSYS/OSeMOSYS)</li><li>Graphical User Interfaces (GUIs)</li><li>Video tutorials</li><li>Models</li><li>[Relevant publications](http://www.osemosys.org/publications1.html)</li><li>Teaching material</li><li>[Newsletters](http://www.osemosys.org/news-and-events.html)</li><li>[OpTIMUS Community of Practice](http://www.optimus.community/)</li><li>Supporting institutions and contacts</li></ul>

## Scope of the website
1. Provide the main entry point to the OSeMOSYS tool and related Community, for all type of users
2. Ensure all relevant links to the services and platforms related to the OSeMOSYS tool and Community are visible and functioning
3. Promote the OSeMOSYS-related activities and projects around the world
4. Give visibility to those contributing to the OSeMOSYS maintenance and development effort

![osemosys_community](https://github.com/OSeMOSYS/osemosys.github.io/blob/main/img/OSeMOSYS%20Community%20Structure.png)

## Requirements
The website needs constant and regular update and maintenance work.
Currently, the following information have been regularly updated, manually, via the Weebly platform:
* contact information
* publications list

The links to the Mailchimp Newsletters are added in an automated way.

No regular check and update have been conducted for the following information:
<ul>
<li>list of supporting institutions, with related logos and contact details</li>
<li>models updates: links to repositories, descriptions, documentations, etc.</li>
<ul>
<li>ATLANTIS/SIMPLICITY</li>
<li>TEMBA</li>
<li>SAMBA</li>
<li>OSeMBE</li>
<li>GLUCOSE</li>
</ul>
</ul>

* new GUIs ([clicSAND](https://github.com/ClimateCompatibleGrowth/clicSAND/releases/tag/v1.1) )
* [otoole](https://otoole.readthedocs.io/en/latest/) (and other similar packages/tools for managing OSeMOSYS models)


In addition, the current website is lacking an overview of the OSeMOSYS Community: the list of institutions, research groups and single users that use OSeMOSYS in their regular research and/or teaching activities.
An attempt to map the Community and its activities has been done manually already, using [Google Maps](https://www.google.com/maps/d/edit?mid=1fIh18ogLw5bDllb63COoHVdOcQqcTrzD&ll=7.950349794025826%2C0&z=2) and storing the information on a [Google Drive](https://drive.google.com/drive/folders/1w4i0CEwCBC_GFeD7G2lspM7Fdri2Iyuv?usp=sharing). However, this solution is quite time consuming as it requires to manually updated the filtering options any time a new data is added to allow the map to show the data in the desired order/category.

## Proposed solutions
In order to allow more collaborative efforts on the regular maintenance of the website, thus _"sharing the burden"_ with the OSeMOSYS Community, some alternative solutions are proposed.

### Changing website provider
The Weebly account on which the OSeMOSYS website is currently hosted is registered under Mark Howells name. It does not have any cost, but does not allow collaborative editing of the website. This means, only users with the required log-in credentials can access the Weebly platform and edit the website.

In order to enable collaborative website editing and contributions from possible interested parties, two main alternative solutions to Weebly can be considered:
* [WordPress](https://wordpress.com/): free and open-source content management system, it offers multi-users websites (e.g. [oemof](https://oemof.org/))
* [GitHub Pages](https://pages.github.com/): allows to host a website on a GitHub repository (e.g. [Calliope](https://www.callio.pe/)) - the repository can be easily created under the existing [OSeMOSYS GitHub organization](https://github.com/OSeMOSYS) and existing contributors to the OSeMOSYS repository could easily get access and follow same guidelines to contribute to the code, the website, the documentation, etc. and receive acknowledgment.

### Community Mapping using Javascript
In order to reduce a bit the manual work needed to update the data input to the map, the information that have been collected so far could be used as input to a Javascript map, which would facilitate the maintenance work.

### Models documentation
Currently some models descriptions, documentation and results graphs are available under [APPLICATIONS](http://www.osemosys.org/applications.html), to showcase the type of work and analysis that OSeMOSYS allows to conduct. However, the information available are mostly outdated or incomplete.
In order to avoid duplicating efforts for maintaining different web pages and models descriptions, one option would be to directly link the models GitHub repositories to the website and ensure that all the correct documentation is available in a standardized format on the related GitHub page.

### Publication list
The manually created list of [OSeMOSYS-related publications](http://www.osemosys.org/publications1.html) currently available on the website could be generated more easily via any reference management software, e.g. the open-source [Zotero software](https://www.zotero.org/). This would allow to easily collect correct references, DOIs and links to the relevant scientific publications, and to generate BibTex files that could facilitate correct referencing and acknowledgment.




