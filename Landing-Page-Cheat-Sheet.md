## You have two options when creating a landing page.

1) You can let the machine automatically create one, similar to the [Booking Travel](https://cg-3e146be5-f84c-43bb-a22a-597f44ab2c26.app.cloud.gov/preview/18f/dtmo-hugo/create-uswds-theme/handbook/travel-tdy/booking-travel/) page. 

2) You can manually create one yourself, similar to the [Temporary Duty Travel (TDY)](https://cg-3e146be5-f84c-43bb-a22a-597f44ab2c26.app.cloud.gov/preview/18f/dtmo-hugo/create-uswds-theme/handbook/travel-tdy/) page.

## 1. How to automatically generate a landing page

1) Create a file in the landing page's folder and name it `_index.md.` 

2) Paste the below into your file. 

```
---
title: Before Traveling
layout: landingPage
description: This is where you'll find information on how to book flights, rail tickets, or reserve a rental car. 
---
```

- `title` is the tile of your page
- `layout` should be `landingpage` 
- `description` is an optional description that will appear on this page as well as on its parent page


## 2. How to manually create a landing page

You may want to manually create a landing page if you feel like it needs a little more curating then what the machine will generate. 

1) Create a file in the landing page's folder and name it `_index.md.` 

2) Paste the below into your file. 

```
---
title: "Temporary Duty (TDY) Travel 101"
layout: "content"
description: "TDY Travel 101"
---
```

- `title` is the tile of your page
- `layout` should be `content` 
- `description` is an optional description that will appear on this page as well as on its parent pages 


3) Use the below template: 


# Landing Page title

Brief Description


## 1. Child page

- [Grandchild page](Link): 1-sentence description
- [Grandchild page](Link): 1-sentence description
- [Grandchild page](Link): 1-sentence description

## 2. Another child page

- [Grandchild page](Link): 1-sentence description
- [Grandchild page](Link): 1-sentence description


## 3. Another child page

- [Grandchild page](Link): 1-sentence description
- [Grandchild page](Link): 1-sentence description

## 4. Another child page

- [Grandchild page](Link): 1-sentence description
- [Grandchild page](Link): 1-sentence description
