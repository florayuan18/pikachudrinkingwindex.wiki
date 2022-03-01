# Final PBL Project Maggie Killada

## Team Links
* DATABASE CODE: https://github.com/florayuan18/pikachudrinkingwindex/tree/master/src/main/java/com/example/sping_portfolio/controllers/Login & 
https://github.com/florayuan18/pikachudrinkingwindex/tree/master/src/main/java/com/example/sping_portfolio/SQL

* SASSY DESIGN: https://github.com/florayuan18/pikachudrinkingwindex/tree/master/src/main/resources/static/scss

* DESIGN GUIDE: https://github.com/florayuan18/pikachudrinkingwindex/wiki/Design-Guide

* DEPLOYMENT GUIDE: https://github.com/florayuan18/pikachudrinkingwindex/wiki/Deployment-Guide

## Maggie PBL Implementation
[Individual Video Link](https://www.loom.com/share/ad210483b3964a0fb52c35517bf4ffd7)\
[Team Video Link](https://drive.google.com/file/d/1NaxuYe_R_W6zmAdce7fyq8J4agCVdpsB/view?usp=sharing)

### Recommendations Page
**Purpose:** The recommendations page gives video games at the bottom of the page that corresponds to the genre that you choose.\
**Frontend Code:** [recommendations.html](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/resources/templates/recommendations.html)\
**Backend Code:** [recommendations.java](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/java/com/example/sping_portfolio/controllers/Recommendations.java)

**Technicals:**
* I worked on the "recommendations" page controller which involved usage of an API
* I added frontend button code for the "onclick" tag\
`<div class="bodytext submit" onclick='searchform.search.value="action"; searchform.submit();'>Action</div>`
* I learned a bit of Javascript to create a search function
```
<script language="JavaScript">
    function buttonClick(str){
        alert(str);
        this.form.search.value = str;
        this.form.submit();
    }
    </script>
```
* I used an invisible search form for the genres in the frontend
```
<form action="/recommendations" name="searchform">
    <input type="hidden" name="search">
</form>
```

![BUTTONS IMAGE](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/resources/static/images/buttons.png)

### Deployment
Site is deployed and updated on umbrellabox.cf
however, some pages have a 500 error only on raspberry pi, not on in intelliJ

## Maggie PBL Plan

### Recommendations Page
I plan on creating a recommendations page than sorts through an API of videogames by genre. This way, the user can go through and see the games they are interested in without having to look through the entire set of games from the API.

**Key Features:**
* buttons for each genre
* cards that show up at the bottom of the page pertaining to the genre
* using Javascript Scroll Reveal for the cards display
* work with web designer to design frontend (html for "recommendations" page)

![CARDS IMAGE](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/resources/static/images/cards.png)