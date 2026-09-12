# Password_Strength_Checker
This is my 2nd task during my CEH internship at Tamizhan Skills 

Problem Statement: 
Weak passwords are a major reason for data breaches.

Solution : 
Developed a light weight tool which has following functionalities: 
		check the password strength and rate it on a scale of 10, 
		suggests modifications needed to enhance the password strength,
		generates new highly secure passwords 

Tech Stack and Libraries used are :
Python , pynput, os module, pyinstaller , NLTK , Regex 

explanation:
Imports and Dependencies:
Imports ttkbootstrap (aliased as tb) for modern-themed GUI components, along with constants from ttkbootstrap.constants.
Main Window Setup:
Creates the root window using tb.Window with the "cosmo" theme for a modern look.
Sets the window title to "Advanced Password Strength Checker".
Configures initial geometry to 600x600 pixels, minimum size of 550x550, and enables resizing.
Font Definitions:
Defines font_heading as ("Segoe UI", 17, "bold") for headings.
Defines font_main as ("Segoe UI", 12) for general text.
UI Elements - Heading:
Adds a label with text "Password Strength Checker" using the heading font, packed with padding.
UI Elements - Password Input:
Adds a label "Enter Password:".
Creates a StringVar for the password input.
Adds an Entry widget for password input, masked with "*", width 40, primary bootstyle, and packs it.
UI Elements - Show Password Checkbox:
Defines a toggle_password function to show/hide password based on checkbox state.
Creates a BooleanVar for the checkbox.
Adds a Checkbutton to toggle password visibility, calling toggle_password on change.
UI Elements - Personal Info Input:
Adds a label "Personal Info (comma-separated):".
Creates a StringVar for personal info.
Adds an Entry for comma-separated personal info, secondary bootstyle.
UI Elements - Progress Bar:
Adds a Progressbar with length 450, maximum 8, success-striped bootstyle to visualize password strength score.
UI Elements - Result Labels:
Adds result_label to display password strength (e.g., "Password Strength: Strong").
Adds suggestion_label to show suggestions or success message, with wrapping and left justification.
UI Elements - Generated Password Display:
Adds a label "Generated Password:".
Creates a StringVar for the generated password.
Adds a read-only Entry to display the generated password, info bootstyle.
Function - check_strength:
Retrieves password and personal info (split by comma, stripped).
Validates password input; shows warning if empty.
Calls check_password_strength to get strength, suggestions, score, max_score.
Updates progress bar with score, result label with strength, and suggestion label with formatted suggestions or success message.
Function - reset_fields:
Clears password, info, progress, result, suggestion, generated password display.
Resets show password checkbox to False and hides password.
Function - generate_password:
Calls generate_secure_password to create a new password.
Sets the generated password in the display variable.
UI Elements - Buttons:
Creates a frame for buttons.
Adds "Analyze Password" button (info outline) to call check_strength.
Adds "Generate Password" button (success outline) to call generate_password.
Adds "Reset" button (danger outline) to call reset_fields.
Arranges buttons in a grid layout within the frame.
Application Execution:
Starts the Tkinter main event loop with root.mainloop() to run the GUI.
