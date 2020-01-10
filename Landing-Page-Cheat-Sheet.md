## You have two options when creating a landing page:

1) You can let the machine automatically generate one, similar to the [Book Transportation](https://github.com/defense-travel-management-office/dtmo-hugo/blob/master/content/handbook/travel-tdy/before-traveling/book-transportation/_index.md) page. 

2) Or you can manually create one, similar to the [Temporary Duty Travel (TDY)](https://github.com/defense-travel-management-office/dtmo-hugo/blob/master/content/handbook/travel-tdy/_index.md).

### 1. How to automatically generate a landing page:

1) Create a file in the folder that corresponds with the landing page and name the file `_index.md.` 
- i.e. For a TDY Travel landing page, create the file in `dtmo-hugo/content/handbook/travel-tdy/`

2) Paste the below front matter into your file. 

```
---
title: "This is the title"
layout: "landingPage"
description: "Give a brief description." 
---
```

- `title` is the tile of your page
- `layout` should be `landingpage` 
- `description` is a brief description that will appear on this page as well as on its parent page.


### 2. How to manually create a landing page:

You may want to manually create a landing page if you feel like it needs a little more curating then what the machine will generate. 

1) Create a file in the folder that corresponds with the landing page and name the file `_index.md.` 
- i.e. For a TDY Travel landing page, create the file in `dtmo-hugo/content/handbook/travel-tdy/` 

2) Paste the below front matter into your file. 

```
---
title: "This the title"
layout: "content"
description: "This is a brief description."
---
```

- `title` is the tile of your page
- `layout` should be `content` 
- `description` is a brief description that will appear on this page as well as on its parent page.

3) Underneath the front matter, add the title, brief overview, and links to child pages. See shortcode below.

#### Title 

```
# Title
```

_Examples: How to Book Lodging, Temporary Duty Travel (TDY), and Government Travel Charge Card (GTCC)_

#### Brief overview   

```
## Brief overview  
```
_Example: Constructed travel is when you'd prefer to take a different mode of transportation (ie rental car or rail) from what your Authorizing Official (AO) authorized you to take (ie commercial air)._

#### Links to child pages  


```
## 1. Parent page

- [Child page](Link): 1-sentence description
- [Child page](Link): 1-sentence description
- [Child page](Link): 1-sentence description
```

**1. Parent page**

- [Child page](Link): 1-sentence description
- [Child page](Link): 1-sentence description
- [Child page](Link): 1-sentence description

**2. Another parent page**

- [Child page](Link): 1-sentence description
- [Child page](Link): 1-sentence description


**3. Another child page**

- [Grandchild page](Link): 1-sentence description
- [Grandchild page](Link): 1-sentence description

**4. Another child page**

- [Grandchild page](Link): 1-sentence description
- [Grandchild page](Link): 1-sentence description
