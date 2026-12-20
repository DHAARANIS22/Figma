# Ex08 Event Registration Web Application
## Date:20-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```index.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><img class="front" src="img/front-1.png" /></div>
</body>
</html>

globals.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}

style.css
.iphone-pro {
  background-color: #ffffff;
  width: 100%;
  min-width: 454px;
  min-height: 859px;
  display: flex;
}

.iphone-pro .front {
  width: 454px;
  height: 859px;
  aspect-ratio: 0.75;
  object-fit: cover;
}
```

## OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b8a95bd5-5c8d-4b81-8107-db73b1281757" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/10f05fa7-fbba-4d76-8886-7abc2271dc1a" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/beab4105-7f6c-48fa-89cf-aa231c124585" />





## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
