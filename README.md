# Ex08 Event Registration Web Application
## Date:5/12/2026
## Name:Kamalesh SR
## Reg No: 26009583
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
## adjusted anima codes for registration form
## Added in html <form id="registrationForm">

    <label class="name-label">Name:</label>
    <input class="text-wrapper-2" type="text" placeholder="Your Name" required>

    <label class="email-label">Email:</label>
    <input class="text-wrapper-3" type="text" placeholder="Your Email">

    <label class="event-label">Event:</label>
    <select class="text-wrapper-4" required>
        <option value="">Select Event</option>
        <option>Tech Fest 1</option>
        <option>Tech Fest 2</option>
        <option>Tech Fest 3</option>
    </select>

    <button class="register-button" type="submit">Register Now</button>
## Added in HTML

```html
<p id="message"></p>

<script>
document.getElementById("registrationForm").addEventListener("submit", function(event) {
    event.preventDefault();
    document.getElementById("message").innerHTML = "Registration Successful!";
});
</script>
```

## Added in CSS (style.css)

```css
.name-label, .email-label, .event-label

.text-wrapper-2, .text-wrapper-3, .text-wrapper-4

.register-button

.register-button:hover

#message
```
## In Figma

<img width="1920" height="1080" alt="Screenshot (91)" src="https://github.com/user-attachments/assets/767a03f2-395d-4888-a2f8-833917192c30" />

<img width="1920" height="1080" alt="Screenshot (95)" src="https://github.com/user-attachments/assets/697021df-61bf-44a6-be9c-eef298826f7d" />

<img width="1920" height="1080" alt="Screenshot (97)" src="https://github.com/user-attachments/assets/d8b1009b-e866-4d2a-9309-711b3c4e3ae8" />


## OUTPUT:

<img width="1920" height="1080" alt="Screenshot (94)" src="https://github.com/user-attachments/assets/da6978c4-4055-4ab6-86ce-810b423d8590" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
